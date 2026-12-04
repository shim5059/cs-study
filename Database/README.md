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
| 7주차 (12/4) | MySQL 실습: DISTINCT 여러 열, `COUNT(DISTINCT)` 자리, 조건 없는 WHERE가 에러 없이 통과·0행이 되는 이유, MySQL Error 1055 (deep-dive 17~24번) |
| 8주차 | COMMIT·ROLLBACK을 SQL만으로 추적하기, 데이터 이동 연산(input·output·read·write), 로킹 단위, 2PL vs 2PC, 회복 기법·스케줄 연습 문제 |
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
| [6주차](week06.md) | MySQL Workbench 실습: DB·테이블 만들고 데이터 넣기 | 7장 실습 | [deep-dive](week06-deep-dive.md) (Workbench 실행 실수, 12/4) |
| [7주차](week07.md) | SQL: CREATE·ALTER·DROP, SELECT·WHERE·GROUP BY·HAVING, 조인, 부속 질의문, INSERT·UPDATE·DELETE, 뷰 | 7장 | [deep-dive](week07-deep-dive.md) |
| [8주차](week08.md) | 트랜잭션(ACID), 장애와 회복(redo·undo), 병행 제어·로킹·교착 상태, 파이썬 연동 | 10장 | [deep-dive](week08-deep-dive.md) |
| [9주차](week09.md) | 보안 3가지, 사용자·GRANT·REVOKE·역할, Streamlit·Flask로 DB 화면 만들기, 프로젝트 과제 | 11장 | [deep-dive](week09-deep-dive.md) |
| [10주차](week10.md) | 객체지향·객체관계 DB, ORM, NoSQL, 분산 DB(투명성·단편화·2PC), 멀티미디어 DB, 데이터 웨어하우스 (개념 소개), 프로젝트 주제 선정 | 12장 | [deep-dive](week10-deep-dive.md) (기록 없음) |
| — | 11~12주차: 프로젝트 진행·발표 (교재 진도 없음) | | |

