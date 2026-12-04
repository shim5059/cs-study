# 6주차 Deep Dive · MySQL 실습

> 개념 요약: [week06.md](week06.md)
>
> **틀렸던 것 → 처음 생각 → 원리 → 깨달음** 순서의 기록

---

6주차 수업 때는 Workbench 설치와 테이블·데이터 입력 실습만 했고, 그때의 **틀린 기록은 남아 있지 않다.**

아래는 복습하면서 Workbench에서 SQL을 직접 실행하다가(2026-12-04) **도구 쪽에서** 헷갈린 것이다.
SQL 문법에서 틀린 것은 7주차에 정리했다 → [week07-deep-dive.md](week07-deep-dive.md)

---

## 1. 새 문장을 실행했는데 앞 문제의 결과가 나왔다

### 처음 생각 (오답)
`SELECT … WHERE 고객아이디 LIKE '_____';`를 실행했는데 결과가 바로 앞 문제(`WHERE 나이 IS NULL`)와 똑같이 나와서, LIKE를 잘못 쓴 줄 알았다.

### 원리
Output 창의 **Action** 열을 보니 실제로 실행된 건 앞 문장이었다. 빈 줄부터 드래그한 상태에서 커서 기준 실행이 눌려 **커서가 걸친 앞 문장**이 잡힌 것이다.

| 버튼 | 단축키 | 실행 범위 |
|---|---|---|
| ⚡ | `Ctrl + Shift + Enter` | **드래그한 부분**, 드래그가 없으면 편집기 전체 |
| ⚡ + 커서 | `Ctrl + Enter` | **커서가 있는 문장 하나** |

```
Output
#   Action                                              Message
69  SELECT 고객이름 FROM 고객 WHERE 나이 IS NULL …         1 row(s) returned   ← 실행하려던 문장이 아님
70  SELECT 고객이름 FROM 고객 WHERE 나이 IS NULL …         1 row(s) returned
71  SELECT 고객아이디, 고객이름, 등급 FROM 고객 WHERE …     3 row(s) returned   ← 문장 안을 클릭하고 Ctrl+Enter
```

### 깨달음
결과가 이상하면 SQL을 고치기 전에 **Output의 Action 열**로 "무엇이 실행됐나"부터 확인한다. 한 문장만 돌릴 때는 그 문장 **안쪽을 클릭**하고 `Ctrl + Enter`.

---

## 2. 세미콜론이 빠진 문장 다음 줄까지 같이 실행돼서 1064

### 처음 생각 (오답)
```sql
SELECT DISTINCT 주문고객
FROM 주문              ← ; 빠짐
SELECT * FROM 제품;
```
이 부분을 함께 실행하자 `Error Code: 1064. You have an error in your SQL syntax`.

### 원리
SQL 문장의 끝은 줄바꿈이 아니라 `;`다. `;`이 없으면 다음 줄까지 **한 문장**으로 이어 읽어서 `… FROM 주문 SELECT * FROM 제품`이라는 문법에 없는 문장이 된다.
그 문장만 혼자 실행할 때는 마지막 문장이라 `;` 없이도 돌아가서, 빠진 걸 몰랐다.

### 깨달음
문장마다 `;`로 끝낸다 (교재: 모든 SQL 문은 세미콜론으로 문장 끝을 표시).

---

## 정리

| 착각 | 바로잡은 규칙 |
|---|---|
| 결과가 이상하면 SQL이 틀린 것 | 먼저 Output **Action** 열로 실제 실행된 문장 확인 |
| ⚡ = 항상 전체 실행 | ⚡ = 드래그한 부분(없으면 전체), `Ctrl + Enter` = 커서가 있는 문장 |
| 마지막 문장은 `;` 없어도 됨 | `;`이 없으면 다음 문장과 붙어 1064. 문장마다 `;` |
