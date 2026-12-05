---
published: 2026-11-16
draft: true
---

Boot manager: systemd-boot
Boot validation: Secure Boot + sbctl
Encrypt disk: LUKS2
Auto unlock encrypt disk: TPM2 + systemd-cryptenroll
Main filesystem: btrfs
Snapshot: Snapper + snap-pac
Memory swap: zram
Hibernate memory transport: btrfs swapfile
initramfs: mkinitcpio + systemd hooks

## 설치 준비

인터넷 연결 확인

```bash
iwctl
```

내가 갖고 있는 대부분의 호스트가 무선 랜카드를 갖고 있다. 그래서 `iwctl`로 WiFi 네트워크 연결을 진행했다.

인터넷 연결 후 간단한 테스트

```bash
ping -c 1 archlinux.org
```

시간 설정

```
timedatectl set-ntp true
```

설치할 디스크 확인

```bash
lsblk -f
```

나는 파티션 이름을 미리 변수로 만들었다.

```bash
DISK=/dev/nvme0n1
ESP=${DISK}/p1
CRYPT=${DISK}p2
ROOT=/dev/mapper/cryptroot
```

## 파티셔닝

### 파티션 레이아웃

```
nvme0n1
- nvme0n1p1  2GiB  EFI
- nvme0n1p2  100%  Linux LUKS
```

EFI 파티션을 암호화 볼륨에 포함하면 커널 이미지 조작 등 오프라인 공격을 방어할 수 있다. 대신 부팅 시 EFI에서 커널 이미지를 읽는 단계에서 잠금 해제 한 번, 부팅 후 메인 파티션 잠금 해제 한 번이 필요하다. 

### 파티션 만들기

기존 파티션 테이블 삭제

```bash
sgdisk --zap-all "$DISK"
```

EFI 시스템 파티션 크기는 2GiB로 잡는다.

```bash
sgdisk -n 1:0:+2G -t 1:ef00 -c 1:EFI "$DISK"
```

나머지 전체 영역은 LUKS 암호화 볼륨 영역으로 잡는다.

```bash
sgdisk -n 2:0:0 -t 2:8309 -c 2:cryptroot "$DISK"

partprobe "$DISK"
udevadm settle
```

파티션 레이아웃 확인

```bash
sgdisk -p "$DISK"
```

```
nvme0n1
- nvme0n1p1  2GiB  EFI
- nvme0n1p2  <나머지> Linux LUKS
```

### 파일시스템 포맷, LUKS2 만들기

EFI 시스템 파티션을 FAT32 타입으로 포맷한다.

```bash
mkfs.fat -F 32 -n EFI "$ESP"
```

암호화 컨테이너를 만든 후 연다.

```bash
cryptsetup luksFormat --type luks2 "$CRYPT"
cryptsetup open "$CRYPT" cryptroot
```

암호화 컨테이너를 열면 `/dev/mapper/cryptroot` 에 위치한다. (`cryptsetup open` 이후 두 번째 인자 값이 파일 명이 된다.)

### Btrfs 서브볼륨 레이아웃

절전 모드 시 시스템 메모리에 적재된 데이터를 저장할 swap 용 서브볼륨도 지정한다.

```bash
mount -o subvol=5 "$ROOT" /mnt

btrfs subvolume create /mnt/@
# btrfs su cr 로 명령어 단축 가능하다.
btrfs su cr /mnt/@home        # /home
btrfs su cr /mnt/@log         # /var/log
btrfs su cr /mnt/@cache       # /var/cache
btrfs su cr /mnt/@swap        # /swap
```

`@snapshots` 서브 볼륨은 이후 Snapper 구성 과정에서 생성함.

### 서브볼륨 마운트하기

```bash
# 루트 마운트
mount -o noatime,ssd,space_cache=v2,discard=async,compress=zstd:3,subvol=@ "$ROOT" /mnt

# 마운트할 디렉토리 생성
mkdir -p /mnt/{home,var/log,var/cache,swap,efi}

# 서브 볼륨들 마운트하기
# ssd: btrfs에서 저장장치 구분해서 ssd면 자동 활성화됨; 생략 가능
# discard=async: 비동기 TRIM. 보통 자동으로 활성화; 생략 가능
# space_cache=v2: Free Space 추적. btrfs 기본 값; 생략 가능
mount -o noatime,compress=zstd:3,subvol=@home "$ROOT" /mnt/home
mount -o noatime,compress=zstd:3,subvol=@log "$ROOT" /mnt/var/log
mount -o noatime,compress=zstd:3,subvol=@cache "$ROOT" /mnt/var/cache
mount -o noatime,compress=zstd:3,subvol=@swap "$ROOT" /mnt/swap

# EFI 마운트
mount "$ESP" /mnt/efi
```

확인

```bash
lsblk -f
```

이런 구조가 된다.

```
/dev/nvme0n1p
- nvme0n1p1  FAT32  EFI  /efi
- nvme0n1p2  LUKS
	- cryptroot
		- btrfs
			- @        /
			- @home    /home
			- @log     /var/log
			- @cache   /var/cache
			- @swap    /swap
```

## 기본 시스템 설치

`pacstrap`으로 부트스트랩한다.
여기서는 커널은 선호하는 다른 커널로 대체할 수 있음

```bash
pacstrap /mnt base linux linux-firmware
```

파일시스템 테이블을 생성한다.
마운트 지점을 UUID로 가리키는 보통의 방법 대신 라벨을 사용한다.

```bash
genfstab -L -p /mnt >> /mnt/etc/fstab
```

나는 여기서 마운트 목록을 한 번 확인한다.
생성된 테이블의 항목과 `findmnt` 결과 항목에 마운트 지점, `subvol=` 위치, `swap`을 제외하고 마운트 경로가 일치하는지 확인

```bash
cat /mnt/etc/fstab
findmnt -R /mnt
```

## 시스템 기본 설정

root을 설치한 새 시스템으로 변경한다.

```bash
arch-chroot /mnt
```

### 필요한 패키지 설치

```bash
pacman -S --needed \
	btrfs-progs \      # btrfs 핵심 유틸리티
	cryptsetup \       # 디바이스 암호화 유틸리티
	networkmanager \   # 네트워크 데몬
	sudo \             # 권한 상승 유틸리티
	nano \             # 텍스트 에디터
	efibootmgr \       # UEFI 펌웨어 관리 유틸리티
	# amd-ucode \      # CPU 펌웨어 패치. 벤더에 따라 선택
	# intel-ucode      # CPU 펌웨어 패치. 벤더에 따라 선택
```

### 시스템 시간대 설정

```bash
# /usr/share/zoneinfo 에서 가능한 시간대 목록을 확인할 수 있다.
ln -sf /usr/share/zoneinfo/Asia/Seoul /etc/localtime
# 하드웨어 시계 오프셋 설정
hwclock --systohc
```

### 로케일 설정

`/etc/locale.conf` 에서 사용할 로케일에 주석을 해제한다.
나는 `en_US.UTF-8`, `kr_KR.UTF-8`을 해제했다.
(`nano`에서 `^W`로 텍스트를 찾을 수 있다. `^S`로 저장, `^X`로 종료)

`nano`로 편집하거나 또는:

```bash
sed -i 's/^#en_US.UTF-8 UTF-8/en_US.UTF-8 UTF-8/' /etc/locale.gen
sed -i 's/^#ko_KR.UTF-8 UTF-8/ko_KR.UTF-8 UTF-8/' /etc/locale.gen
```

이후 로케일 적용

```bash
locale-gen
```

사용할 언어를 `/etc/locale.conf`에 `LANG=<사용할 언어 및 인코딩>` 형태로 설정한다.
나는 `en_US.UTF-8`을 설정했다.

`nano`로 편집하거나 또는:

```
echo 'LANG=en_US.UTF-8' > /etc/locale.conf
```

## 호스트 이름 설정

`/etc/hostname`에 설치한 시스템에서 사용할 호스트 이름을 설정한다.

`nano`로 편집하거나 또는:

```bash
echo '<hostname>' > /etc/hostname
```

### NetworkManager 구성

데몬 활성화

```bash
systemctl enable NetworkManager
```

네트워크 연결

```bash
# 네트워크 인터페이스 목록 확인
nmcli device

# WiFi 네트워크 목록 확인
nmcli device wifi

# WiFi 네트워크 연결 (비공개 네트워크일 경우 비밀번호 입력 시 --ask 옵션 추가)
nmcli device wifi connect <WiFi SSID> --ask
```

### Root 계정 비밀번호

`root` 계정 비밀번호를 설정한다.
일반적으로 사용할 사용자 계정을 만든 이후에는 `root` 계정에 직접 로그인할 수 없도록 잠글 예정

```bash
passwd
```

### 사용자 계정

일반적으로 사용할 계정을 생성한다. 홈 디렉토리 생성과 sudo 권한, 기본 쉘을 지정했다.

```bash
useradd -m -G wheel -s /bin/bash <username>
```

`wheel` 그룹에 속한 사용자가 `sudo` 명령으로 권한 상승하려면 `/etc/sudoers`를 수정해야한다.

```bash
EDITOR=nano visudo
```

나는 아래 줄을 주석 해제했다.

```text
# %wheel ALL=(ALL:ALL) ALL
```

이제 `wheel` 그룹에 속한 사용자는 비밀번호 입력 후 `sudo` 로 권한 상승이 가능하다.

일반 사용자 계정으로 로그인 한 후 권한 상승이 되는지 확인한 후 `root` 계정 로그인을 잠근다.

```bash
passwd -l root
```

