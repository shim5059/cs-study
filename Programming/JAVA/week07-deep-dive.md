# 7주차 Deep Dive · 업캐스팅 메서드 호출을 "진짜로" 이해하기까지

> 개념 요약: [week07.md](week07.md)
>
> 5주차부터 계속 같은 곳(업캐스팅된 변수의 메서드 호출)에서 틀렸다. 며칠에 걸쳐 여러 비유를 시도한 끝에 원리를 잡았다. 그 과정을 그대로 남긴다.

---

## 1. 출발점: 무엇을 모르는지 몰랐다

### 처음 생각 (오답)
```java
class Bird { void fly() { System.out.println("날다"); } }
class Eagle extends Bird {
    void fly()  { System.out.println("높이 날다"); }
    void hunt() { System.out.println("사냥"); }
}

Bird b = new Eagle();
b.fly();    // 내 답: 날다         (정답: 높이 날다)
b.hunt();   // 내 답: 사냥 정상 출력 (정답: 컴파일 에러)
```
내 설명은 "부모를 먼저 보고, 부모에 hunt가 없으니 자식 것을 실행한다"였다. 찾는 순서도, 에러가 나는 이유도 모두 거꾸로였다.

### 진짜 원인
`Bird b = new Eagle();`에서 **`Bird`와 `Eagle`이 각각 무슨 일을 하는지** 몰랐다. 둘 다 "타입"이라는 것만 알고 역할을 구분하지 못했다.

---

## 2. 해결: 두 타입은 하는 일이 하나씩이다

```
Bird      b   =   new Eagle();
 ↑                     ↑
변수 타입               객체 타입
"이 메서드 불러도 돼?"    "실제로 누구 걸 실행해?"
 → 허락만 함             → 실행을 정함
```

메서드 호출 `b.m()`은 **검사 2번**이다.

```
① 컴파일 때: 변수 타입이 "가진" 메서드에 m이 있나?
             없으면 → 컴파일 에러, 끝
② 실행 때:   실제 객체 기준으로 실행
             (객체가 오버라이딩했으면 그것, 아니면 물려받은 것)
```

### 스스로 확인한 경우의 수

| 부모(변수 타입)에 m | 자식(객체)에 m | 결과 |
|---|---|---|
| 있음 | 있음 (오버라이딩) | **자식** 것 실행 |
| 있음 | 없음 | 물려받은 **부모** 것 실행 |
| **없음** | 있음 | **컴파일 에러** (허락 못 받음) |

세 번째 줄이 `b.hunt()`다. 실제 객체가 hunt를 갖고 있어도 **허락을 못 받아서** 객체까지 가지도 못한다.

---

## 3. "가진 메서드"는 눈에 보이는 것만이 아니다

### 처음 생각 (오답)
```java
interface MakeDonut {
    default void make() { System.out.println("도넛을 만듭니다."); }
}
class Donut implements MakeDonut { }   // 안이 비어 있음

Donut d = new Donut();
d.make();   // 내 답: Donut 안에 make가 없으니 컴파일 에러
```

### 원리
"변수 타입이 가진 메서드" = **직접 쓴 것 + 물려받은 것**

```
Donut이 가진 메서드
 ├─ 직접 쓴 것:   없음
 └─ 물려받은 것:  make()  ← implements MakeDonut (default)
```
`d.make()` → 허락 O → 물려받은 make 실행 → `도넛을 만듭니다.`

`b.hunt()`가 에러였던 건 Bird가 hunt를 **직접 쓰지도, 물려받지도 않아서**다. 그래서 **"클래스 안에 없다"고 판단하기 전에 `extends`, `implements` 뒤를 먼저 본다.**

---

## 4. 가장 오래 막힌 곳: 부모 메서드 "안에서" 부른 메서드

### 처음 생각 (오답)
```java
class Animal {
    void sound() { System.out.println("..."); }
    void eat() {
        System.out.println("냠냠");
        sound();                      // ← 여기
    }
}
class Cat extends Animal {
    void sound() { System.out.println("야옹"); }
}

Animal a = new Cat();
a.sound();   // 내 답: 야옹      ✅
a.eat();     // 내 답: 냠냠 / ... ❌ (정답: 냠냠 / 야옹)
```
`a.sound()`는 맞혔는데 `eat()` 안의 `sound()`는 `...`이라고 했다. "eat 코드가 Animal에 적혀 있으니 그 안의 sound도 Animal 것"이라고 생각했다.

### 시도한 설명들
1. **2층집 비유** (1층 Animal, 2층 Cat, 호출은 항상 2층부터) → 그림은 이해했지만 eat 안의 호출에는 적용이 안 됐다
2. **this와 메서드 목록표** → `this`라는 새 단어가 나와서 오히려 더 헷갈렸다
3. **짧은 질문을 하나씩 주고받기** → 여기서 풀렸다

### 풀린 질문
> eat 안의 `sound();`는 `a.sound();`를 한 번 더 부르는 것과 같다. 그럼 뭐가 출력될까?

이미 맞혔던 ①번 `a.sound()`와 **같은 것**으로 연결하니 바로 "야옹"이 나왔다.

### 원리
```
a.eat()
 └ Cat에 eat 없음 → 물려받은 Animal.eat 실행
     ├ "냠냠"
     └ sound()   ← 지금 eat을 실행하는 건 a의 객체(Cat)
                  → a.sound()와 같음 → Cat.sound → "야옹"
```
코드가 **적힌 곳**(Animal)과 코드를 **실행하는 객체**(Cat)는 다르다. 엄마가 쓴 레시피에 "네 목소리로 울어라"라고 적혀 있어도, 고양이가 따라 하면 "야옹"이다.

```java
Animal z = new Animal();
z.eat();     // 냠냠 / ...   ← 진짜 Animal 객체일 때만 "..."
```

### 깨달음
**부모 메서드 안에서 부른 메서드도, 처음 호출한 그 객체 기준으로 다시 검사 2번을 한다.** `super.m()`만 예외로 부모 것으로 바로 간다.

---

## 5. 캐스팅은 객체를 만들지 않는다

### 처음 생각 (오답)
```java
Animal c = a;
Cat k = (Cat) c;
```
`(Cat) c`를 `new Cat()`처럼, 즉 Cat 객체를 **새로 만드는 것**으로 읽었다. 또 `(Cat) c`를 하면 **c 자체의 타입이 Cat으로 바뀐다**고 생각했다.

### 원리 (직접 확인)
```java
Cat d1 = new Cat();
Animal d2 = d1;
Cat d3 = (Cat) d2;

System.out.println(d1 == d2);   // true  같은 객체
System.out.println(d1 == d3);   // true  같은 객체

Cat other = new Cat();
System.out.println(d1 == other);   // false  new는 새 객체
```

| | 바뀌나? |
|---|---|
| 객체 | **안 바뀜, 새로 안 생김** |
| `c`의 변수 타입 | **안 바뀜** (계속 Animal → `c.climb()`은 여전히 에러) |
| 새 변수 `k` | Cat 타입으로 **같은 객체**를 가리킴 |

`(Cat)`이 필요한 이유는 컴파일러가 `c`를 Animal로만 알기 때문이다. Animal 변수에는 Dog이 들어 있을 수도 있으니, "이 안에 Cat이 있다"고 **약속**해 줘야 한다. 약속이 틀리면 실행 중에 `ClassCastException`이 난다.

### 그림을 그리는 규칙을 바꿨다
처음엔 줄마다 객체를 새로 그리고, 화살표를 **타입 이름(Sellable)**으로 향하게 그렸다.

```
❌ 처음 그림                         ✅ 고친 그림
d1 → (ChocoDonut)                   d1 [ChocoDonut] ─┐  pay, pack, smell
d2 → [Sellable] ← (Choco)(Choco)    d2 [Sellable]   ─┼─▶ ( ChocoDonut 객체 1개 )
d3 → (Choco)(Choco)(Choco)          d3 [ChocoDonut] ─┘  pay, pack, smell
                                    (d2는 pay, pack만 허락)
```
- 왼쪽 네모 = **변수** (이름 [타입] + 허락되는 메서드)
- 오른쪽 동그라미 = **객체**, `new` 줄에서만 하나 추가
- 화살표는 항상 **객체**로

---

## 6. 추상 클래스에서 헷갈린 것

### 처음 생각 (오답)
- 추상 메서드를 **다 구현한** 자식에도 `abstract`를 붙여야 한다고 봤다.
- `new Shape()`(추상 클래스)를 "쓸 이유가 없는 코드"라고만 하고 에러인 줄 몰랐다.
- 반대로 `abstract`가 붙은 자식이 추상 메서드를 일부만 구현한 것은 에러라고 봤다.

### 원리
```java
abstract class Animal {
    abstract void sound();
    abstract void move();
}
abstract class Bird extends Animal {     // move만 구현, sound는 다음 자식에게 넘김 → OK
    void move() { System.out.println("난다"); }
}
class Eagle extends Bird {               // 남은 sound를 구현 → 일반 클래스 완성
    void sound() { System.out.println("끼룩"); }
}
class Sparrow extends Bird { }           // 컴파일 에러: sound가 아직 비어 있음
```
```
Animal (숙제 2개: sound, move)
  └ Bird (move 해결, sound 넘김) ← abstract라 OK
      ├ Eagle (sound 해결) ← 숙제 끝, new 가능
      └ Sparrow (sound 안 함, abstract도 없음) ← 에러
```

### 깨달음
`abstract`는 "**아직 비어 있는 메서드가 남아 있다**"는 표시다. 다 채우면 붙이지 않고, 덜 채웠으면 붙여서 숙제를 넘긴다.

---

## 7. 인터페이스에서 헷갈린 것

| 처음 생각 (오답) | 원리 |
|---|---|
| 인터페이스에 없는 추가 메서드에도 `public`이 필수? | `public` 필수는 **인터페이스에 약속된 메서드만** (원래 public이라 좁힐 수 없음) |
| `public`과 `void` 중 하나만 쓰나? | `public` = 접근 제어자, `void` = 반환형. **역할이 다름** |
| 인터페이스는 변수를 못 가진다 | 쓰면 자동으로 **상수**(`public static final`)가 됨. 읽기 O, 수정 X |
| `static` 메서드도 `d.printStart()`로 부른다 | 인터페이스 static은 **물려받지 않음** → `인터페이스이름.메서드()`만 |
| 여러 인터페이스에 같은 이름 추상 메서드가 있으면 충돌? | 클래스가 **한 번만 구현**하면 둘 다 해결 |
| 추상 클래스로 여러 개 상속하면 되지 않나? | 추상 클래스도 클래스라 `extends`는 **1개만** |

```java
interface A { int x = 10; }
// A.x = 20;   // 컴파일 에러: cannot assign a value to static final variable x
```

---

## 8. 생성자 흐름에서 헷갈린 것

### 처음 생각 (오답)
1. `Donut d = new Donut();` 줄에서 생성자가 실행되며 **출력이 나오는 것**을 놓쳤다.
2. `this("철수")`로 넘어간 생성자에 **숨은 `super()`**가 있다는 걸 놓쳐서 부모 생성자 출력을 빼먹었다.
3. 직접 그린 그림에서 "Grandfather → Father → Son 순으로 생성자 **호출**"이라고 썼다 (호출 순서는 반대).
4. 같은 그림에 `class Grandfather() {`처럼 **클래스 선언에 괄호**를 붙였다.

### 원리
```java
class Father {
    Father() { System.out.println("아버지 생성자"); }
}
class Son extends Father {
    Son() {
        this("철수");                      // this가 있으면 super()는 자동으로 안 들어감
        System.out.println("Son 기본 생성자");
    }
    Son(String name) {
        // super();  ← this가 없는 이쪽에 숨어 있음
        System.out.println("Son 이름 생성자: " + name);
    }
}
new Son();
// 아버지 생성자
// Son 이름 생성자: 철수
// Son 기본 생성자
```
```
호출:         Son() → Son(String) → Father()      (아래 → 위)
실행 완료:    Father → Son(String) → Son()         (위 → 아래)
```
```java
class Grandfather {          // 클래스 선언: 괄호 없음
    Grandfather() { }        // 생성자: 괄호 있음
}
```

### 깨달음
- `new` = 객체 생성 + **생성자 실행**. 코드를 읽을 때 생성자부터 표시해 둔다
- 어떤 경로로 가든 **부모 생성자는 반드시 한 번, 가장 먼저** 실행된다

### 다시 틀린 것

**5. 부르지 않은 부모 생성자도 실행된다고 생각했다**

```java
class Test1 {
    Test1() { System.out.print('X'); }
    Test1(char a) { this(); System.out.print(a); }
}
class Test2 extends Test1 {
    Test2() { super(); System.out.print('Y'); }
    Test2(char a) { this(); System.out.print(a); }
}
Test1 t1 = new Test2('Z');
```
내 답: `XYZZ` (정답: `XYZ`)

`Test2()`의 `super()`는 **인자가 없으니** `Test1()`만 부른다. `Test1(char a)`는 아무도 부르지 않아서 실행되지 않는다. 이름이 같은 생성자라고 다 실행되는 게 아니라 **누가 불렀는지**를 따라가야 한다. 같은 구조의 `new B(7)` → `A1B7` 문제는 맞혔다.

**6. 부모 생성자 안의 오버라이딩 호출: 결과는 맞았지만 이유가 틀렸다**

```java
class A {
    A() { print(); }
    void print() { System.out.print("A "); }
}
class B extends A {
    int x = 7;
    B() { print(); }
    void print() { System.out.print("B" + x + " "); }
}
new B();   // B0 B7
```
`B0 B7`은 맞혔는데, 첫 번째가 0인 이유를 "**x가 A에 정의되지 않았기 때문**"이라고 적었다.

x는 처음부터 B 객체 안에 칸이 **있다**. 0인 이유는 **B의 필드 초기화(`x = 7`)가 부모 생성자 A()가 끝난 뒤에야 일어나기 때문**이다. A에 `int x = 3;`을 추가해도 결과가 똑같이 `B0 B7`인 것으로 확인했다 (B의 print는 B의 x를 읽음).

| 시점 | B의 x |
|---|---|
| 객체 생성 직후 | 0 (기본값) |
| A() 안에서 B의 print | **0** |
| A() 끝난 뒤 필드 초기화 | 7 |
| B() 몸체의 print | 7 |

---

## 9. 이 과정에서 만든 "코드 읽는 순서"

같은 실수를 반복하지 않으려고 정한 순서다.

1. `extends`, `implements`만 보고 **관계도**를 그린다
2. 각 클래스에서 **생성자, 같은 이름 메서드(오버라이딩), `super.`/`this.`/그냥 호출, `static`**에 표시한다
3. **main을 한 줄씩** 읽으며 줄의 종류를 판단한다
   - `new` → 객체 추가 + 생성자로 점프
   - `=` / 캐스팅 → 변수만 추가, 화살표는 기존 객체로
   - `x.m()` → 허락(변수 타입) → 실행(객체 타입)
   - `인터페이스이름.m()` → static 실행
4. 메서드 안에서 또 호출하면 **같은 객체 기준**으로 3번 반복
5. 옆에 **출력 결과**와 **변수-객체 그림**을 계속 갱신한다

---

## 10. `Class`와 `impleiments`
### 처음 생각 (오답)
```java
Class StrawberryDonut extends Donut impleiments Sellable { ... }
```
손으로 쓸 때 첫 글자를 습관처럼 대문자로 썼고, implements 철자도 틀렸다. `Class` 대문자는 세 번이나 반복했다.

### 원리
```
error: class, interface, enum, or record expected
```
- 자바 예약어는 **전부 소문자**다: `class`, `interface`, `abstract`, `extends`, `implements`
- 대문자로 시작하는 건 내가 만든 클래스 이름(`Donut`)이나 자바가 만든 클래스(`String`, `Thread`)다. `Class`라는 클래스도 따로 있어서 더 헷갈린다

### 깨달음
선언 줄을 다 쓰면 왼쪽부터 소리 내서 읽는다. "소문자 class, 이름, 소문자 extends, 부모, 소문자 implements(임-플-리-먼츠), 인터페이스."

---

## 정리

| 착각 | 바로잡은 규칙 |
|---|---|
| 부모 먼저 보고 없으면 자식 | ① 변수 타입이 **허락** ② **객체**가 실행 |
| 부모에 없고 자식에만 있으면 정상 | **컴파일 에러** |
| 클래스 안이 비면 메서드 없음 | **물려받은 것**도 가진 것 |
| 부모 메서드 안의 호출은 부모 것 | **처음 호출한 객체** 기준 |
| 캐스팅 = 새 객체 / 원래 변수 타입 변경 | 객체 그대로, **새 변수**가 같은 객체를 가리킴 |
| 다 구현한 자식도 abstract | 비어 있는 메서드가 **남아 있을 때만** |
| new 줄은 출력 없음 | **생성자가 실행**됨 |
| this()로 가면 super 없음 | **도착한 생성자**에 숨은 super() |
| 같은 이름 생성자는 다 실행 | **불린 생성자만** 실행 (인자 모양으로 결정) |
| 부모 생성자 안에서 자식 필드가 0인 건 부모에 필드가 없어서 | 자식 필드 초기화는 **부모 생성자가 끝난 뒤** |

---

### 또 틀린 것 (2026-11-13) — 생성자 안의 오버라이딩, 3번째

**첫 번째 문제**
```java
class A {
    int n = 10;
    A() { System.out.print("A" + get() + " "); }
    int get() { return n; }
}
class B extends A {
    int n = 20;
    B() { super(); System.out.print("B" + get() + " "); }
    int get() { return n; }
}
A obj = new B();
System.out.print(obj.n);
```
내 답: `A20 B20` (정답: `A0 B20 10`)
- 실제 객체가 B라서 B의 get이 불린다는 건 맞혔다
- 그 시점 B의 n이 아직 **0**인 것, 25번 줄 `obj.n`(필드는 **변수 타입 A** → 10)을 빠뜨림

**두 번째 문제**
```java
class P {
    int v = 1;
    P() { show(); }
    void show() { System.out.print("P" + v + " "); }
}
class C extends P {
    int v = 2;
    C() { show(); }
    void show() { System.out.print("C" + v + " "); }
}
P p = new C();
p.show();
System.out.print(p.v);
```
내 답: `P0 C0 P1 1` (정답: `C0 C2 C2 1`)
- 이번엔 P() 안의 show()와 `p.show()`를 **P 버전**이라고 봄

| 순서 | 실행 | 출력 | C의 v |
|---|---|---|---|
| 1 | `C()` → 숨은 super() → `P()` 안의 show() → **C의 show** | `C0` | 0 |
| 2 | P() 끝 → C 필드 초기화 | | 2 |
| 3 | `C()` 안의 show() | `C2` | 2 |
| 4 | `p.show()` → 메서드는 실제 객체 → **C의 show** | `C2` | |
| 5 | `p.v` → 필드는 **변수 타입 P** | `1` | |

> **메서드 = 실제 객체(new 뒤), 필드 = 변수 타입(앞)**. 생성자 안이든 `p.`이든 예외 없음. P가 등장하는 건 필드뿐

---

### 키워드 철자 (2026-11-14)
추상 메서드 키워드를 `abstracts`로 씀 → 정답 **`abstract`**. 키워드는 철자가 하나만 달라도 다른 단어라 컴파일 오류가 난다. 끝에 s가 붙는 건 `extends`, `implements` 쪽이다.

| 키워드 | 쓰임 |
|---|---|
| `abstract` | 추상 메서드·추상 클래스 |
| `extends` | 클래스 상속 |
| `interface` / `implements` | 인터페이스 정의 / 구현 |

---

### 다시 틀린 것 (2026-12-11) — 자식에만 있는 메서드
```java
class Car {
    void drive() { System.out.println("달린다"); }
}
class Taxi extends Car {
    void meter() { System.out.println("미터기 켜기"); }
}

Car c = new Taxi();
c.meter();   // 내 생각: 미터기 켜기 → 실제: 컴파일 에러
```
```
error: cannot find symbol
  symbol:   method meter()
  location: variable c of type Car
```
§1과 같은 실수를 또 했다. 이번에는 "그럼 부모에도 같은 메서드가 있고, 자식이 그걸 오버라이딩까지 해야 에러가 안 나는 건가?"라는 질문이 생겼다.

답은 **오버라이딩은 필수가 아니다.** 허락(컴파일)에 필요한 건 변수 타입 Car가 그 메서드를 **가지고 있느냐**뿐이고, 자식이 고쳤는지는 실행 결과만 바꾼다.

```java
class Bus extends Car {
    void drive() { System.out.println("정류장마다 선다"); }   // 오버라이딩
}

Car c = new Taxi();   c.drive();   // 달린다          (Taxi는 안 고침 → 물려받은 Car 것)
Car b = new Bus();    b.drive();   // 정류장마다 선다  (Bus가 고침 → Bus 것)
```

| 부모(변수 타입)에 있나 | 자식이 고쳤나 | 결과 |
|---|---|---|
| 있음 | 고침 | 자식 것 |
| 있음 | 안 고침 | 부모 것 |
| 없음 | (상관없음) | **컴파일 에러** |

---

### 추상 클래스의 생성자 (2026-12-11)
`new` 할 수 없는 추상 클래스에 생성자가 있으면 **컴파일 에러**라고 봤다. "어차피 객체를 못 만드는데 생성자가 왜 있나"라는 생각이었다.

```java
abstract class Drink {
    Drink() { System.out.println("컵 준비"); }
    abstract void pour();
}
class Latte extends Drink {
    Latte() { System.out.println("라떼 준비"); }
    void pour() { System.out.println("우유 붓기"); }
}

Drink d = new Latte();   // 컵 준비 / 라떼 준비
```
막혀 있는 건 `new Drink()`처럼 **직접** 만드는 것뿐이다. 자식 `new Latte()`가 만들어질 때 숨은 `super()`가 추상 부모의 생성자를 부르기 때문에, 생성자는 공통 필드를 준비하는 자리로 쓰인다. 필드, 일반 메서드도 마찬가지로 가질 수 있다.

---

### 클래스와 인터페이스를 잇는 키워드 (2026-12-11)
1. `class Kiosk extends Payable`(Payable은 인터페이스)을 정상으로 봤다. "클래스가 인터페이스를 하나만 가져올 때는 extends"라고 생각했다.
2. `class Cafe extends Store implements Payable`처럼 **둘을 같이 쓰면** 에러라고 봤다.
3. 인터페이스가 클래스를 가져오려면 `implements`를 쓴다고 생각했다.
4. 클래스가 인터페이스를 가져오는 것을 "인터페이스 상속"이라고 불렀다.

| 왼쪽 → 오른쪽 | 키워드 | 개수 |
|---|---|---|
| 클래스 → 클래스 | `extends` | 1개 |
| 클래스 → 인터페이스 | `implements` | **개수 상관없이** |
| 인터페이스 → 인터페이스 | `extends` | 여러 개 |
| 인터페이스 → 클래스 | **어떤 키워드로도 불가** | |

```
class Kiosk extends Payable            → error: no interface expected here
class Cafe extends Store implements Payable, Deliverable   → OK (extends 먼저)
interface Payable extends Store        → error: interface expected here
```
`extends` 뒤에는 **같은 종류**가 온다. 클래스가 인터페이스를 가져오는 건 상속이 아니라 **구현**이라서 키워드도 `implements`로 다르다. 이렇게 이름을 정확히 부르니 키워드가 헷갈리지 않았다.

추상 클래스와 인터페이스의 차이를 설명할 때는 처음에 각각의 특징을 따로따로 늘어놓기만 했다. 같은 기준을 세우고 나란히 비교하니 정리가 됐다.

| 기준 | 추상 클래스 | 인터페이스 |
|---|---|---|
| 키워드·개수 | `extends` 1개 | `implements` 여러 개 |
| 안에 들어가는 것 | 필드, 생성자, 일반·추상 메서드 | 상수, 추상·default·static 메서드 (생성자 없음) |
| 용도 | 비슷한 종류의 공통 부모 | 관계없는 클래스에 같은 기능 규격 |

---

### 다시 틀린 것 (2026-12-12) — 자식에만 있는 메서드, 인터페이스 구현의 public

**1. 자식에만 있는 메서드를 또 정상으로 봄**
```java
class Phone {
    void call() { System.out.println("전화"); }
}
class SmartPhone extends Phone {
    void call() { System.out.println("영상 통화"); }
    void browse() { System.out.println("인터넷"); }
}

Phone p = new SmartPhone();
p.call();     // (가)
p.browse();   // (나)
// 내 생각: (가) 영상 통화, (나) 인터넷 → 실제: (나) 때문에 컴파일 에러, 아무것도 출력되지 않음
```
12/11에 정리한 실수가 다음 날 또 나왔다. 다시 풀 때는 에러라는 건 맞혔는데, 이유를 "실제 객체가 자식이라서 부모에 없는 메서드를 실행했기 때문"이라고 썼다.

- 이유가 거꾸로다. 부를 수 있는지는 실제 객체가 아니라 **변수 타입(Phone)**이 정한다. Phone에 `browse`가 없으니 컴파일러가 막는다 (`symbol: method browse()`, `location: variable p of type Phone`)
- `SmartPhone s = (SmartPhone) p; s.browse();`처럼 다운캐스팅하면 변수 타입이 SmartPhone이 되어 부를 수 있다. 이건 맞게 답했다
- (나)를 지우면 (가)는 실제 객체 기준이라 "영상 통화"

**2. 인터페이스 구현에서 public을 빼면**
```java
interface Door {
    void open();
    void close();
}
class AutoDoor implements Door {
    public void open() { System.out.println("열림"); }
    void close() { System.out.println("닫힘"); }      // public 없음
}

Door d = new AutoDoor();
d.open();
d.close();
```
```
error: close() in AutoDoor cannot implement close() in Door
  attempting to assign weaker access privileges; was public
```
처음에는 public이 빠진 걸 못 보고 정상 실행이라고 골랐다. 다시 볼 때는 "public이 없으면 default가 되어 범위가 좁아지니까 에러"라는 이유까지 맞혔는데, 에러 앞줄의 "열림"은 출력된다고 생각했다.

- 컴파일 에러는 실행 전에 나는 에러다. 한 줄이라도 있으면 실행할 클래스 파일이 만들어지지 않아서 어떤 줄도 실행되지 않는다 ([5주차 deep-dive §3](week05-deep-dive.md)). 실제로 컴파일해 보니 `Door.class`만 생기고 `AutoDoor.class`와 main이 있는 클래스는 생기지 않았다
- "에러 줄 앞까지는 출력된다"는 실행 중 예외(ClassCastException 같은)에만 맞는 말이다

| 에러 종류 | 언제 나나 | 앞줄 출력 |
|---|---|---|
| 컴파일 에러 | 실행 전 | **없음** |
| 실행 중 예외 | 그 줄에 도착했을 때 | 그 줄 앞까지는 출력됨 |
