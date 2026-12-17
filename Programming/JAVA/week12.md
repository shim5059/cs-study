# 12주차 · Runnable, 익명 클래스·람다로 줄이기, 네트워크

> 헷갈렸던 부분과 해결 과정: [week12-deep-dive.md](week12-deep-dive.md)

> 교재 10장, 15장 · 모든 코드는 직접 실행해서 결과를 확인했다. 서버와 클라이언트는 내 컴퓨터(localhost)에서 둘 다 띄워 봤고, URL 읽기는 파이썬 내장 웹 서버에 올린 파일로 확인했다

## 1. 스레드를 만드는 두 방법
| | Thread 상속 | Runnable 구현 |
|---|---|---|
| 선언 | `class A extends Thread` | `class A implements Runnable` |
| 시작 | `new A().start()` | `new Thread(new A()).start()` |
| 다른 클래스 상속 | **불가** (상속 자리 1개를 Thread가 차지) | 가능 (`extends 다른클래스 implements Runnable`) |

- 자바 클래스는 `extends`를 하나만 쓸 수 있다. `extends Device, Thread`처럼 쓰면 `'{' expected`
- `Runnable`에는 추상 메서드 `run()` 하나뿐이고 `start()`가 없다. 그래서 `Thread`에 넣어서 시작한다
- 이미 부모가 있는 클래스를 스레드로 돌릴 때 Runnable을 쓴다

```java
class Device {
    void powerOn() { System.out.println("전원 켜짐"); }
}

class RobotCleaner extends Device implements Runnable {   // 상속 자리는 Device, 스레드 일은 Runnable로
    public void run() {
        for (int i = 1; i <= 3; i++) {
            System.out.println(i + "번 방 청소");
            try {
                Thread.sleep(300);
            } catch (InterruptedException e) {
                System.out.println("청소 멈춤");
            }
        }
    }
}

public class CleanTest {
    public static void main(String[] args) {
        RobotCleaner robot = new RobotCleaner();
        robot.powerOn();                 // Device에게 물려받은 기능
        Thread t = new Thread(robot);    // 할 일(robot)을 Thread에 넣고
        t.start();                       // 시작은 Thread가 한다
    }
}
// 전원 켜짐 / 1번 방 청소 / 2번 방 청소 / 3번 방 청소 (0.3초 간격)
```
- Runnable 객체는 "할 일", Thread는 "그 일을 돌리는 일꾼"으로 나눠 생각하면 된다

## 2. 일반 클래스 → 익명 클래스 → 람다
Runnable 구현 클래스는 보통 한 번만 쓰기 때문에 [10주차](week10.md)의 익명 클래스와 람다로 줄여 쓸 수 있다. 같은 일을 세 가지로 써 봤다.

### ① 일반 클래스
```java
class Washer implements Runnable {          // main 위에 이름 있는 클래스
    public void run() {
        for (int i = 1; i <= 3; i++) {
            System.out.println(i + "번째 헹굼");
            try {
                Thread.sleep(300);
            } catch (InterruptedException e) {
                System.out.println("세탁 멈춤");
            }
        }
    }
}

public class WashTest {
    public static void main(String[] args) {
        Washer w = new Washer();
        Thread t = new Thread(w);
        t.start();
    }
}
```

### ② 익명 클래스
```java
public class WashTest {                     // main 위의 클래스가 없어짐
    public static void main(String[] args) {
        Runnable w = new Runnable() {       // new Washer() 자리에 Washer의 몸체를 그대로
            public void run() {
                for (int i = 1; i <= 3; i++) {
                    System.out.println(i + "번째 헹굼");
                    try {
                        Thread.sleep(300);
                    } catch (InterruptedException e) {
                        System.out.println("세탁 멈춤");
                    }
                }
            }
        };                                  // 변수 선언 문장이라 ;
        Thread t = new Thread(w);
        t.start();
    }
}
```

### ③ 람다
```java
public class WashTest {
    public static void main(String[] args) {
        Runnable w = () -> {                // new Runnable() { public void run 을 지우고 () ->
            for (int i = 1; i <= 3; i++) {
                System.out.println(i + "번째 헹굼");
                try {
                    Thread.sleep(300);
                } catch (InterruptedException e) {
                    System.out.println("세탁 멈춤");
                }
            }
        };                                  // run의 } 하나가 줄고 ;는 남음
        Thread t = new Thread(w);
        t.start();
    }
}
```
세 버전 모두 출력은 `1번째 헹굼 / 2번째 헹굼 / 3번째 헹굼`이다.

### 바뀌는 곳과 그대로인 곳
| | ① 일반 | ② 익명 | ③ 람다 |
|---|---|---|---|
| main 위 | `class Washer implements Runnable { ... }` | 없음 | 없음 |
| 할 일을 만드는 줄 | `Washer w = new Washer();` | `Runnable w = new Runnable() { public void run() { ... } };` | `Runnable w = () -> { ... };` |
| 컴파일하면 생기는 클래스 파일 | `Washer.class` | `WashTest$1.class` | 따로 안 생김 |
| `new Thread(w)`, `t.start()` | 있음 | 그대로 | 그대로 |

- 그대로인 것: `run()` 몸체, `Thread t = new Thread(w);`, `t.start();`
- ② → ③에서 지우는 것: `new Runnable() {`, `public void run`, 바깥 `}` 하나. 남는 것은 `()`, `->`, `{ 몸체 }`, 마지막 `;`
- 메서드 이름까지 지워도 되는 이유: Runnable의 추상 메서드가 `run()` 하나뿐이라 무엇을 채우는지 정해져 있다 ([10주차 람다 조건](week10.md))
- 람다 버전은 `$1` 같은 클래스 파일이 따로 생기지 않았다. 익명 클래스와는 만들어지는 방식이 다르다
- 몸체가 한 줄이면 `{ }`도 빼고, 변수 없이 바로 넘길 수도 있다

```java
new Thread(() -> System.out.println("탈수 시작")).start();   // 탈수 시작
```

## 3. 네트워크 기초: IP와 포트
| 이름 | 뜻 | 비유 |
|---|---|---|
| IP 주소 | 네트워크에서 **컴퓨터**를 찾는 주소 | 건물 주소 |
| 포트 번호 | 그 컴퓨터 안에서 **어느 프로그램**인지 | 호수 |
| 소켓 | IP + 포트로 연결된 통신의 끝 | 창구 |

- 포트는 0~65535 (16비트). 0~1023은 웹(80, 443)처럼 잘 알려진 서비스가 쓴다
- `localhost`(127.0.0.1)는 **내 컴퓨터 자신**이다. 서버와 클라이언트를 한 컴퓨터에서 같이 돌려 볼 수 있다

## 4. 서버: ServerSocket
```java
import java.io.IOException;
import java.io.OutputStream;
import java.net.InetSocketAddress;
import java.net.ServerSocket;
import java.net.Socket;

public class MenuServer {
    public static void main(String[] args) {
        try (ServerSocket sd = new ServerSocket()) {                    // ① 접속을 기다리는 소켓
            sd.bind(new InetSocketAddress("localhost", 9000));          // ② IP·포트 붙이기
            while (true) {
                System.out.println("[서버] 접속 기다리는 중");
                Socket sa = sd.accept();                                 // ③ 올 때까지 멈춤 → 오면 통신용 소켓
                System.out.println("[서버] 접속: " + sa.getRemoteSocketAddress());
                OutputStream os = sa.getOutputStream();                  // ④ 보내는 통로 (바이트)
                byte[] data = "오늘의 메뉴: 김치찌개".getBytes("UTF-8");   // ⑤ 문자열 → 바이트
                os.write(data);                                          // ⑥ 보내기
                os.flush();                                              // ⑦ 남은 것까지 밀어내기
                os.close();                                              // ⑧ 이 손님과 끝
                sa.close();
            }                                                            // ⑨ 다시 accept로
        } catch (IOException e) {
            System.out.println("[서버] 오류: " + e.getMessage());
        }
    }
}
```
클라이언트를 두 번 접속시켰을 때 서버 화면:
```
[서버] 접속 기다리는 중
[서버] 접속: /127.0.0.1:60144
[서버] 접속 기다리는 중
[서버] 접속: /127.0.0.1:60156
[서버] 접속 기다리는 중
```
- `sd`는 **접수 창구**(기다리기만), `sa`는 accept가 손님마다 새로 만들어 주는 **전용 창구**(실제로 주고받음). 보내고 받는 건 전부 `sa`로 한다
- `getOutputStream()`은 바이트 스트림(`OutputStream`)이라 문자열은 `getBytes("UTF-8")`로 바꿔서 보낸다
- `while (true)`라 한 손님이 끝나면 다시 `accept()`에서 다음 손님을 기다린다
- 클라이언트 쪽 포트(60144, 60156)는 접속할 때마다 자동으로 정해졌다
- 9000번을 쓰는 서버가 이미 떠 있는데 하나 더 띄우면 `bind`에서 `Address already in use`

## 5. 클라이언트: Socket
```java
import java.io.IOException;
import java.io.InputStream;
import java.net.InetSocketAddress;
import java.net.Socket;

public class MenuClient {
    public static void main(String[] args) {
        try (Socket s = new Socket()) {
            s.connect(new InetSocketAddress("localhost", 9000));   // 서버의 accept와 짝
            InputStream is = s.getInputStream();                   // 받는 통로 (바이트)
            byte[] buf = new byte[100];
            int n = is.read(buf);                                  // buf에 채우고, 받은 바이트 수를 돌려줌
            String msg = new String(buf, 0, n, "UTF-8");           // 받은 만큼만 글자로
            System.out.println(n + "바이트 받음: " + msg);           // 30바이트 받음: 오늘의 메뉴: 김치찌개
        } catch (IOException e) {
            System.out.println("[클라이언트] 오류: " + e.getMessage());
        }
    }
}
```
- `read(buf)`는 배열에 바이트를 채우고 **몇 바이트를 읽었는지** 돌려준다 (끝이면 -1). UTF-8에서 한글은 한 글자에 3바이트라 한글 9글자(27) + 공백·콜론(3) = 30
- `new String(buf, 0, n, "UTF-8")`: 100칸 중 실제로 받은 n칸만 글자로 바꾼다
- 서버를 켜지 않고 실행하면 `Connection refused`
- 보낸 데이터가 크면 여러 번에 나눠 도착할 수 있어서, 보통은 `read`가 -1을 돌려줄 때까지 반복해서 받는다

| 서버 | 클라이언트 |
|---|---|
| `bind` → `accept` (기다림) | `connect` (찾아감) |
| `sa.getOutputStream().write()` | `s.getInputStream().read()` |

## 6. URL로 웹 페이지 읽기
```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStream;
import java.io.InputStreamReader;
import java.net.URL;
import java.net.URLConnection;

public class UrlTest {
    public static void main(String[] args) {
        try {
            URL url = new URL("http://localhost:8000/menu.txt");   // ① 주소를 객체로 (아직 접속 X)
            URLConnection conn = url.openConnection();             // ② 연결 준비
            InputStream is = conn.getInputStream();                // ③ 응답이 바이트로 들어옴
            BufferedReader br = new BufferedReader(new InputStreamReader(is));   // ④ 글자로 ⑤ 한 줄씩
            String line;
            while ((line = br.readLine()) != null) {               // ⑥ 끝이면 null
                System.out.println(line);
            }
            br.close();
        } catch (IOException e) {
            System.out.println("오류: " + e.getMessage());
        }
    }
}
// 월 김치찌개 / 화 된장찌개 / 수 제육볶음
```
`site` 폴더에 `menu.txt`를 넣고 그 폴더에서 `python3 -m http.server 8000`으로 웹 서버를 띄운 뒤 실행했다.

| 단계 | 쓰는 것 | 만드는 것 |
|---|---|---|
| ① `new URL(...)` | 주소 문자열 | `url` |
| ② `openConnection()` | `url` | `conn` |
| ③ `getInputStream()` | `conn` | `is` (바이트) |
| ④ `new InputStreamReader(is)` | `is` | 글자 스트림 |
| ⑤ `new BufferedReader(...)` | ④ | `br` |
| ⑥ `readLine()` | `br` | 한 줄 (끝이면 null) |

- 앞 단계가 만든 것을 다음 단계가 쓰니까 순서가 저절로 정해진다
- ③~⑤는 [11주차 키보드 입력 3겹](week11.md)과 똑같다. 바이트가 키보드 대신 네트워크에서 올 뿐이다
- 웹 서버를 끄고 실행하면 `Connection refused`
- JDK 20부터 `new URL(String)`은 deprecated라 컴파일할 때 경고가 나온다. `URI.create("http://...").toURL()`로 바꾸면 경고 없이 같은 URL 객체를 얻는다

## 7. start()와 run()을 직접 부르는 것
```java
class Fan extends Machine implements Runnable {
    public void run() {
        System.out.println(Thread.currentThread().getName() + " 회전");
    }
}

Fan f = new Fan();
Thread t1 = new Thread(f, "선풍기");   // 이름을 줌
Thread t2 = new Thread(f);             // 이름 없음
t1.start(); t1.join();
t2.start(); t2.join();
f.run();                                // start 없이 직접 호출
// 선풍기 회전
// Thread-0 회전
// main 회전
```
- `start()`는 **새 스레드**를 만들고 그 스레드가 `run()`을 실행한다
- `run()`을 직접 부르면 그냥 메서드 호출이다. 새 스레드 없이 **main이** 실행한다
- 이름을 안 주면 `Thread-0`, `Thread-1` … 순서로 붙는다
- 같은 Runnable 객체 하나(`f`)를 여러 Thread에 넣을 수 있다

## 8. 서버를 두 번 실행하면
```java
ServerSocket s1 = new ServerSocket();
s1.bind(new InetSocketAddress(11234));
ServerSocket s2 = new ServerSocket();
s2.bind(new InetSocketAddress(11234));   // 같은 포트
// java.net.BindException: Address already in use
```
- 포트 하나에는 서버 하나만 자리를 잡을 수 있다. 실패한 곳이 `bind`라서 이름이 BindException
- 이클립스에서 서버를 끄지 않고 또 실행하면 이게 뜬다. 콘솔의 빨간 정지 버튼으로 먼저 끄고 다시 실행한다
