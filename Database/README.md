# 데이터베이스 (SQL)

데이터베이스 설계 수업(2026-2학기)에서 배운 내용을 주차별로 정리한 복습 기록

- 교재: 『데이터베이스 개론』
- 실습 환경: MySQL Workbench, Python(pymysql, pandas, Streamlit)
- 예제 데이터는 모두 직접 만든 것이고, SQL 결과는 sqlite로 실행해 확인했다 (MySQL 전용 문장은 파일 안에 따로 표시)

수업 뒤에 SQL을 다시 복습하면서 수업에서 짧게 지나간 내용(집합연산자, 인덱스, 데이터 사전 조회, 조인 조건 등)을 해당 주차에 덧붙였다.

| 주차 | 덧붙인 내용 |
|---|---|
| 6주차 | Workbench 실행 범위(⚡ = 드래그한 부분, `Ctrl + Enter` = 커서 문장), Output Action 열 확인 (+ deep-dive, 12/4) |
| 7주차 | SQL 분류(TCL, SELECT=DML), CHECK + IN, TRUNCATE·DROP CASCADE/RESTRICT, BETWEEN·IN·NULL 비교·AND/OR 우선순위, HAVING에서 별칭 금지, GROUP BY 4단계, 조인 조건(ON·USING·NATURAL), UPDATE+JOIN, 집합연산자, NOT IN 예제, 인덱스 만들기·재구성(REBUILD)·데이터 사전 조회 (+ deep-dive) |
| 7주차 (12/4) | 기말 대비 MySQL 실습: DISTINCT 여러 열, `COUNT(DISTINCT)` 자리, 조건 없는 WHERE가 에러 없이 통과·0행이 되는 이유, MySQL Error 1055 (deep-dive 17~24번) |
| 8주차 | COMMIT·ROLLBACK을 SQL만으로 추적하기, 데이터 이동 연산(input·output·read·write), 로킹 단위, 2PL vs 2PC, 교수 지정 연습문제 |
| 9주차 | REVOKE 순서 (deep-dive) |

각 주차는 두 파일로 나뉜다.
- `weekNN.md`: 개념 요약
- `weekNN-deep-dive.md`: 실제로 틀렸던 것 → 처음 생각 → 원리 → 깨달음

## 주차별 목차

| 주차 | 주제 | 교재 범위 | 헷갈린 것 & 해결 |
|---|---|---|---|
| [1주차](week01.md) | 데이터·정보, DB 특징, DBMS 기능, 스키마, 3단계 구조와 데이터 독립성, 데이터 사전 | 1~3장 | [deep-dive](week01-deep-dive.md) |
| [2주차](week02.md) | 데이터 모델링, 데이터 모델 3요소, E-R 모델과 ERD 기호 | 4장 | [deep-dive](week02-deep-dive.md) |
| [3주차](week03.md) | 릴레이션 용어, 릴레이션 특성, 키의 종류, 개체·참조 무결성 | 5장 | [deep-dive](week03-deep-dive.md) |
| [4주차](week04.md) | 관계 대수 연산자·조인, 설계 5단계, ERD → 릴레이션 변환 규칙 | 6장, 8장 | [deep-dive](week04-deep-dive.md) |
| [5주차](week05.md) | 요구사항 분석 실습, 이상 현상, 함수 종속, 정규화(1NF~BCNF) | 8~9장 | [deep-dive](week05-deep-dive.md) |
| [6주차](week06.md) | MySQL Workbench 실습: DB·테이블 만들고 데이터 넣기 (시험 제외) | 7장 실습 | [deep-dive](week06-deep-dive.md) (Workbench 실행 실수, 12/4) |
| — | 중간고사 (1~6장, 8장 + 9장 정규화 BCNF까지 / 7장 제외) · 서술형 10문제: 개념 5 + 관계 대수식 5 | | |
| [7주차](week07.md) | SQL: CREATE·ALTER·DROP, SELECT·WHERE·GROUP BY·HAVING, 조인, 부속 질의문, INSERT·UPDATE·DELETE, 뷰 | 7장 | [deep-dive](week07-deep-dive.md) |
| [8주차](week08.md) | 트랜잭션(ACID), 장애와 회복(redo·undo), 병행 제어·로킹·교착 상태, 파이썬 연동 | 10장 | [deep-dive](week08-deep-dive.md) |
| [9주차](week09.md) | 보안 3가지, 사용자·GRANT·REVOKE·역할, Streamlit·Flask로 DB 화면 만들기, 프로젝트 과제 | 11장 | [deep-dive](week09-deep-dive.md) |
| [10주차](week10.md) | 객체지향·객체관계 DB, ORM, NoSQL, 분산 DB(투명성·단편화·2PC), 멀티미디어 DB, 데이터 웨어하우스 (개념만, 기말 제외), 프로젝트 주제 선정, 기말 공지 | 12장 | [deep-dive](week10-deep-dive.md) (기록 없음) |
| — | 11~12주차: 프로젝트 진행·발표 (교재 진도 없음) | | |
| — | [기말고사](#기말고사): 7장 + 10장 · 30분 · 주관식(SQL 작성 약 3문제 + 서술) · 프로젝트 제출·발표 반영 | | |

## 기말고사

10·12주차 녹음에서 나온 내용

| 항목 | 내용 |
|---|---|
| 범위 | **7장 SQL + 10장 트랜잭션·회복·병행 제어** (10주차 "기말은 7장하고 10장", 12주차 "정규화 말고 뒤에 있는 것") |
| 형식 | 전부 주관식. **SQL 명령어를 직접 쓰는 문제 약 3개** + 나머지 주관식(트랜잭션 쪽). 정확한 문항 수는 녹음이 불분명 |
| 방식 | **30분**, 핸드폰·컴퓨터 사용 금지, 상대평가 |
| 반영 | 프로젝트 제출물과 발표 자료가 기말 점수에 반영 |
| 범위 밖으로 보이는 것 | 11장(보안·권한): 기말 범위 공지에 없음 / 12장(응용 기술): "개념만" 소개 |
| 교수 강조 | 7장은 **조인**, 10장은 지정 연습문제 **31·33·36·37·40번** → [8주차 7절](week08.md#7-교수-지정-연습문제-교재-416423쪽) |

- SQL 문제 형태: 중간고사의 관계 대수식 문제처럼 **문장 한 줄을 주고 SQL 작성** (7주차 수업 "시험에는 이런 게 문장 한 줄만 주어지겠죠", [7주차](week07.md) 머리말)
- 10주차 초반에 "프로그램에서 코딩하는 것(파이썬 연동)"도 같이 언급했는데, 시험 범위 얘기인지 과제 얘기인지는 녹음상 분명하지 않다
