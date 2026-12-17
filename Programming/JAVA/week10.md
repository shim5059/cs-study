# 10주차 · HashSet·HashMap, Iterator, 익명 클래스, 람다

> 헷갈렸던 부분과 해결 과정: [week10-deep-dive.md](week10-deep-dive.md)

> 교재 8장 · `ArrayList`·`LinkedList`는 [9주차](week09.md)에 있다. 모든 코드는 직접 실행해서 결과를 확인했다

## 1. 컬렉션 세 갈래
- **컬렉션 프레임워크**: 여러 값을 묶어서 저장하고 처리하는 클래스 모음 (`java.util`)

| | List | Set | Map |
|---|---|---|---|
| 담는 것 | 값 하나씩 | 값 하나씩 | 키-값 **한 쌍**씩 |
| 번호(인덱스) | 있음 (`get(i)`) | 없음 | 없음 (키로 찾음) |
| 중복 | 허용 | **불가** (같은 값은 무시) | 키는 **불가**, 값은 허용 |
| 대표 클래스 | `ArrayList`, `LinkedList` | `HashSet`, `TreeSet` | `HashMap`, `TreeMap` |

```java
int[] nums = {5, 2, 5, 9, 2};
ArrayList<Integer> list = new ArrayList<>();
HashSet<Integer> set = new HashSet<>();
for (int n : nums) {
    list.add(n);
    set.add(n);
}
System.out.println(list.size() + " " + set.size());   // 5 3
```

### 클래스 이름 읽는 법
| 앞부분 | 뜻 |
|---|---|
| `Array` | 속에 배열을 씀. 번호로 바로 찾기 빠름 |
| `Linked` | 화살표로 연결. `LinkedHashSet`은 넣은 순서를 기억 |
| `Hash` | 해시로 칸을 바로 찾음. 빠르지만 순서 보장 없음 |
| `Tree` | 넣으면 자동 정렬 |

```java
String[] words = {"pear", "apple", "kiwi", "apple"};
// LinkedHashSet → [pear, apple, kiwi]   넣은 순서, 중복 apple 무시
// TreeSet       → [apple, kiwi, pear]   사전 순 정렬
```

- `List`·`Set`·`Map`은 **인터페이스**, `ArrayList`·`HashSet`·`HashMap`은 **구현 클래스**다. 그래서 `List<String> list = new ArrayList<>();`처럼 왼쪽은 인터페이스, 오른쪽은 구현 클래스로 쓸 수 있다 ([7주차](week07.md)의 업캐스팅과 같은 모양)
- 컬렉션도 제네릭 클래스라 `<>` 안에는 **객체 타입만** 들어간다. `ArrayList<int>` ✗ → `ArrayList<Integer>`, `add(3)`의 3은 오토박싱으로 들어감

## 2. HashSet
- 중복 없이 값을 하나씩 담는다. 이미 있는 값을 `add` 하면 에러 없이 **무시**된다
- `add`는 들어갔으면 `true`, 무시되면 `false`를 돌려준다
- 출력 순서는 넣은 순서와 다를 수 있다. 순서가 필요하면 `List`나 `LinkedHashSet`

```java
HashSet<String> tags = new HashSet<>();
System.out.println(tags.add("java"));      // true
System.out.println(tags.add("sql"));       // true
System.out.println(tags.add("java"));      // false (이미 있음 → 무시)
System.out.println(tags.size());           // 2
System.out.println(tags.contains("sql"));  // true
```

### 같은 값인지 어떻게 아나
1. `hashCode()`로 값을 정수(칸 번호)로 바꿔서 **그 칸만** 열어 본다
2. 같은 칸 안에 있는 것들과 `equals()`로 **내용**을 비교한다

- `String`, `Integer`는 둘 다 이미 오버라이딩되어 있어서 내용이 같으면 중복으로 걸러진다
- 직접 만든 클래스는 `equals`와 `hashCode`를 **둘 다** 오버라이딩해야 한다 ([8주차](week08.md)의 equals와 이어지는 부분)

```java
class Seat {
    String code;
    Seat(String code) { this.code = code; }

    @Override
    public boolean equals(Object o) {
        if (o instanceof Seat) {
            return this.code.equals(((Seat) o).code);
        }
        return false;
    }

    @Override
    public int hashCode() { return code.hashCode(); }
}

HashSet<Seat> seats = new HashSet<>();
seats.add(new Seat("A1"));
seats.add(new Seat("A1"));
System.out.println(seats.size());   // 1  (hashCode를 빼면 2: 객체마다 칸 번호가 달라져서 equals까지 가지 못함)
```

## 3. HashMap
- **키**(이름표, 중복 불가)와 **값**(내용, 중복 가능)을 한 쌍으로 담는다
- 같은 키로 다시 `put` 하면 쌍이 늘지 않고 **값만 덮어쓴다**. `size()`는 키의 개수
- 없는 키를 `get` 하면 `null`

```java
HashMap<String, Integer> stock = new HashMap<>();
stock.put("연필", 10);
stock.put("지우개", 4);
stock.put("연필", 12);                          // 같은 키 → 10이 12로 바뀜
stock.put("지우개", stock.get("지우개") + 3);    // 꺼내서(4) 더하고(7) 다시 넣기

System.out.println(stock.size());               // 2
System.out.println(stock.get("연필"));           // 12
System.out.println(stock.get("지우개"));         // 7
System.out.println(stock.get("공책"));           // null
```

### 개수 세기
```java
String[] words = {"dog", "cat", "dog", "owl", "dog"};
HashMap<String, Integer> count = new HashMap<>();
for (String w : words) {
    count.put(w, count.getOrDefault(w, 0) + 1);   // 처음 보는 단어는 0에서 시작
}
System.out.println(count.get("dog") + " " + count.size());   // 3 3
```

| 컬렉션 | 같은 것을 또 넣으면 |
|---|---|
| `ArrayList.add` | 그대로 하나 더 쌓임 |
| `HashSet.add` | 무시 |
| `HashMap.put` (같은 키) | 값만 덮어씀 |

## 4. Iterator
- 컬렉션마다 속 구조가 달라도 **같은 방법으로** 하나씩 꺼내게 해 주는 도구 (인터페이스)
- `Set`처럼 번호가 없어서 `get(i)`를 못 쓰는 컬렉션도 꺼낼 수 있다
- **책갈피**라고 생각하면 된다. 처음에는 첫 원소 **앞**에 꽂혀 있다

| 메서드 | 하는 일 | 책갈피 |
|---|---|---|
| `hasNext()` | 다음 원소가 남았나 (`true`/`false`) | 안 움직임 |
| `next()` | 다음 원소를 읽어서 돌려줌 | 한 칸 이동 |

```java
ArrayList<String> queue = new ArrayList<>();
queue.add("민수");
queue.add("지현");
queue.add("태호");

Iterator<String> it = queue.iterator();     // import java.util.Iterator;
while (it.hasNext()) {
    System.out.print(it.next() + " ");
}
System.out.println("/ " + queue.size());   // 민수 지현 태호 / 3
```

| 시점 | 책갈피 위치 | `hasNext()` | `next()` |
|---|---|---|---|
| 처음 | 민수 앞 | true | 민수 |
| 1번 후 | 지현 앞 | true | 지현 |
| 2번 후 | 태호 앞 | true | 태호 |
| 3번 후 | 끝 | **false** → 반복 종료 | |

- 꺼낸다고 원본에서 지워지지 않고, 값을 복사해 두는 것도 아니다. 위치만 기억한다
- `hasNext()`는 원소 수보다 **한 번 더** 불린다 (마지막 false 확인)
- for-each(`for (String s : queue)`)도 속에서는 Iterator로 돈다

## 5. 익명 클래스
- 인터페이스를 **한 번만** 쓸 거라면 구현 클래스를 따로 만들지 않고, `new` 하는 자리에서 바로 구현한다 (이름 없는 1회용 클래스)

```java
interface Alarm {
    void ring(String time);
}

// 이름 있는 구현 클래스
class Bell implements Alarm {
    public void ring(String time) { System.out.println(time + " 따르릉"); }
}

public class AlarmTest {
    public static void main(String[] args) {
        Alarm a = new Bell();
        a.ring("07:00");                              // 07:00 따르릉

        // 익명 클래스: Bell 같은 클래스를 따로 만들지 않음
        Alarm b = new Alarm() {
            public void ring(String time) {
                System.out.println(time + " 삐삐삐");
            }
        };
        b.ring("07:30");                              // 07:30 삐삐삐

        System.out.println(a.getClass().getName());   // Bell
        System.out.println(b.getClass().getName());   // AlarmTest$1
    }
}
```

### `=` 왼쪽과 오른쪽
| 위치 | 하는 일 | 인터페이스가 와도 되나 |
|---|---|---|
| 왼쪽 `Alarm b` | 변수 타입. 어떤 메서드를 부를 수 있는지 정함 | O |
| 오른쪽 `new Alarm()` (몸체 없음) | 객체 생성 | **X** `Alarm is abstract; cannot be instantiated` |
| 오른쪽 `new Alarm() { ... }` | Alarm을 구현한 **이름 없는 클래스**를 만들고 그 객체를 생성 | O |

- `getClass()` 결과가 `Alarm`이 아니라 `AlarmTest$1`(AlarmTest 안의 첫 번째 익명 클래스)인 게 그 증거다. 인터페이스 자체로 객체를 만든 게 아니다
- 변수 `b`에는 그 객체의 **주소**가 저장된다

### 이름 있는 클래스를 익명 클래스로 바꿀 때
| 확인할 것 | 빠뜨리면 나는 에러 |
|---|---|
| `new 인터페이스() {` 뒤에 몸체 | `Alarm is abstract; cannot be instantiated` |
| 추상 메서드를 **전부** 구현 | `<anonymous AlarmTest$1> is not abstract and does not override abstract method ...` |
| 구현한 메서드에 `public` | `cannot implement ring(String) in Alarm` / `attempting to assign weaker access privileges; was public` |
| 끝에 `};` | `';' expected` |

- 아무것도 안 쓰면 **어디에 있느냐**에 따라 뜻이 다르다
  - 인터페이스 안: 자동으로 `public abstract`
  - 클래스 안(익명 클래스 몸체도 클래스): 접근 제한자 default (같은 패키지만, [5주차 접근 제한자 표](week05.md))
  - 그래서 `public`을 빼면 범위를 좁히는 오버라이딩이 되어 에러
- `Alarm b = new Alarm() { ... };` 전체가 **변수 선언 문장 하나**라서 `;`로 끝난다. `class Bell { }` 선언 뒤에는 `;`이 없다

### 부모가 클래스일 때
- 익명 클래스는 인터페이스뿐 아니라 **일반 클래스**로도 만들 수 있다. `new 클래스() { ... }`는 그 클래스를 **상속한** 이름 없는 자식이다

```java
class Pet {
    void sound() { System.out.println("..."); }
    void eat()   { System.out.println("먹는다"); }
}

Pet a = new Pet() {
    void sound() { System.out.println("멍멍"); }   // 바꿀 메서드만 오버라이딩
};
a.sound();           // 멍멍
a.eat();             // 먹는다 (물려받음)
new Pet().sound();   // ...   (Pet 자체는 그대로)
```
- 부모 메서드가 default 접근이면 오버라이딩할 때 `public`을 안 붙여도 된다 (인터페이스일 때만 `public` 필수)
- 부모에 없는 메서드를 새로 넣어도 변수 타입(Pet) 때문에 부를 수 없다
- 람다로는 바꿀 수 없다 (`Pet is not a functional interface`). 람다는 아래의 인터페이스 조건을 따른다
- "부모 클래스에 메서드를 넣은 것"으로 착각했던 과정: [deep-dive](week10-deep-dive.md)

## 6. 람다
- 익명 클래스를 더 짧게 쓴 것. 이름 없이 **메서드 내용만** 적는다: `(매개변수) -> 실행할 내용`

```java
Alarm c = (time) -> System.out.println(time + " 띵동");
c.ring("08:00");      // 08:00 띵동

Alarm d = time -> System.out.println(time + " 딩동댕");   // 매개변수가 하나면 괄호 생략 가능
d.ring("08:10");      // 08:10 딩동댕
```

### 조건: 추상 메서드가 정확히 1개
람다는 어느 메서드를 채우는지 이름을 쓰지 않는다. 그래서 **채울 빈칸(추상 메서드)이 딱 하나**일 때만 쓸 수 있다 (함수형 인터페이스).

- 부모 인터페이스에서 **물려받은** 추상 메서드도 센다
- `default`·`static` 메서드는 몸체가 있어서 **세지 않는다**

```java
interface Play { void play(); }
interface PlayPause extends Play { void pause(); }
interface Song {
    void play();
    default void info() { System.out.println("곡 정보"); }
}
interface Util {
    static void help() { System.out.println("도움말"); }
}
```

| 인터페이스 | 추상 메서드 | 람다 | 에러 메시지 |
|---|---|---|---|
| `Play` | 1 (`play`) | O | |
| `PlayPause` | 2 (물려받은 `play` + `pause`) | X | `multiple non-overriding abstract methods found` |
| `Song` | 1 (`play`) | O | |
| `Util` | 0 | X | `no abstract method found` |

```java
Song s = () -> System.out.println("노래 재생");
s.play();     // 노래 재생   ← 람다가 채운 play
s.info();     // 곡 정보     ← default는 원래 몸체 그대로
```
- 0개도 안 된다. 람다는 빈칸을 **채우는** 것만 할 수 있고, 이미 있는 default를 덮어쓰는 건 클래스에서 오버라이딩으로 한다
- 자바에 이미 있는 `Runnable`(추상 메서드 `run()` 하나)도 람다로 쓸 수 있다: `Runnable r = () -> System.out.println("run 실행");`

## 7. Map 돌기와 순서
`keySet()`은 키를 전부 모아서 돌려준다. for-each로 키를 하나씩 꺼내고 `get(키)`로 값을 찾는다.

```java
Map<String, Integer> m = new LinkedHashMap<>();
m.put("c", 3);
m.put("a", 1);
m.put("b", 2);
for (String k : m.keySet()) {
    System.out.print(k + "=" + m.get(k) + " ");
}
// c=3 a=1 b=2
```

같은 순서(c, a, b)로 넣고 클래스만 바꿨다.

| 클래스 | 꺼내는 순서 | 결과 |
|---|---|---|
| `HashMap` | 정해져 있지 않음 | 이번엔 a b c였지만 믿으면 안 됨 |
| `LinkedHashMap` | 넣은 순서 | c a b |
| `TreeMap` | 키 오름차순 | a b c |

## 8. 매개변수 2개, 반환값 있는 람다
```java
interface Calc {
    int calc(int a, int b);
}

// 1) 일반 클래스
class Mul implements Calc {
    public int calc(int a, int b) { return a * b; }
}
Calc c1 = new Mul();

// 2) 익명 클래스
Calc c2 = new Calc() {
    public int calc(int a, int b) { return a * b; }
};

// 3) 람다 기본형
Calc c3 = (int a, int b) -> { return a * b; };

// 4) 람다 생략형
Calc c4 = (a, b) -> a * b;

System.out.println("결과: " + c4.calc(3, 4));   // 결과: 12
```
- 매개변수가 2개 이상이면 괄호는 **못 뺀다**. `a, b -> a * b`는 에러
- 한 줄이면 `{ }`와 `return`을 **같이** 뺀다. `(a, b) -> return a * b;`처럼 하나만 빼면 에러
- 바뀌는 건 포장뿐이고 `interface Calc`와 `a * b`는 그대로다
