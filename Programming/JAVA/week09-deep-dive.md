# 9주차 Deep Dive · 제네릭 타입 라벨, LinkedList, String 불변, Math 반환 타입

> 개념 요약: [week09.md](week09.md)
>
> **의문 → 처음 생각 → 원리 → 깨달음** 순서의 기록. 8주차에 정리한 "String은 불변이라 새 객체가 생기고 화살표만 옮겨 간다"가 이번에도 그대로 나왔다.

---

## 1. `String y = a.getItem();`은 `a`의 타입을 바꿔주는 걸까?

### 의문
```java
Box<Integer> a = new Box<>(10);        // ①
Integer x = a.getItem();               // ②
String y = a.getItem();                // ③  ← 컴파일 에러가 나는 줄
Box<String> c = new Box<>("A");        // ④
```
③이 에러라는 건 맞혔는데, 이유를 "③번 줄은 객체 `a`에 들어 있는 자료형을 `String` 타입으로 바꿔주는 건가?"라고 생각했다.

### 처음 생각 (오답)
③이 `a` 안의 자료형을 `String`으로 바꿔 버린다고 봤다.

### 원리: `y`는 새 변수이고 `a`는 그대로다
| 줄 | 읽는 법 |
|---|---|
| ① | `T` = `Integer`. 상자 `a`는 숫자 전용이고 이 라벨은 변하지 않는다 |
| ② | `getItem()`이 `Integer`를 돌려주고 `Integer` 변수가 받는다 → 타입이 같아서 OK |
| ③ | `y`는 **새로 만드는 `String` 변수**다. `a`는 건드리지 않는다. 돌려받는 `Integer`를 `String` 칸에 담으려 해서 에러 |
| ④ | `c`는 `String` 라벨로 따로 만든 새 상자. `a`와 상관없다 |

```
Integer 접시 x ◀── getItem() 의 결과(Integer)   OK
String  접시 y ◀── getItem() 의 결과(Integer)   ✗ 타입이 다름
```
컴파일러는 값(`10`)을 실행하지 않고 **왼쪽 타입과 오른쪽 타입이 맞는지**만 검사한다. [5주차 deep-dive](week05-deep-dive.md)에서 정리한 "컴파일러는 값을 계산하지 않고 규칙만 검사한다"와 같은 원리다.

```java
String y = String.valueOf(a.getItem());   // Integer 값을 문자열로 바꿔서 담음 → OK
```

### 깨달음
`String y = ...`는 **`a`를 바꾸는 코드가 아니라 `y`를 새로 만드는 코드**다. 오른쪽에서 나온 값의 타입과 왼쪽 변수의 타입이 맞아야 한다. `a`는 끝까지 `Box<Integer>`다.

---

## 2. 끼워 넣기만 LinkedList가 유리할까?

### 의문
`ArrayList`와 `LinkedList` 중 "맨 앞에 값을 계속 끼워 넣기"가 `LinkedList`에 유리하다는 건 맞혔다. 그런데 **끼워 넣기만** 유리한 건가?

### 원리
```
ArrayList (칸이 붙어 있음)       LinkedList (노드가 화살표로 이어짐)
[초코][딸기][크림]               [초코]→[딸기]→[크림]→끝
맨 앞에 끼우면 전부 한 칸씩 밀림   맨 앞에 끼우면 화살표만 바꿈
```
- 끼우기뿐 아니라 **지우기**도 유리하다. 정확히는 "앞이나 중간에서 넣고 빼는 작업"
- 단, "5000번째에 끼우기"는 그 자리까지 **걸어가는 비용**이 든다. 위치가 이미 정해진 맨 앞 같은 경우가 가장 확실하다
- 맨 뒤 추가는 `ArrayList`도 빨라서 차이가 작다

| 상황 | 선택 |
|---|---|
| 번호로 읽는 일이 많다 | `ArrayList` |
| 앞이나 중간에서 넣고 빼는 일이 많다 | `LinkedList` |

### 깨달음
속도 차이는 "메서드가 다르다"가 아니라 **속 구조가 다르다**에서 나온다. [개념 요약 §2](week09.md)의 "끼우면 밀리고 지우면 당겨진다"가 `ArrayList` 속에서 실제로 일어나는 일이었고, `LinkedList`는 칸이 붙어 있지 않아서 밀 필요가 없다. 현업에서는 `ArrayList`를 기본으로 쓰는 경우가 훨씬 많다.

---

## 3. `s.concat("!")` 결과를 받지 않으면?

### 의문
```java
String s = "Hi";
s.concat("!");

StringBuilder t = new StringBuilder("Hi");
t.append("!");

System.out.println(s + " " + t);
```

### 처음 생각 (오답)
내 답: `Hi! Hi!` (정답: `Hi Hi!`)

`s.concat("!")`을 하면 `s`도 `Hi!`가 된다고 본 듯하다.

### 원리
`String`은 **불변**이다. `concat`은 `s`를 바꾸지 않고 "뒤에 붙인 **새 문자열**"을 만들어 돌려줄 뿐이고, 받는 변수가 없으면 그 새 문자열은 사라진다.

| 변수 | 조작 | 결과 |
|---|---|---|
| `s` (`String`) | `s.concat("!")` | 새 문자열이 만들어질 뿐 `s`는 `"Hi"` 그대로 |
| `t` (`StringBuilder`) | `t.append("!")` | 객체 자체가 바뀌어 `"Hi!"` |

```java
s = s.concat("!");   // 새 문자열을 s에 다시 담아야 s가 "Hi!"가 됨 → 출력 Hi! Hi!
```

### 깨달음
`String` 메서드는 전부 **"새 걸 돌려줄 뿐 원본은 그대로"**다. 8주차 deep-dive §1(`s3.concat("!")` → `Hi`)에서 정리했던 것과 똑같은 함정을 `StringBuilder`와 나란히 놓으니 차이가 더 선명해졌다. 바뀌는 쪽(`StringBuilder`)과 새로 돌려주는 쪽(`String`)을 구분해서 읽는다.

---

## 4. `Math.pow(2, 3)`의 출력은 `8`일까 `8.0`일까?

### 의문
```java
System.out.println(Math.pow(2, 3));
System.out.println(Math.round(2.5));
System.out.println(Math.max(3, 8));
```

### 처음 생각 (오답)
내 답: `8` / `3` / `8` (정답: `8.0` / `3` / `8`)

둘째 줄(`round`)과 셋째 줄(`max`)은 맞혔고, `pow`에 정수를 넣었으니 정수가 나올 거라고 본 듯하다.

### 원리
출력 모양은 **넣은 값이 아니라 메서드의 반환 타입**이 정한다.

| 메서드 | 반환 타입 | 이유 |
|---|---|---|
| `Math.pow`, `Math.sqrt` | 항상 `double` | 제곱·제곱근은 정수가 안 나올 수 있어서 |
| `Math.max`, `Math.min`, `Math.abs` | 넣은 타입 그대로 | `int`를 넣으면 `int` |
| `Math.round` | 정수 | 소수점 없이 나옴 |
| `Math.floor`, `Math.ceil` | `double` | 정수 값이어도 `3.0`처럼 나옴 |

```java
System.out.println(Math.sqrt(16));                  // 4.0
System.out.println((int) Math.sqrt(10));            // 3  (3.16…에서 (int)가 소수점을 버림)
System.out.println(Math.abs(-7) + Math.max(2, 5));  // 12 (둘 다 int)
```

### 깨달음
전에 틀렸던 "double 출력 3.0"과 같은 유형이 다시 나왔다. 출력을 쓰기 전에 **줄마다 "돌려주는 타입이 `double`인가 `int`인가"를 먼저 적으면** 틀리지 않았다. `pow`·`sqrt`는 이름이 "제곱·제곱근"이라 소수가 나올 수 있어서 `double`이고, `max`·`min`·`abs`는 넣은 타입을 따라간다.

---

## 5. `Box<String>`에 숫자를 넣으면?

### 의문
```java
Box<String> label = new Box<>("새벽");
label.setItem(5);
```

### 처음 생각 (오답)
- 숫자 5가 문자열 `"5"`로 자동으로 바뀌어 저장된다고 봤다.
- `Box<int>`도 문제없이 만들어진다고 봤다.
- 이유를 "String은 불변이라서 item이 숫자로 바뀐다"고 설명했다. 불변의 뜻을 거꾸로 쓴 것이다.
- 비슷한 코드를 이어서 읽다가 `<>` 안의 타입을 앞 코드의 것으로 잘못 읽기도 했다.

### 원리
```
error: incompatible types: int cannot be converted to String     ← label.setItem(5)
error: unexpected type  required: reference  found: int          ← Box<int>
```
| 착각 | 실제 |
|---|---|
| 5가 "5"로 바뀜 | `T`가 `String`으로 정해지면 `setItem`도 `String`만 받는다. int → String 자동 변환은 **없다** (자동으로 되는 건 int → Integer 같은 오토박싱뿐) |
| `Box<int>` 가능 | 제네릭은 **객체 타입(참조형)**용이라 기본형은 못 쓴다 → `Box<Integer>` |
| 불변이라 값이 바뀜 | 불변은 "String **객체 안의 글자**를 못 고친다"는 뜻이다. 변수(필드)가 다른 String을 가리키게 하는 것과는 상관없다 |

```java
label.setItem("한낮");               // OK: item이 새 String "한낮"을 가리킴 (불변과 무관)
System.out.println(label.getItem()); // 한낮
```

### 깨달음
이 에러가 바로 제네릭을 쓰는 이유다. 잘못된 타입이 들어가는 걸 **실행 전에** 컴파일러가 막아 준다. 코드를 읽을 때는 앞 코드와 비슷해 보여도 **줄마다 `<>` 안의 타입을 다시 확인**한다.

---

## 6. ArrayList를 출력하면 `XAYD`일까?
### 처음 생각 (오답)
```java
ArrayList<String> al = new ArrayList<>(List.of("A", "B", "C"));
al.add(0, "X");     // [X, A, B, C]
al.set(2, "Y");     // [X, A, Y, C]
al.remove("C");     // [X, A, Y]
al.add("D");        // [X, A, Y, D]
System.out.println(al);
```
상태는 끝까지 맞게 따라갔는데 출력을 `XAYD`로 썼다.

### 원리
ArrayList의 toString은 `[`, 요소, `, `(쉼표+공백), `]` 모양으로 만든다. 문자열에 따옴표는 안 붙는다.
```
[X, A, Y, D]
```
- `size()` → 4, `get(1)` → A
- `{a=1, b=2}`처럼 중괄호와 `=`가 나오면 Map이다

### 깨달음
상태를 다 따라간 뒤 마지막에 "누가 출력하나"를 본다. 리스트를 통째로 넘기면 대괄호 모양, 하나씩 꺼내면 값만 나온다.

---

## 정리

| 의문 / 착각 | 바로잡은 규칙 |
|---|---|
| `String y = a.getItem();`가 `a`의 타입을 바꿈 | `y`는 **새 변수**. `a`는 그대로 `Box<Integer>` |
| `<>` 안에는 `"초코"` 같은 값이 들어감 | `<>` 안은 **타입** (`String`), 값은 생성자 괄호 안 |
| `Box<String> b2 = b;`는 상자 복사 | 같은 상자를 가리키는 **리모컨이 하나 더** |
| 끼워 넣기만 LinkedList가 유리 | **앞이나 중간에서 넣고 빼기** (찾아가는 비용은 별도) |
| `s.concat("!")`면 `s`도 바뀜 | **새 문자열을 돌려줄 뿐**, 다시 담아야 바뀜 |
| `Math.pow(2, 3)` → `8` | 반환 타입이 `double`이라 **`8.0`** |
| `delete(시작, 끝)`의 끝도 지움 | 끝 번호는 **포함하지 않음** (`substring`과 같은 규칙) |
| `Box<String>`에 `setItem(5)` → `"5"`로 저장 | int → String 자동 변환 없음 → **컴파일 에러** |
| `Box<int>` 가능 | `<>` 안은 **참조형만** → `Box<Integer>` |
| String 불변이라 값이 바뀜 | 불변 = 객체 안 글자를 못 고침. 변수에 다른 객체를 넣는 건 별개 |

---

### 다시 틀린 것 (2026-12-13) — concat, `Box<String>`

**1. concat 결과를 또 바뀐 것으로 봄**
```java
String s = "봄";
s.concat("비");
System.out.println(s);   // 내 생각: 봄비 → 실제: 봄
```
§3과 같은 실수다. 이번에는 "concat이 정확히 뭘 하는 메서드지?", "String에 concat을 쓰면 무조건 그대로 나오나?"까지 궁금해졌다.

- `concat`은 두 문자열을 **이어 붙인 새 문자열을 만들어 돌려주는** 메서드다. `s + "비"`와 결과가 같다
- "무조건 그대로"는 아니다. 돌려준 새 문자열을 변수에 다시 넣으면 s가 바뀐 것처럼 보인다

```java
String s = "봄";
s = s.concat("비");      // 새로 만든 "봄비"를 s가 가리키게 함
System.out.println(s);   // 봄비
```

| 코드 | 출력 | 이유 |
|---|---|---|
| `s.concat("비");` | 봄 | 새 문자열을 만들었지만 아무도 안 받음 |
| `s = s.concat("비");` | 봄비 | s가 새 문자열을 가리키게 바뀜 |

바뀌지 않는 건 "봄"이라는 **객체**고, **변수** s는 `=`로 다른 객체를 가리키게 할 수 있다. 그래서 String 메서드 줄을 보면 앞에 `변수 =`가 있는지부터 본다. 없으면 원래 값 그대로다.

**2. `Box<String>`에 숫자를 또 넣음**
```java
Box<String> tag = new Box<>("여름");
tag.setItem(10);   // 내 생각: 정상, 10이 "10"으로 바뀌어 들어감 → 실제: 컴파일 에러
```
§5에서 정리한 그대로다(그때는 5, 이번에는 10). `T`가 String으로 정해지면 `setItem`도 String만 받고, int → String 자동 변환은 없다 (`incompatible types: int cannot be converted to String`). 숫자를 넣고 싶으면 처음부터 `Box<Integer>`로 만든다.
