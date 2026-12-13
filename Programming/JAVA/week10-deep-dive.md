# 10주차 Deep Dive · Set·Map 덮어쓰기, Iterator, 익명 클래스, 람다 조건

> 개념 요약: [week10.md](week10.md)
>
> **의문 → 처음 생각 → 원리 → 깨달음** 순서의 기록. 이번에도 7주차에 잡은 "`=` 왼쪽은 변수 타입, 오른쪽은 실제 객체"가 익명 클래스를 이해하는 열쇠였다.

---

## 1. Set과 Map에도 값이 쌓일까?

### 처음 생각 (오답)
```java
HashSet<String> colors = new HashSet<>();
colors.add("red");
colors.add("blue");
colors.add("red");

HashMap<String, Integer> price = new HashMap<>();
price.put("tea", 3000);
price.put("juice", 4000);
price.put("tea", 3500);

System.out.println(colors.size());       // 내 생각: 3          → 실제: 2
System.out.println(price.size());        // 내 생각: 3          → 실제: 2
System.out.println(price.get("tea"));    // 내 생각: 3000, 3500 → 실제: 3500
```
`add`와 `put`을 `ArrayList.add`처럼 "무조건 하나 더 넣기"로 읽었다. 그래서 `tea`에 값이 두 개 붙어 있다고 생각했다.

### 원리
| 컬렉션 | 넣기 전에 하는 일 | 같은 것이 있으면 |
|---|---|---|
| `ArrayList` | 확인 안 함 | 그대로 하나 더 쌓임 (`size` 3) |
| `HashSet` | 같은 값이 있는지 확인 (`hashCode` → `equals`) | **무시** |
| `HashMap` | 같은 키가 있는지 확인 | 키는 그대로, **값만 덮어씀** |

```
HashMap price
 "tea"   → [3000]  → put("tea", 3500) → [3500]   칸은 하나, 내용만 교체
 "juice" → [4000]
```
키 하나에는 값 하나만 붙는다. `get("tea")`가 돌려주는 것도 값 **하나**다.

### 깨달음
이름이 비슷해도 넣는 규칙은 컬렉션마다 다르다. **List는 쌓고, Set은 거르고, Map은 덮어쓴다.** `size()`를 물으면 "이 컬렉션이 중복을 어떻게 다루나"부터 떠올린다.

---

## 2. `continue`는 조건과 상관없이 건너뛸까?

### 처음 생각 (오답)
```java
String[] menu = {"국밥", "냉면", "라면"};
for (String m : menu) {
    if (m.equals("냉면")) continue;
    System.out.print(m + " ");
}
// 내 생각: 라면     → 실제: 국밥 라면
```
`continue`가 있는 줄을 지나가기만 해도 건너뛴다고 읽어서, 조건이 거짓인 "국밥"까지 빼 버렸다.

### 원리
`if (조건) continue;`의 `continue`는 **조건이 참일 때만** 실행된다. 거짓이면 if 문장을 통째로 지나서 다음 줄로 간다.

| `m` | `m.equals("냉면")` | `continue` | 출력 |
|---|---|---|---|
| 국밥 | false | 실행 안 함 | `국밥 ` |
| 냉면 | **true** | 실행 → 아래 줄 건너뜀 | |
| 라면 | false | 실행 안 함 | `라면 ` |

### 깨달음
`continue`도 if 안에 있으면 if 규칙을 따른다. 반복문 추적은 **원소마다 조건 값(true/false)부터** 적고 나서 출력을 쓴다. `while` + `continue`의 함정은 [2주차 deep-dive](week02-deep-dive.md)에 있다.

---

## 3. Iterator는 값을 복사하고, 꺼내면 지울까?

### 처음 생각 (오답)
- `iterator()`를 부르면 컬렉션의 값이 Iterator 쪽으로 **복사**된다고 생각했다.
- `next()`로 꺼내면 원본에서 그 값이 **빠진다**고 생각했다. 그러면 다 돈 뒤에 `size()`는 0이 된다.
- 설명하다가 `ArrayList`를 "배열"이라고 불렀다.

### 원리 (직접 확인)
```java
ArrayList<String> books = new ArrayList<>();
books.add("토지");
books.add("태백산맥");

Iterator<String> it = books.iterator();
while (it.hasNext()) {
    System.out.print(it.next() + " ");
}
System.out.println("/ " + books.size());   // 토지 태백산맥 / 2
```
Iterator는 **책갈피**다. 값을 들고 있지 않고 "지금 어디까지 읽었나" 위치만 기억한다.

```
처음        [▼ 토지] [태백산맥]        hasNext → true
next() 1번  [토지 ▼] [태백산맥]        "토지"를 읽고 한 칸 이동
next() 2번  [토지] [태백산맥 ▼]        "태백산맥"을 읽고 한 칸 이동
            hasNext → false → 반복 끝   원본은 처음 그대로
```
- 직접 세 보니 `hasNext()` 검사는 3번, 반복 몸통은 2번이었다. 마지막 false를 확인하는 한 번이 더 있다

| | 배열 `String[]` | `ArrayList<String>` |
|---|---|---|
| 길이 | 만들 때 고정 | 넣는 대로 늘고 줄어듦 |
| 개수 | `arr.length` (괄호 없음) | `list.size()` |
| 읽기 | `arr[0]` | `list.get(0)` |

`ArrayList`는 속에서 배열을 **쓰는** 클래스일 뿐 배열 자체는 아니다.

### 깨달음
꺼내는 것과 지우는 것은 다른 일이다. Iterator는 원본을 그대로 둔 채 **위치만 옮긴다**. 그래서 몇 번을 돌아도 `size()`는 그대로다.

---

## 4. `new 인터페이스() { }`는 인터페이스로 객체를 만든 것 아닐까?

### 의문
```java
interface Speaker {
    void speak();
}

Speaker s = new Speaker() {
    public void speak() { System.out.println("안녕하세요"); }
};
```
인터페이스는 `new`가 안 된다고 정리했는데, 이 코드는 `new Speaker()`를 쓰고도 잘 돈다.

### 처음 생각 (오답)
`new Speaker()`가 보이니 이미 인터페이스로 객체를 만든 것이고, 그렇다면 컴파일 에러가 나야 한다고 생각했다. 왼쪽에 `Speaker`를 쓰는 것과 오른쪽에 쓰는 것을 구분하지 못했다.

### 원리
한 줄을 `=` 기준으로 나눠 읽는다.

| 위치 | 하는 일 | 인터페이스 |
|---|---|---|
| 왼쪽 `Speaker s` | 변수 타입. 부를 수 있는 메서드를 정함 | 처음부터 가능 |
| 오른쪽 `new Speaker();` | 인터페이스 자체로 객체 생성 | **불가** |
| 오른쪽 `new Speaker() { ... };` | Speaker를 구현한 **이름 없는 클래스**를 만들고 그 객체를 생성 | 가능 |

```java
new Speaker();   // error: Speaker is abstract; cannot be instantiated
```
`{ }`가 붙으면 자바가 아래 일을 차례로 한다.
1. Speaker를 구현한 이름 없는 클래스를 그 자리에서 만든다
2. 그 클래스로 객체를 만든다
3. 객체의 **주소**를 변수 `s`에 저장한다

```java
System.out.println(s.getClass().getName());   // SpeakerTest$1
System.out.println(s instanceof Speaker);     // true
```
`getClass()`는 실제 객체 기준이다. 결과가 `Speaker`가 아니라 `SpeakerTest$1`(SpeakerTest 안의 첫 번째 익명 클래스)이다. `Animal a = new Dog();`에서 왼쪽이 Animal, 실제 객체가 Dog였던 것과 같은 구조다.

### 깨달음
"인터페이스는 `new` 불가"는 **오른쪽** 이야기다. 몸체 `{ }`가 붙으면 인터페이스가 아니라 그걸 구현한 클래스의 객체가 만들어진다. 그래서 `{ }` 안에서 추상 메서드를 **전부** 구현해야 한다. 따로 외웠던 "추상 메서드는 자식이 다 채워야 한다"가 익명 클래스에도 그대로 적용된다.

---

## 5. 익명 클래스에서 `public`을 빼면 default일까, public abstract일까?

### 의문
```java
Speaker s = new Speaker() {
    void speak() { System.out.println("안녕하세요"); }   // public이 없음
};
```
에러인 건 알았는데, 아무것도 안 쓰면 인터페이스처럼 자동으로 `public abstract`가 붙는 건지 default가 되는 건지 헷갈렸다. 끝에 `;`이 빠진 코드도 "에러"라고만 하고 이유를 대지 못했다.

### 원리
아무것도 안 썼을 때의 뜻은 **어디에 쓰였느냐**로 정해진다.

| 위치 | 아무것도 안 쓰면 |
|---|---|
| 인터페이스 안 (`interface Speaker { void speak(); }`) | 자동 `public abstract` |
| 클래스 안 (일반·추상·**익명** 클래스 모두) | 접근 제한자 default (같은 패키지만) |

익명 클래스의 `{ }` 안은 **클래스 몸체**다. 그래서 `void speak()`는 default가 되고, public인 인터페이스 메서드를 더 좁은 범위로 오버라이딩한 셈이 된다.

```
error: speak() in <anonymous Main$1> cannot implement speak() in Speaker
  attempting to assign weaker access privileges; was public
```

`;`은 이 줄 전체가 `int x = 5;`와 같은 **변수 선언 문장 하나**라서 필요하다. 중간에 `{ }`가 길게 들어 있을 뿐이다.

```java
class Bell { }                          // 클래스 선언: 끝에 ; 없음
Speaker s = new Speaker() { ... };      // 변수 선언 문장: 끝에 ;
```
빠뜨리면 `error: ';' expected`

### 깨달음
"생략하면 무엇이 붙나"는 키워드 하나만 보고 정할 수 없다. **인터페이스 안인지 클래스 안인지**를 먼저 본다. 에러를 판단할 때도 "에러다"에서 멈추지 않고 어떤 규칙에 걸렸는지까지 말할 수 있어야 고칠 수 있다.

---

## 6. default 메서드가 섞이면 람다를 쓸 수 있을까?

### 처음 생각 (오답)
```java
interface Lamp {
    void on();
    default void off() { System.out.println("끄기"); }
}
interface Light {
    default void dim() { System.out.println("어둡게"); }
}

Lamp l = () -> System.out.println("켜기");     // 판단하지 못함 → 실제: 가능
Light g = () -> System.out.println("밝게");    // 내 생각: 가능  → 실제: 컴파일 에러
```
- `Lamp`는 메서드가 두 개라서 람다가 안 될 것 같기도 하고, default는 이미 완성돼 있으니 될 것 같기도 해서 판단하지 못했다.
- `Light`는 default가 이미 구현돼 있어도 "다시 써서 덮어쓰면 되니까" 람다로 될 거라고 봤다.

### 원리
람다는 이름 없이 **빈칸 하나를 채우는** 문법이다. 그래서 세는 것은 메서드 전체가 아니라 **추상 메서드(빈칸)**다.

| 인터페이스 | 빈칸 (추상 메서드) | 이미 채워진 칸 | 람다 |
|---|---|---|---|
| `Lamp` | `on` 1개 | `off` (default) | O |
| `Light` | **0개** | `dim` (default) | X |

```java
Lamp l = () -> System.out.println("켜기");
l.on();     // 켜기   ← 람다가 채운 on
l.off();    // 끄기   ← default 원래 몸체
```
```
error: incompatible types: Light is not a functional interface
    no abstract method found in interface Light
```
default를 **다시 쓰는 것(오버라이딩)**은 클래스에서만 할 수 있다.
```java
class Stand implements Light {
    public void dim() { System.out.println("스탠드 어둡게"); }   // OK
}
```
부모 인터페이스에서 물려받은 추상 메서드도 빈칸으로 센다. `interface PlayPause extends Play { void pause(); }`는 `play` + `pause` 2개라서 람다가 안 된다.

### 깨달음
람다 조건은 **"추상 메서드가 정확히 1개"** 하나뿐이다. 물려받은 것은 세고, default·static은 빼고, 0개와 2개 이상은 둘 다 안 된다. 인터페이스를 보면 빈칸 개수부터 센다.

---

## 정리

| 의문 / 착각 | 바로잡은 규칙 |
|---|---|
| Set·Map도 `add`·`put` 하면 쌓임 | List는 쌓고, **Set은 무시, Map은 값만 덮어씀** |
| `get`이 같은 키의 값을 여러 개 돌려줌 | 키 하나에 값 **하나** |
| `continue`가 있으면 무조건 건너뜀 | **조건이 참일 때만** |
| Iterator는 복사 / `next()`는 삭제 | **위치만** 기억, 원본 그대로 |
| `ArrayList` = 배열 | 배열을 **속에 쓰는** 클래스. 길이 고정 X, `size()` |
| `new 인터페이스() { }` = 인터페이스로 객체 생성 | **이름 없는 구현 클래스**의 객체 (`getClass` → `XXX$1`) |
| 익명 클래스 안에서 생략 = public abstract | 클래스 몸체라 **default** → public 빼면 에러 |
| 익명 클래스 끝 `}` | 변수 선언 문장이라 **`};`** |
| default가 섞이면 람다 불가 | 추상 메서드가 **1개**면 가능 |
| default만 있어도 덮어쓰면 람다 가능 | 추상 메서드 **0개** → 불가. 덮어쓰기는 클래스에서 |

---

### HashSet은 중복을 어떻게 알아낼까 (2026-12-12)
- HashSet이 새 값이 이미 있는지 확인하는 방법으로 "`iterator()`로 칸 번호를 구하고 `hasNext()`로 비교한다"를 골랐다 (정답: `hashCode()`로 칸 번호를 구하고, 그 칸 안에서 `equals()`로 비교)
- 그다음 equals·hashCode를 오버라이딩한 클래스를 HashSet에 넣는 코드를 보고는 오버라이딩한 부분이 컴파일 에러라고 봤다. 그 줄들이 정확히 무슨 일을 하는지, 둘 다 지우면 에러가 나는지도 헷갈렸다

```java
class Fruit {
    String name;
    Fruit(String name) { this.name = name; }

    public boolean equals(Object o) {         // 같은 칸 안에서 비교하는 규칙
        if (!(o instanceof Fruit)) return false;
        Fruit other = (Fruit) o;              // Object로 받았으니 다운캐스팅
        return name.equals(other.name);       // 이름 글자가 같으면 같은 과일
    }

    public int hashCode() {                   // 칸 번호를 정하는 규칙
        return name.hashCode();               // 이름이 같으면 같은 칸
    }
}

HashSet<Fruit> basket = new HashSet<>();
basket.add(new Fruit("귤"));
basket.add(new Fruit("배"));
basket.add(new Fruit("귤"));
System.out.println(basket.size());   // 2
```

| 상태 | `size()` | 이유 |
|---|---|---|
| 둘 다 오버라이딩 | 2 | 같은 이름 → 같은 칸 → `equals` true → 중복이라 무시 |
| 둘 다 지움 | 3 (에러 아님) | Object에게 물려받은 것이 **주소** 기준. `new`로 만든 귤 두 개는 다른 객체 |

- 지워도 컴파일 에러는 나지 않는다. `equals`·`hashCode`는 모든 클래스가 Object에게서 이미 물려받은 메서드라, 오버라이딩은 그 규칙을 바꾸는 것뿐이다
- `iterator()`는 담긴 값을 하나씩 꺼내 보는 도구일 뿐 중복 확인과는 상관없다

---

### 부모가 클래스인 익명 클래스 (2026-12-13)
일반 클래스(Animal)로 만든 익명 클래스를 보고 "자식 클래스가 사라졌는데? 그냥 부모 클래스에 자식 sound 메서드를 넣은 거잖아"라고 생각했다. §4에서 인터페이스로 볼 때는 이해했는데, 부모가 일반 클래스가 되니 다시 헷갈렸다.

```java
class Pet {
    void sound() { System.out.println("..."); }
    void move()  { System.out.println("걷는다"); }
    void eat()   { System.out.println("먹는다"); }
}

public class PetTest {
    public static void main(String[] args) {
        Pet a = new Pet() {                               // Pet을 상속한 이름 없는 자식
            void sound() { System.out.println("멍멍"); }
            void move()  { System.out.println("뛴다"); }
        };
        Pet b = new Pet();                                // 진짜 Pet

        a.sound();   // 멍멍
        a.move();    // 뛴다
        a.eat();     // 먹는다 (안 건드려서 물려받음)
        b.sound();   // ...    ← Pet이 바뀌었다면 여기도 멍멍이어야 한다
        System.out.println(a.getClass().getName());                   // PetTest$1
        System.out.println(a.getClass().getSuperclass().getName());   // Pet
    }
}
```
컴파일하면 `Pet.class`, `PetTest.class`, `PetTest$1.class` 세 개가 생긴다.

| 확인한 것 | 결과 | 뜻 |
|---|---|---|
| `b.sound()` | `...` | 부모 Pet은 그대로 |
| `a`의 클래스 | `PetTest$1` | a는 Pet이 아니라 다른 클래스의 객체 |
| `PetTest$1`의 부모 | `Pet` | `PetTest$1`은 Pet을 상속한 자식 |

- `new Pet()`과 `new Pet() { ... }`는 완전히 다르다. 뒤에 `{ }`가 붙으면 "Pet을 상속한 이름 없는 자식 클래스를 만들고 그 객체를 만든다"는 뜻이다
- 일반 자식 클래스와 규칙이 같다. 바꿀 메서드만 골라서 오버라이딩하고(sound, move), 안 건드린 메서드(eat)는 물려받는다
- 새 메서드를 추가해도 부를 수는 없다. 변수 타입이 Pet이라 Pet에 없는 메서드는 `cannot find symbol`이고, 이름이 없으니 다운캐스팅할 타입도 없다
- 람다로는 바꿀 수 없다. `Pet c = () -> ...;` → `Pet is not a functional interface`

| 부모 | 익명 클래스 | 람다 |
|---|---|---|
| 클래스 (Pet) | O | X |
| 인터페이스, 추상 메서드 여러 개 | O | X |
| 인터페이스, 추상 메서드 1개 (Runnable) | O | O |

익명 클래스는 부모를 고치는 게 아니라 `class 이름 extends 부모 { }` 정의와 `new`를 한 번에 하면서 이름만 뺀 것이다. 이름이 안 보일 뿐, 자식 클래스는 컴파일러가 `$1`로 만들어 둔다.
