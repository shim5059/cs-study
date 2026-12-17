# 11주차 · 입출력 스트림, 스레드 기초

> 헷갈렸던 부분과 해결 과정: [week11-deep-dive.md](week11-deep-dive.md)

> 교재 9~10장 · 모든 코드는 직접 실행해서 결과를 확인했다

## 1. 스트림
- **스트림**: 데이터가 한 방향으로 흐르는 통로. 읽는 통로(입력)와 쓰는 통로(출력)가 따로 있다
- 방향은 **프로그램 기준**이다. 파일·키보드 → 프로그램이면 입력, 프로그램 → 파일·화면이면 출력
- `java.io` 패키지에 있다

### 4분류
| | 입력 | 출력 |
|---|---|---|
| **바이트** (1바이트씩, 어떤 파일이든) | `InputStream` → `FileInputStream` | `OutputStream` → `FileOutputStream` |
| **문자** (글자 단위, 텍스트 파일) | `Reader` → `FileReader` | `Writer` → `FileWriter` |

- 이름 **끝**으로 구분한다. `Stream`으로 끝나면 바이트, `Reader`·`Writer`로 끝나면 문자
- 파일용은 최상위 이름 앞에 `File`만 붙인다 (`File` + `Reader`)
- 최상위 4개는 추상 클래스라 직접 `new` 하지 않고, 파일용 같은 자식 클래스를 쓴다
- 고르는 법: 글자로 된 파일(.txt, .java)은 문자, 이미지·음악·영상처럼 나머지는 바이트

## 2. 파일 읽기: `read()`는 글자 번호를 돌려준다
```java
import java.io.FileReader;
import java.io.IOException;

public class ReadTest {
    public static void main(String[] args) {
        // memo.txt 내용: Hi
        try (FileReader in = new FileReader("memo.txt")) {
            int ch;
            while ((ch = in.read()) != -1) {     // 한 글자씩 읽고, 끝이면 -1
                System.out.print(ch + " ");       // 72 105
            }
        } catch (IOException e) {                 // 파일이 없을 때 등
            System.out.println("파일 오류");
        }
    }
}
```
- `read()`는 글자 자체가 아니라 그 글자의 **번호(int)**를 돌려준다. 글자로 보려면 `(char) ch` → `Hi`
- 한글도 똑같다. `가` 한 글자를 읽으면 `44032`
- 더 읽을 게 없으면 `-1`. 글자 번호는 0 이상이라 -1과 겹치지 않는다
- `try ( ... )` 괄호 안에서 연 스트림은 블록이 끝나면 **자동으로 닫힌다** (try-with-resources)

한 줄씩 읽을 때는 `BufferedReader`로 감싼다.
```java
// lines.txt 내용: 첫 줄 / 둘째 줄
try (BufferedReader br = new BufferedReader(new FileReader("lines.txt"))) {
    String line;
    while ((line = br.readLine()) != null) {   // 한 줄씩, 끝이면 null
        System.out.println("[" + line + "]");   // [첫 줄] [둘째 줄]
    }
}
```

| 메서드 | 돌려주는 것 | 끝이면 |
|---|---|---|
| `read()` | `int` (글자 번호, 바이트 스트림이면 0~255) | `-1` |
| `readLine()` | `String` (한 줄, 줄바꿈 문자는 빠짐) | `null` |

- `int`에는 null을 담을 수 없어서 -1로 끝을 알리고, String은 객체라 null로 알린다

## 3. 파일 쓰기: 덮어쓰기와 이어쓰기
```java
// 처음 diary.txt 내용: 일
try (FileWriter out = new FileWriter("diary.txt")) {          // 비우고 새로 씀
    out.write("월");
}                                                              // diary.txt: 월
try (FileWriter out = new FileWriter("diary.txt", true)) {    // 끝에 이어 씀
    out.write("화");
}                                                              // diary.txt: 월화
try (FileWriter out = new FileWriter("diary.txt", false)) {   // 덮어쓰기
    out.write("수");
}                                                              // diary.txt: 수
```

| 생성자 | 기존 내용 |
|---|---|
| `new FileWriter("파일")` | 지우고 새로 씀 (덮어쓰기) |
| `new FileWriter("파일", true)` | 남기고 뒤에 붙임 (이어쓰기) |
| `new FileWriter("파일", false)` | 덮어쓰기 (첫 줄과 같음) |

- 내용이 지워지는 건 `write` 때가 아니라 **`new` 하는 순간**이다. `new FileWriter("파일")`만 하고 아무것도 안 써도 파일 크기가 0이 됐다
- 파일이 없으면 새로 만든다

## 4. 이미지 복사는 바이트 스트림
```java
try (FileInputStream in = new FileInputStream("sky.png");
     FileOutputStream out = new FileOutputStream("sky_copy.png")) {
    int b;
    while ((b = in.read()) != -1) {   // 1바이트씩 (0~255), 끝이면 -1
        out.write(b);
    }
}
```
- try 괄호 안에 `;`로 구분해서 여러 개를 열 수 있다
- 같은 반복을 `FileReader`/`FileWriter`로 바꾸니 115바이트 원본이 166바이트가 되고 이미지가 열리지 않았다 (이유는 [deep-dive §4](week11-deep-dive.md))

## 5. 기반 스트림과 보조 스트림
| 종류 | 하는 일 | 예 |
|---|---|---|
| 기반 스트림 | 실제 대상(파일, 키보드, 네트워크)에 **직접** 연결 | `FileInputStream`, `FileReader`, `System.in` |
| 보조 스트림 | 혼자서는 못 쓰고 다른 스트림을 **감싸서** 기능을 더함 | `InputStreamReader`(바이트 → 문자), `BufferedReader`(모아 읽기, 한 줄씩) |

### 키보드 입력 3겹
```java
BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
System.out.print("이름: ");
String name = br.readLine();                 // 입력: 하늘
System.out.println(name + "님 안녕하세요");   // 하늘님 안녕하세요
```
감싼 코드는 **안쪽 괄호부터** 읽는다.

| 순서 | 겹 | 하는 일 |
|---|---|---|
| 1 | `System.in` | 키보드에서 바이트가 들어옴 (기반) |
| 2 | `InputStreamReader` | 바이트를 글자로 바꿈 (보조) |
| 3 | `BufferedReader` | 모아 두었다가 한 줄씩 꺼내 줌 (보조) |

- `BufferedReader`는 `Reader`(문자)만 받는다. `new BufferedReader(System.in)`처럼 바이트를 바로 넣으면 `incompatible types: InputStream cannot be converted to Reader`
- `InputStreamReader`는 이름이 `Reader`로 끝나니 문자 스트림이다. 바이트를 받아 글자로 내보내는 **다리**
- `readLine()`이 예외를 던질 수 있어서 main에 `throws IOException`을 붙였다
- [1주차](week01.md)에 쓴 `Scanner`도 `System.in`을 감싸서 쓰는 것이다
- 같은 3겹이 [12주차](week12.md) URL 읽기에도 나온다

## 6. 직렬화
- 메모리 안의 객체는 필드 값과 다른 객체를 가리키는 **주소**가 얽힌 모양이다. 주소는 그 프로그램 메모리 안에서만 뜻이 있어서, 파일에 적거나 다른 컴퓨터로 보내려면 값을 **바이트 한 줄로 펼쳐야** 한다
- **직렬화**: 객체 → 바이트 / **역직렬화**: 바이트 → 객체로 다시 조립

```java
class Point implements Serializable {        // 직렬화해도 된다는 표시
    int x, y;
    Point(int x, int y) { this.x = x; this.y = y; }
}

// main (throws IOException, ClassNotFoundException)
Point p = new Point(3, 7);
try (ObjectOutputStream out = new ObjectOutputStream(new FileOutputStream("point.dat"))) {
    out.writeObject(p);                      // 직렬화 → point.dat (42바이트)
}
try (ObjectInputStream in = new ObjectInputStream(new FileInputStream("point.dat"))) {
    Point q = (Point) in.readObject();       // 역직렬화. Object로 나와서 다운캐스팅
    System.out.println(q.x + ", " + q.y);    // 3, 7
    System.out.println(p == q);              // false
}
```
- 값은 같지만 `p == q`는 false. 바이트로 새로 조립한 **다른 객체**다
- `implements Serializable`을 빼면 컴파일은 되고, 실행 중에 `NotSerializableException: Point`
- `ObjectOutputStream`도 `FileOutputStream`을 감싸는 보조 스트림이다

## 7. 프로세스와 스레드
| | 프로세스 | 스레드 |
|---|---|---|
| 뜻 | 실행 중인 프로그램 | 프로세스 안에서 일을 하는 실행 흐름 |
| 자원 | 운영체제에게서 메모리·자원을 **따로** 받음 → 프로세스끼리 **독립** | 같은 프로세스의 메모리·자원을 **함께** 씀 → 스레드끼리 **공유** (자기 호출 스택만 따로) |
| 예 | 메모장 프로그램을 하나 실행한 것 | 그 안에서 글자 입력, 맞춤법 검사, 자동 저장이 동시에 돌아감 |

- **멀티스레드**: 한 프로세스 안에서 여러 실행 흐름이 동시에 돌아가는 것
- `main` 메서드도 `main`이라는 스레드 하나가 실행한다

## 8. 스레드 만들기: Thread 상속
```java
class Runner extends Thread {
    String name;
    Runner(String name) { this.name = name; }
    public void run() {                      // 새 스레드가 할 일
        for (int i = 1; i <= 3; i++) {
            System.out.println(name + " " + i);
        }
    }
}

public class RaceTest {
    public static void main(String[] args) {
        Runner a = new Runner("A");
        Runner b = new Runner("B");
        a.start();                           // 새 스레드 시작 → 그 스레드가 run() 실행
        b.start();
        System.out.println("main 끝");
    }
}
```
- 60번 실행했더니 출력 순서가 **7가지** 나왔다. `A 1 A 2 A 3 B 1 B 2 B 3`이 29번, B가 통째로 먼저인 경우가 26번, 나머지 5번은 A와 B가 섞였다
- 동시에 살아 있는 스레드들은 **누가 먼저 할지 정해져 있지 않다**. 운영체제가 그때그때 정한다
- 이번에는 `main 끝`이 늘 맨 앞이었지만 이것도 보장된 순서는 아니다

### `start()`와 `run()`
```java
class Who extends Thread {
    public void run() {
        System.out.println("run을 실행한 스레드: " + Thread.currentThread().getName());
    }
}

Who w = new Who();
w.run();     // run을 실행한 스레드: main
w.start();   // run을 실행한 스레드: Thread-0
```

| 호출 | 새 스레드 | run()을 실행하는 쪽 |
|---|---|---|
| `start()` | 만들어짐 | 새 스레드 |
| `run()` | 안 만들어짐 | 부른 스레드 (그냥 메서드 호출) |

- `run()`은 할 일을 적어 두는 곳이고, 스레드를 시작하는 건 `start()`다
- `Thread.currentThread()`: 지금 이 줄을 실행 중인 스레드

### 스레드 상태
```java
Nap n = new Nap();                    // run(): Thread.sleep(500)
System.out.println(n.getState());     // NEW
n.start();
Thread.sleep(100);
System.out.println(n.getState());     // TIMED_WAITING (자는 중)
n.join();
System.out.println(n.getState());     // TERMINATED
```

| 상태 | 뜻 |
|---|---|
| `NEW` | 객체만 만들고 아직 `start()` 전 |
| `RUNNABLE` | 실행 중이거나 실행할 차례를 기다리는 중 |
| `BLOCKED` | 다른 스레드가 잠가 둔 자원을 기다리는 중 |
| `WAITING` | 시간 제한 없이 기다리는 중 (`join()` 등) |
| `TIMED_WAITING` | 정해진 시간만큼 기다리는 중 (`sleep(ms)` 등) |
| `TERMINATED` | `run()`이 끝남. 다시 `start()` 하면 `IllegalThreadStateException` |

## 9. sleep, join, interrupt
| 메서드 | 하는 일 |
|---|---|
| `Thread.sleep(ms)` | **지금 이 줄을 실행 중인** 스레드를 ms만큼 멈춤 |
| `t.join()` | `join()`을 **부른** 스레드(보통 main)가 t가 끝날 때까지 기다림 |
| `t.interrupt()` | t가 자고 있으면 깨움 → t 안에서 `InterruptedException` 발생 |

- `sleep`은 자는 도중 깨워질 수 있어서 `InterruptedException`(체크 예외)을 반드시 처리해야 한다 ([5주차 예외 처리](week05.md))

### join으로 순서 정하기
```java
a.start();
a.join();     // A가 끝나야 다음 줄로
b.start();
b.join();
System.out.println("main 끝");
```
- 60번 실행해서 60번 모두 `A 1 A 2 A 3 B 1 B 2 B 3 main 끝`
- `a.start(); b.start(); a.join(); b.join();`으로 바꾸면 A와 B가 6가지 순서로 섞였다. `main 끝`만 60번 모두 맨 뒤

### interrupt
```java
class Napper extends Thread {
    public void run() {
        try {
            System.out.println("눕기");
            Thread.sleep(3000);
            System.out.println("푹 잤다");
        } catch (InterruptedException e) {
            System.out.println("깼다");
        }
        System.out.println("일어남");
    }
}

Napper n = new Napper();
n.start();
Thread.sleep(500);   // main이 0.5초 기다렸다가
n.interrupt();       // 3초 자는 중인 n을 깨움
// 눕기 / 깼다 / 일어남
```
- 깨우면 `sleep` 줄에서 예외가 나서 try의 나머지("푹 잤다")를 건너뛰고 catch로 간다. catch 아래 줄은 평소처럼 실행된다
- 이미 끝난 스레드를 깨우면 아무 일도 일어나지 않는다 ([deep-dive §8](week11-deep-dive.md))

## 10. 파일이 없을 때와 자동 close
```java
try (FileReader fr = new FileReader("nofile.txt")) {
    System.out.println("열림");
} catch (IOException e) {
    System.err.println("오류: " + e.getMessage());
}
System.out.println("다음 줄");
// 오류: nofile.txt (No such file or directory)
// 다음 줄
```
- 없는 파일을 열면 `FileNotFoundException`(IOException의 자식)이 나고 바로 catch로 간다. "열림"은 안 나온다
- 잡았으니까 프로그램은 안 죽고 "다음 줄"까지 간다
- `System.err`는 에러 전용 출력이라 이클립스 콘솔에서 빨간 글씨로 보인다
- `try ( )` 괄호 안에서 연 것은 블록이 끝나면 **자동으로 close** 된다. 그래서 finally에 close를 안 써도 된다

### read()의 숫자를 그대로 찍으면
```java
// t.txt 안에는 A 한 글자
int ch = fr.read();
System.out.println(ch);          // 65
System.out.println((char) ch);   // A
System.out.println(fr.read());   // -1 (더 없음)
```
