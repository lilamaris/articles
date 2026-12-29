---
published: 2026-12-29
---
## 자바 연산자
값을 계산하거나 비교할 수 있고, 비교와 논리 연산의 결과는 조건문에 사용할 수 있는 `boolean` 값이다.
덧셈, 뺄셈, 곱셈, 나눗셈, 나머지 계산 등의 산술 연산을 할 수 있고, 나머지 연산은 `%` 키워드를 사용한다.

```java
int value = 28;

boolean isEven = value % 2 == 0;
boolean isMultipleOfThree = value % 3 == 0;
```

문자열과 `+` 연산자를 사용하면 숫자 계산이 아닌 문자열 결합으로 동작한다.

```java
int age = 30;
String message = "나이는 " + age + "세입니다.";
```

### 복합 대입 연산자
복합 대입 연산자는 기존 변수 값에 계산 결과를 누적할 때 사용한다.

- `+=`는 기존 값에 오른쪽 값을 더해서 다시 저장한다.
- `-=`는 기존 값에 오른쪽 값을 빼서 다시 저장한다.
- `*=`는 기존 값에 오른쪽 값을 곱해 다시 저장한다.
- `/=`는 기존 값을 오른쪽 값으로 나눈 결과를 다시 저장한다.

### 증감 연산자
증감 연산자 `++`, `--`는 변수 값을 1씩 증가 또는 감소시킨다. 전위 증감은 값을 먼저 변경한 뒤 수식에 사용하고, 후위 증감은 기존 값을 먼저 사용한 뒤 값을 저장한다.

```java
int a = 10;
int b = ++a // a와 b는 모두 11이다.

int x = 10;
int y = x++ // y는 10, x는 11이다.
```

### 논리 연산자
논리 연산자는 여러 조건을 하나의 조건으로 결합한다. `&&`(AND)는 모든 조건이 참일 때 참이고, `||`(OR)는 하나 이상의 값이 참일 때 참이며, `!`(NOT)은 참과 거짓을 반전한다.

```java
boolean isTeenager = age >= 10 && age < 20;
boolean isFreeRide = age <= 8 || age >= 65;
boolean isSummy = !isRaining;
```

### 삼항  연산자
삼항 연산자는 조건에 따라 두 값 중 하나를 선택하는 간결한 표현이다.
조건이 참이면 `?` 뒤에 값을, 거짓이면 `:` 뒤의 값을 사용한다.

```java
int score = 85;
String result = score >= 80 ? "합격" : "불합격";
```

## if 조건문
조건문은 위에서 아래로 모든 코드를 실행하던 기본 흐름을 바꾸어, 특정 조건에서만 원하는 코드를 실행하도록 한다.
조건식은 반드시 `true` 또는 `false`가 되는 값이어야 한다.

```java
if (age >= 20) {
    System.out.println("성인입니다.");
} else if (age >= 14) {
    System.out.println("청소년입니다.");
} else {
    System.out.println("어린이입니다.");
}
```

## switch 조건문

특정 변수의 값이 정해진 여러 값 중 하나와 정확히 일치하는지를 검사할 때 적합하다.
범위 비교보다 역할, 등급, 요일, 월처럼 선택 가능한 값이 한정된 상황에서 가독성이 좋을 수 있다.

```java
switch (month) {
    case 1:
    case 3:
    case 5:
    case 7:
    case 8:
    case 10:
    case 12:
        System.out.println("31일입니다.");
        break;
    case 4:
    case 6:
    case 9:
    case 11:
        System.out.println("30일입니다.");
        break;
    default:
        System.out.println("28일입니다.");
}
```

`break`가 없으면 일치한 `case` 부터 다음 `break`를 만날 때까지 이후 코드가 계속 실행된다. 이를 fall-through라고 하며, 의도적으로 여러 케이스를 묶을 때 활용할 수 있다.

Java 14부터 지원되는 화살표 문법을 사용하면 `break` 없이 `switch`문을 작성할 수 있다. 하지만 이 방식에서는 fall-through가 발생하지 않는다

```java
switch (month) {
	case 1, 3, 5, 7, 8, 10, 12 ->
		System.out.println("31일입니다.");
	case 4, 6, 9, 11 ->
		System.out.println("30일입니다.");
	case 2 ->
		System.out.println("28일 또는 29일입니다.");
	default ->
		System.out.println("잘못된 월입니다.");
}
```