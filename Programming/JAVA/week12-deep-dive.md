# 12주차 Deep Dive · Runnable과 start, 람다로 줄일 때, 서버 소켓의 흐름, URL 순서

> 개념 요약: [week12.md](week12.md)
>
> **처음 생각 → 원리 → 깨달음** 순서의 기록. 네트워크 코드는 처음엔 줄이 많아 보였는데, "앞 줄이 만든 걸 다음 줄이 쓴다"는 사슬로 읽으니 순서를 외울 필요가 없었다.

---

## 1. Runnable을 쓰면 실행 순서가 보장될까?

### 처음 생각 (오답)
Thread를 상속하는 것보다 Runnable을 구현하는 쪽을 더 많이 쓰는 이유로 "Runnable을 쓰면 여러 스레드의 실행 순서가 보장돼서"를 골랐다.

### 원리
- 실행 순서는 Thread든 Runnable이든 똑같이 운영체제가 정하고, 보장되지 않는다. 순서를 정하려면 `join` 같은 것을 따로 써야 한다 ([11주차 §9](week11.md))
- 진짜 이유는 **상속 자리**다. 자바 클래스는 부모를 하나만 가질 수 있어서 Thread를 상속하면 다른 클래스를 물려받을 수 없다

```java
class RobotCleaner extends Device, Thread { }               // error: '{' expected
class RobotCleaner extends Device implements Runnable { }   // OK
```
- 인터페이스는 몇 개든 구현할 수 있으니, 부모 자리는 Device에게 주고 스레드 일은 Runnable로 받는다

### 깨달음
Runnable은 "다른 종류의 스레드"가 아니라 **상속 자리를 비워 두는 방법**이다. 실행 결과나 순서는 똑같다.

---

## 2. Runnable 객체에 바로 `start()`를 부르면?

### 처음 생각 (오답)
```java
class RobotCleaner extends Device implements Runnable {
    public void run() { System.out.println("청소"); }
}

RobotCleaner robot = new RobotCleaner();
robot.start();
// 내 생각: run()이 실행되어 "청소" 출력 → 실제: 컴파일 에러
```

### 원리
```
error: cannot find symbol
  symbol:   method start()
  location: variable robot of type RobotCleaner
```
- `start()`는 **Thread의 메서드**다. RobotCleaner는 Device와 Runnable에게서만 물려받았고, Runnable에는 `run()` 하나뿐이다
- [7주차](week07-deep-dive.md)에 정리한 규칙 그대로다. 변수 타입(RobotCleaner)이 가진 메서드만 부를 수 있다
- 시작하려면 일꾼(Thread)에게 넘긴다

| 코드 | 결과 |
|---|---|
| `robot.start()` | 컴파일 에러 (start가 없음) |
| `robot.run()` | 실행은 되지만 새 스레드 없이 **main**이 실행 ([11주차 start와 run](week11.md)) |
| `new Thread(robot).start()` | 새 스레드가 `run()` 실행 |

### 깨달음
`start()`를 부르기 전에 "이 변수의 타입에 start가 있나?"를 본다. Runnable을 구현한 클래스는 할 일만 가지고 있고, 스레드를 시작하는 능력은 Thread에게 있다.

---

## 3. 람다로 바꿀 때 무엇을 지울까?

### 처음 생각 (오답)
1. 익명 클래스를 람다로 옳게 바꾼 것을 고르는데 `Runnable r = run() -> System.out.println("실행");`을 골랐다. 메서드 이름 `run`을 남겼다
2. 일반 클래스 → 익명 클래스 → 람다를 손으로 직접 써 볼 때, 익명 클래스 버전은 `new Thread(...)`와 `start()`까지 맞게 썼는데 람다 버전에서는 `Runnable robot = () -> { ... };`까지만 쓰고 그 아래 두 줄을 빠뜨렸다. 반복문·`sleep`·catch 괄호 안의 내용도 비워 뒀다

### 원리
```
Runnable r = run() -> System.out.println("실행");
→ error: ';' expected
```
- 람다에는 메서드 이름을 쓰는 자리가 없다. `( )`는 **매개변수 목록**이지 `run()`을 쓰는 곳이 아니다
- 이름을 안 써도 되는 이유는 Runnable의 빈칸(추상 메서드)이 `run()` 하나뿐이기 때문이다
- 람다로 바뀌는 건 **할 일을 만드는 한 줄**뿐이다. 스레드를 만들고 시작하는 두 줄은 그대로 있어야 한다

```java
Runnable w = () -> {
    System.out.println("1번째 헹굼");
};
System.out.println("main 끝");
// 출력: main 끝   ← 할 일만 만들어 두고 아무도 시작하지 않아서 헹굼은 출력되지 않음
```

| 익명 클래스에서 | 람다에서 |
|---|---|
| `new Runnable() {` | 지움 |
| `public void run` | 지움 |
| `()` | 남김 (매개변수 자리) |
| `->` | 새로 넣음 |
| `{ 몸체 }` | 남김 (반복문, `Thread.sleep(300);`, `catch (InterruptedException e)`까지 전부) |
| 바깥 `}` | 지움 (`;`는 남김) |
| `new Thread(...)`, `start()` | **그대로** |

### 깨달음
람다는 익명 클래스에서 "어느 인터페이스의 어느 메서드인지"를 지운 것이다. 지우는 건 정의 부분뿐이고, 만든 것을 쓰는 코드(Thread에 넣고 시작)는 손대지 않는다.

---

## 4. 기다리는 소켓과 대화하는 소켓

### 처음 생각 (오답)
- `sd`와 `sa`를 반대로 골랐다. "sd는 데이터를 주고받는 소켓, sa는 접속을 기다리는 소켓"
- 서버 소켓에 IP와 포트를 붙이는 메서드로 `connect()`를 골랐다 (정답 `bind()`)

### 원리
```java
ServerSocket sd = new ServerSocket();
sd.bind(new InetSocketAddress("localhost", 9000));   // 서버가 자기 주소·포트를 붙임
Socket sa = sd.accept();                             // 손님이 오면 전용 소켓 sa를 만들어 돌려줌
```

| | `sd` (ServerSocket) | `sa` (Socket) |
|---|---|---|
| 생기는 때 | 서버를 시작할 때 1개 | `accept()`가 손님마다 새로 |
| 하는 일 | 주소에 자리 잡고 **기다리기** | 그 손님과 **주고받기** |
| 비유 | 번호표 뽑는 접수 창구 | 번호가 불린 손님의 상담 창구 |
| 쓰는 메서드 | `bind`, `accept` | `getInputStream`, `getOutputStream`, `getRemoteSocketAddress` |

- `sd.getOutputStream()`은 `cannot find symbol`. ServerSocket에는 보내는 기능이 없다
- `bind`는 **서버가 자기 자리를 잡는** 것이고, `connect`는 **클라이언트가 서버를 찾아가는** 것이다. 짝은 `connect` ↔ `accept`

### 깨달음
이름 그대로 읽는다. ServerSocket(`sd`)은 서버 자리를 지키는 소켓이고, 실제 대화는 accept가 돌려준 Socket(`sa`)으로 한다.

---

## 5. accept 다음에 서버는 무엇을 할까?

### 처음 생각 (오답)
- accept가 끝나고 다음 손님을 기다리기까지 서버가 하는 일을 순서대로 적어 보려 했는데 한 줄도 쓰지 못했다
- 다시 볼 때, `os.write("Hello Client");`처럼 문자열을 바로 넣으면 왜 안 되냐는 물음에 "보조 스트림으로 감싸고, 버퍼에 넣고, 기반 스트림으로 전송해야 한다"고 답했다
- `sa.close();` 다음에 실행되는 줄을 `flush()`라고 했다
- accept에서 서버가 멈춰 기다린다는 것은 맞혔다

### 원리
| 순서 | 코드 | 하는 일 |
|---|---|---|
| 1 | `Socket sa = sd.accept();` | 손님이 오면 깨어나 전용 소켓을 받음 |
| 2 | `sa.getRemoteSocketAddress()` | 누가 왔는지 출력 |
| 3 | `OutputStream os = sa.getOutputStream();` | 보내는 통로 |
| 4 | `"...".getBytes("UTF-8")` | 문자열 → 바이트 |
| 5 | `os.write(data);` | 보내기 |
| 6 | `os.flush();` | 남은 것까지 밀어내기 |
| 7 | `os.close(); sa.close();` | 이 손님과 끝 |
| 8 | `while (true)`의 처음 | 다시 `accept()`에서 다음 손님을 기다림 |

- `write`에 String을 넣으면 안 되는 이유는 감싸기가 아니라 **타입**이다. `OutputStream`은 바이트 스트림이라 `write`가 `int`나 `byte[]`만 받는다

```
os.write("오늘의 메뉴");
→ error: no suitable method found for write(String)
```
- 문자열은 `getBytes("UTF-8")` 한 줄로 바이트 배열이 된다. [11주차](week11.md)에 정리한 "이름 끝이 `Stream`이면 바이트"와 그대로 이어진다
- `flush()`는 `close()`보다 **앞**이다. 닫힌 통로로는 밀어낼 수 없다. `sa.close()` 다음은 반복문의 끝이라 다시 위로 올라가 `accept()`를 만난다
- 그래서 서버 화면에 `[서버] 접속 기다리는 중`이 손님 수보다 한 번 더 찍혔다 (손님 둘 → 세 번)

### 깨달음
서버 코드는 "기다림 → 받은 소켓으로 보내기 → 닫기 → 다시 기다림"이 도는 고리다. `write`에 무엇을 넣을지는 스트림 이름 끝(`Stream` = 바이트)으로 정한다.

---

## 6. URL 읽기는 어디서 시작할까?

### 처음 생각 (오답)
흐름 순서를 `openConnection() → new URL → readLine() → getInputStream()`으로 골랐다 (정답 `new URL → openConnection() → getInputStream() → InputStreamReader → BufferedReader → readLine()`).

### 원리
각 줄이 **앞 줄이 만든 것**을 쓴다.
```java
URL url = new URL("http://localhost:8000/menu.txt");                 // url을 만듦
URLConnection conn = url.openConnection();                           // url이 있어야 부를 수 있음
InputStream is = conn.getInputStream();                              // conn이 있어야
BufferedReader br = new BufferedReader(new InputStreamReader(is));   // is가 있어야
String line = br.readLine();                                         // br이 있어야
```
- `openConnection()`은 URL 객체의 메서드라 `url`이 없으면 부를 대상이 없다 (`url` 없이 쓰면 `cannot find symbol ... variable url`)
- 감싸는 줄은 안쪽부터 읽는다. 바이트(`is`) → 글자(`InputStreamReader`) → 한 줄씩(`BufferedReader`). 감싸는 순서를 묻는 다음 문제는 맞혔다

### 깨달음
순서를 외우지 않고 "이 줄에 필요한 재료를 어느 줄이 만들었나"를 따라간다. 그러면 맨 처음은 재료가 필요 없는 `new URL`일 수밖에 없다.

---

## 7. Runnable을 쓰는 이유는 "다중 상속"일까?
### 처음 생각 (오답)
"Runnable을 쓰면 다중 상속이 되니까"라고 썼다.

### 원리
자바 클래스는 다중 상속이 **안 된다**. Runnable을 써도 마찬가지다.
```java
class Fan extends Machine implements Runnable { ... }
```
- 상속(`extends`)은 Machine 하나뿐이다
- Runnable은 **인터페이스라서 구현**하는 것이다. Thread는 아예 상속하지 않는다
- Thread를 상속하면 상속 자리 하나를 Thread가 써 버려서 Machine을 못 받는다. 이게 Runnable을 쓰는 이유다

### 깨달음
"다중 상속"이 아니라 "**다른 클래스를 상속하면서도** 스레드를 만들 수 있다"로 쓴다. 상속은 하나, 구현은 여러 개.

---

## 8. 서버를 끄지 않고 또 실행하면?
### 처음 생각 (오답)
서버 프로그램을 두 번 실행하면 서버가 두 개 떠서 둘 다 기다린다고 생각했다.

### 원리
두 번째 서버는 `bind`에서 바로 죽는다.
```
java.net.BindException: Address already in use
```
첫 번째 서버가 `while(true)`로 계속 살아 있으면서 포트 11234를 잡고 있다. 같은 포트를 또 잡으려니 실패한다.

### 깨달음
서버는 데몬이라 스스로 안 끝난다. 다시 실행하기 전에 이전 실행을 꼭 끈다.

---

## 정리

| 착각 | 실제 |
|---|---|
| Runnable을 쓰면 순서가 보장됨 | 순서는 똑같이 보장 안 됨. 이유는 **상속 자리** |
| Runnable 객체에 `start()` | `start`는 **Thread의 메서드** → `new Thread(r).start()` |
| 람다에 `run()` 이름을 남김 | `()`는 매개변수 자리. 메서드 이름은 안 씀 |
| 람다로 바꾸면 Thread 줄도 바뀜 | 바뀌는 건 할 일을 만드는 줄뿐. **Thread·start는 그대로** |
| sd = 주고받기, sa = 기다리기 | **sd = 기다리기**, sa = 주고받기 |
| 서버 주소 붙이기 = connect | 서버는 **bind**, connect는 클라이언트 |
| `write`에 String을 넣으려면 감싸야 함 | 바이트 스트림이라 **`getBytes()`로 byte[]** |
| `sa.close()` 다음 = flush | flush는 close 앞. 다음은 **다시 accept** |
| URL 읽기는 openConnection부터 | **new URL**부터. 앞 줄이 만든 걸 다음 줄이 씀 |
| Runnable을 쓰면 다중 상속 | 상속은 하나. **다른 클래스를 상속하면서** 스레드를 만들 수 있을 뿐 |
| 서버를 두 번 실행하면 둘 다 기다림 | 두 번째는 **BindException** (포트 이미 사용 중) |
