# SQLD 모의고사 2회 (실제 복원 문제 스타일)

- 50문항 (1과목 10 · 2과목 40), 4지선다
- **시험 시간: 90분**
- 합격: 60점 이상 (문항당 2점), 과목별 40% 미만 과락 (1과목 4문항, 2과목 16문항 미만)
- 실제 시험처럼 **문제마다 표가 따로** 나옴. 별도 언급이 없으면 DBMS는 Oracle 기준

시작 시각: ______  종료 시각: ______

---

# 1과목 데이터 모델링의 이해

**1.** 데이터 모델링의 세 가지 관점 중 '업무가 처리하는 일의 방법에 따라 데이터가 어떻게 영향을 받는지'를 보는 관점은?

① 상관 관점 ② 데이터 관점 ③ 프로세스 관점 ④ 사용자 관점

**2.** 다음 설명에 해당하는 데이터 독립성은?

> 조직 전체의 데이터 구조(개념 스키마)가 바뀌어도 사용자가 보는 데이터 구조(외부 스키마)는 영향을 받지 않는다.

① 물리적 독립성 ② 논리적 독립성 ③ 개념적 독립성 ④ 외부적 독립성

**3.** 쇼핑몰 업무에서 발생 시점에 따라 엔터티를 분류할 때 **중심 엔터티**에 해당하는 것은?

① 고객 ② 상품 ③ 주문 ④ 주문변경이력

**4.** 다음 중 **파생 속성**에 해당하는 것은?

① 고객 주소 ② 주문번호(일련번호) ③ 주문총금액 ④ 고객명

**5.** 다음 ERD(IE 표기법)에 대한 설명으로 가장 적절한 것은?

```
  [학생] >o————————o< [강좌]
```

① 학생과 강좌는 M:N 관계이며, 물리 모델로 옮길 때 '수강' 같은 관계 엔터티로 풀어낸다.
② 한 학생은 반드시 하나 이상의 강좌를 수강해야 한다.
③ 한 강좌는 반드시 한 명의 학생만 수강할 수 있다.
④ 학생과 강좌는 1:1 관계이므로 하나의 엔터티로 합칠 수 있다.

**6.** 인조 식별자(대리 식별자)에 대한 설명으로 적절하지 **않은** 것은?

① 업무에 원래 있던 값이 아니라 일련번호처럼 시스템이 만든 식별자이다.
② 본질 식별자로 중복을 막지 않으면 같은 데이터가 여러 번 들어가는 품질 문제가 생길 수 있다.
③ 중복을 막기 위해 본질 식별자 칼럼에 별도 인덱스가 추가로 필요할 수 있다.
④ 본질 식별자보다 항상 업무적 의미가 더 명확하다.

**7.** 다음 테이블은 최고 몇 정규형까지 만족하는가?

> 주문(**주문번호**, 고객번호, 고객등급, 주문일자)
> PK: 주문번호 / 고객번호가 정해지면 고객등급이 정해진다

① 1정규형 ② 2정규형 ③ 3정규형 ④ BCNF

**8.** 다음 테이블에 대한 설명으로 가장 적절한 것은?

> 수강(**학번**, **과목코드**, 담당교수, 성적)
> PK: 학번 + 과목코드 / 각 교수는 한 과목만 가르친다 (담당교수 → 과목코드)

① 반복 그룹이 있어 1정규형을 만족하지 않는다.
② 부분 함수 종속이 있어 2정규형을 만족하지 않는다.
③ 이행 함수 종속이 있어 3정규형을 만족하지 않는다.
④ 3정규형은 만족하지만, 후보키가 아닌 결정자가 있어 BCNF는 만족하지 않는다.

**9.** NULL에 대한 설명으로 적절하지 **않은** 것은?

① NULL이 포함된 산술 연산의 결과는 NULL이다.
② SUM, AVG 같은 집계 함수는 NULL을 제외하고 계산한다.
③ COUNT(*)는 NULL 값을 가진 행을 제외하고 센다.
④ `NULL = NULL`의 결과는 TRUE가 아니다.

**10.** '주문을 입력할 때 주문상세도 반드시 함께 입력되어야 하는' 업무 규칙을 ERD에서 표현하는 방법으로 가장 적절한 것은?

① 주문 쪽만 선택(Optional) 관계로 표시한다.
② 주문과 주문상세의 관계를 양쪽 모두 필수(Mandatory) 관계로 표시한다.
③ 주문과 주문상세의 관계를 양쪽 모두 선택 관계로 표시한다.
④ 관계를 지우고 두 엔터티를 반정규화로 합친다.

---

# 2과목 SQL 기본 및 활용

**11.** 다음 SQL의 결과로 옳은 것은?

```sql
SELECT SUBSTR('SQL_EXPERT_2027', INSTR('SQL_EXPERT_2027', '_', 1, 2) + 1)
       || '-' ||
       SUBSTR('SQL_EXPERT_2027',
              INSTR('SQL_EXPERT_2027', '_') + 1,
              INSTR('SQL_EXPERT_2027', '_', 1, 2) - INSTR('SQL_EXPERT_2027', '_') - 1)
FROM DUAL;
```

① 2027-EXPERT ② _2027-EXPERT ③ 2027-EXPERT_ ④ 2027-XPERT

**12.** 다음 SQL의 결과로 옳은 것은?

```sql
SELECT ROUND(-15.55, 1), TRUNC(15.55, -1), CEIL(-2.3), MOD(-7, 3) FROM DUAL;
```

① -15.5, 10, -3, 2
② -15.6, 20, -2, -1
③ -15.6, 10, -2, -1
④ -15.6, 10, -3, -1

**13.** 다음 SQL의 결과로 옳은 것은?

```sql
SELECT TO_CHAR(ADD_MONTHS(TO_DATE('2027-01-31', 'YYYY-MM-DD'), 1), 'MM-DD'),
       TO_CHAR(TO_DATE('2027-03-14 23:50', 'YYYY-MM-DD HH24:MI') + 1/24/6, 'DD HH24:MI')
FROM DUAL;
```

① 03-03, 15 00:00
② 02-28, 14 23:56
③ 03-01, 15 03:50
④ 02-28, 15 00:00

**14.** [T14] 테이블에 대해 다음 SQL을 실행한 결과로 옳은 것은?

| ID | A | B |
| --- | --- | --- |
| 1 | 10 | NULL |
| 2 | NULL | 20 |
| 3 | 30 | 30 |

```sql
SELECT SUM(NVL2(A, B, 100)), SUM(NULLIF(A, B)), SUM(COALESCE(B, A, 0))
FROM T14;
```

① 220, 10, 60
② 130, 10, 60
③ 130, NULL, 60
④ 130, 40, 60

**15.** DEPT 칼럼 값이 NULL인 행에서 결과가 `'N'`이 되는 것은?

① `CASE DEPT WHEN NULL THEN 'N' ELSE 'Y' END`
② `CASE WHEN DEPT = NULL THEN 'N' ELSE 'Y' END`
③ `DECODE(DEPT, NULL, 'N', 'Y')`
④ `NVL2(DEPT, 'N', 'Y')`

**16.** [T16] 테이블에 대해 다음 SQL을 실행한 결과로 옳은 것은?

| ID | DEPT | SAL | BONUS |
| --- | --- | --- | --- |
| 1 | 10 | 500 | NULL |
| 2 | 10 | 200 | 50 |
| 3 | 20 | 300 | NULL |
| 4 | 20 | 100 | NULL |
| 5 | 30 | 400 | 100 |
| 6 | NULL | 350 | NULL |

```sql
SELECT COUNT(*) FROM T16
WHERE NOT DEPT = 10 OR SAL >= 300 AND BONUS IS NULL;
```

① 2 ② 3 ③ 4 ④ 5

**17.** [T17] 테이블에 대해 다음 SQL을 실행했을 때 **첫 번째 행과 마지막 행**의 NAME은?

| NAME | COMM |
| --- | --- |
| A | 300 |
| B | NULL |
| C | 0 |
| D | 1400 |

```sql
SELECT NAME FROM T17 ORDER BY COMM DESC;
```

① B, C ② D, B ③ D, C ④ C, B

**18.** [T18] 테이블에 대해 다음 SQL을 실행한 결과로 옳은 것은?

| NAME |
| --- |
| `A_1` |
| `AB1` |
| `A%_` |
| `A\_B` |
| `_A` |

(네 번째 값은 `A`, `\`, `_`, `B` 네 글자)

```sql
SELECT COUNT(*) FROM T18
WHERE NAME LIKE 'A\_%' ESCAPE '\'
   OR NAME LIKE '%\%%' ESCAPE '\';
```

① 1 ② 2 ③ 4 ④ 5

**19.** [SALES] 테이블에 대해 다음 SQL을 실행한 결과 행 수는?

| REGION | AMT |
| --- | --- |
| 서울 | 100 |
| 서울 | 200 |
| 부산 | 150 |
| 부산 | NULL |
| NULL | 300 |
| NULL | 50 |
| 대구 | 400 |

```sql
SELECT REGION, COUNT(AMT)
FROM SALES
GROUP BY REGION
HAVING COUNT(AMT) >= 2;
```

① 1 ② 2 ③ 3 ④ 4

**20.** 19번의 [SALES] 테이블에 대해 두 SQL을 실행한 결과로 옳은 것은?

```sql
(가) SELECT COUNT(*), SUM(AMT) FROM SALES WHERE AMT > 1000;
(나) SELECT REGION, COUNT(*) FROM SALES WHERE AMT > 1000 GROUP BY REGION;
```

① (가) 0, 0 / (나) 결과 행 없음
② (가) 0, NULL / (나) 결과 행 없음
③ (가) 0, NULL / (나) NULL, 0 한 행
④ (가) 결과 행 없음 / (나) 결과 행 없음

**21.** 두 테이블에 대해 다음 SQL을 실행한 결과로 옳은 것은?

[EMP_S]

| NAME | SAL |
| --- | --- |
| A | 800 |
| B | 1500 |
| C | 3000 |
| D | 5200 |

[SAL_GRADE]

| GRADE | LOSAL | HISAL |
| --- | --- | --- |
| 1 | 0 | 1000 |
| 2 | 1001 | 2000 |
| 3 | 2001 | 3000 |
| 4 | 3001 | 5000 |

```sql
SELECT COUNT(*), COUNT(G.GRADE)
FROM EMP_S E LEFT OUTER JOIN SAL_GRADE G
  ON E.SAL BETWEEN G.LOSAL AND G.HISAL;
```

① 3, 3 ② 3, 4 ③ 4, 3 ④ 4, 4

**22.** 두 테이블에 대해 (가), (나)를 실행한 결과로 옳은 것은?

[CUST]

| ID |
| --- |
| 1 |
| 2 |
| 3 |
| 4 |

[ORD]

| OID | ID | STATUS |
| --- | --- | --- |
| 10 | 1 | Y |
| 11 | 1 | N |
| 12 | 2 | N |
| 13 | 3 | Y |

```sql
(가) SELECT COUNT(*) FROM CUST C LEFT OUTER JOIN ORD O
       ON C.ID = O.ID AND O.STATUS = 'Y';
(나) SELECT COUNT(*) FROM CUST C LEFT OUTER JOIN ORD O
       ON C.ID = O.ID
     WHERE O.STATUS = 'Y';
```

① 4, 2 ② 5, 2 ③ 2, 2 ④ 4, 4

**23.** 두 테이블에 대해 다음 SQL을 실행한 결과로 옳은 것은?

[A23]

| K |
| --- |
| 1 |
| 2 |
| 2 |
| 3 |

[B23]

| K |
| --- |
| 2 |
| 3 |
| 3 |
| 4 |
| NULL |

```sql
SELECT COUNT(*) FROM A23 FULL OUTER JOIN B23 ON A23.K = B23.K;
```

① 5 ② 6 ③ 7 ④ 9

**24.** 22번의 테이블에서 다음 Oracle SQL과 결과가 같은 것은?

```sql
SELECT C.ID, O.OID
FROM CUST C, ORD O
WHERE C.ID = O.ID(+)
  AND O.STATUS(+) = 'Y';
```

① `SELECT C.ID, O.OID FROM CUST C LEFT OUTER JOIN ORD O ON C.ID = O.ID WHERE O.STATUS = 'Y';`
② `SELECT C.ID, O.OID FROM CUST C LEFT OUTER JOIN ORD O ON C.ID = O.ID AND O.STATUS = 'Y';`
③ `SELECT C.ID, O.OID FROM CUST C RIGHT OUTER JOIN ORD O ON C.ID = O.ID AND O.STATUS = 'Y';`
④ `SELECT C.ID, O.OID FROM CUST C INNER JOIN ORD O ON C.ID = O.ID AND O.STATUS = 'Y';`

**25.** EMP(EMPNO, ENAME, DEPTNO), DEPT(DEPTNO, DNAME) 테이블이 있을 때, 실행하면 **오류가 발생하는** 것은?

① `SELECT DEPTNO, E.ENAME FROM EMP E JOIN DEPT D USING (DEPTNO);`
② `SELECT E.DEPTNO, D.DNAME FROM EMP E JOIN DEPT D USING (DEPTNO);`
③ `SELECT DEPTNO, DNAME FROM EMP NATURAL JOIN DEPT;`
④ `SELECT E.DEPTNO, D.DNAME FROM EMP E JOIN DEPT D ON E.DEPTNO = D.DEPTNO;`

**26.** DELETE, TRUNCATE, DROP에 대한 설명으로 적절하지 **않은** 것은?

① DELETE는 COMMIT 전이라면 ROLLBACK으로 되돌릴 수 있다.
② TRUNCATE는 테이블 구조는 남기고 모든 데이터를 삭제한다.
③ DROP은 데이터와 테이블 구조를 모두 삭제한다.
④ TRUNCATE는 WHERE 절로 조건에 맞는 일부 행만 삭제할 수 있다.

**27.** 두 테이블에 대해 다음 SQL 중 결과가 **다른 하나**는?

[PROD]

| PID |
| --- |
| P1 |
| P2 |
| P3 |
| P4 |
| P5 |

[BLACK]

| PID |
| --- |
| P2 |
| NULL |
| P4 |

① `SELECT COUNT(*) FROM PROD WHERE PID NOT IN (SELECT PID FROM BLACK);`
② `SELECT COUNT(*) FROM PROD P WHERE NOT EXISTS (SELECT 1 FROM BLACK B WHERE B.PID = P.PID);`
③ `SELECT COUNT(*) FROM PROD P LEFT OUTER JOIN BLACK B ON P.PID = B.PID WHERE B.PID IS NULL;`
④ `SELECT COUNT(*) FROM (SELECT PID FROM PROD MINUS SELECT PID FROM BLACK);`

**28.** 서브쿼리에 대한 설명으로 적절하지 **않은** 것은?

① 스칼라 서브쿼리는 한 행, 한 칼럼만 반환해야 한다.
② 연관 서브쿼리는 서브쿼리 안에서 메인쿼리의 칼럼을 사용한다.
③ FROM 절의 인라인 뷰 안에서는 ORDER BY를 사용할 수 없다.
④ 다중 행 서브쿼리에는 IN, ANY, ALL 같은 다중 행 비교 연산자를 사용한다.

**29.** [T29] 테이블에 대해 (가), (나)의 결과로 옳은 것은?

| GRP | SAL |
| --- | --- |
| B | 100 |
| B | 200 |
| B | 300 |
| B | 400 |
| A | 150 |
| A | 250 |

```sql
(가) SELECT COUNT(*) FROM T29
     WHERE GRP = 'B' AND SAL > ALL (SELECT SAL FROM T29 WHERE GRP = 'A');
(나) SELECT COUNT(*) FROM T29
     WHERE GRP = 'B' AND SAL > ANY (SELECT SAL FROM T29 WHERE GRP = 'A');
```

① 3, 2 ② 2, 2 ③ 1, 3 ④ 2, 3

**30.** 두 테이블에 대해 다음 SQL을 실행한 결과로 옳은 것은?

[D30]

| D |
| --- |
| 10 |
| 20 |
| 30 |
| 40 |

[E30]

| DEPT | SAL |
| --- | --- |
| 10 | 5000 |
| 20 | 3000 |
| 20 | 2000 |
| 30 | 3500 |
| NULL | 9000 |

```sql
SELECT D FROM D30 D
WHERE EXISTS (SELECT 1 FROM E30 E WHERE E.DEPT = D.D AND E.SAL > 3000);
```

① 10 ② 10, 30 ③ 10, 20, 30 ④ 10, 30, 40

**31.** [T31] 테이블에 대해 (가), (나)의 결과로 옳은 것은?

| NAME | DEPT | SAL |
| --- | --- | --- |
| A | 10 | 300 |
| B | 10 | 500 |
| C | 20 | 500 |
| D | 20 | 400 |
| E | NULL | 500 |

```sql
(가) SELECT NAME FROM T31
     WHERE (DEPT, SAL) IN (SELECT DEPT, MAX(SAL) FROM T31 GROUP BY DEPT);
(나) SELECT NAME FROM T31
     WHERE SAL IN (SELECT MAX(SAL) FROM T31 GROUP BY DEPT);
```

① (가) B, C / (나) B, C, E
② (가) B, C, E / (나) B, C, E
③ (가) B, C / (나) B, C
④ (가) B / (나) B, C, E

**32.** 두 테이블에 대해 각 SQL의 결과 행 수로 옳은 것은?

[X1]

| C |
| --- |
| 1 |
| 2 |
| 2 |
| NULL |

[X2]

| C |
| --- |
| 2 |
| 3 |
| NULL |

```sql
(가) SELECT C FROM X1 UNION SELECT C FROM X2;
(나) SELECT C FROM X1 INTERSECT SELECT C FROM X2;
(다) SELECT C FROM X1 MINUS SELECT C FROM X2;
```

① 3, 1, 1 ② 4, 1, 1 ③ 5, 2, 2 ④ 4, 2, 1

**33.** 집합 연산자에 대한 설명으로 적절하지 **않은** 것은?

① 각 SELECT 문의 칼럼 수와 데이터 타입이 서로 맞아야 한다.
② ORDER BY는 전체 집합 연산의 마지막에 한 번만 쓸 수 있다.
③ 결과의 칼럼 이름은 첫 번째 SELECT 문을 따른다.
④ INTERSECT는 두 결과에 모두 있는 행을 중복까지 포함하여 출력한다.

**34.** [S34] 테이블에 대해 각 SQL의 결과 행 수로 옳은 것은?

| REGION | CAT | AMT |
| --- | --- | --- |
| 서울 | A | 100 |
| 서울 | B | 200 |
| 부산 | A | 300 |
| 부산 | A | 400 |

```sql
(가) SELECT REGION, CAT, SUM(AMT) FROM S34 GROUP BY ROLLUP(REGION, CAT);
(나) SELECT REGION, CAT, SUM(AMT) FROM S34 GROUP BY CUBE(REGION, CAT);
(다) SELECT REGION, CAT, SUM(AMT) FROM S34 GROUP BY GROUPING SETS(REGION, CAT);
```

① 6, 8, 4 ② 6, 7, 4 ③ 5, 8, 4 ④ 6, 8, 5

**35.** 34번의 [S34] 테이블에 다음 SQL을 실행했을 때 결과에 **나올 수 없는** 행은?

```sql
SELECT CASE GROUPING(REGION) WHEN 1 THEN '전체' ELSE REGION END AS 지역,
       CASE GROUPING(CAT) WHEN 1 THEN '소계' ELSE CAT END AS 분류,
       SUM(AMT) AS 합계
FROM S34
GROUP BY ROLLUP(REGION, CAT);
```

① 서울 | 소계 | 300
② 전체 | 소계 | 1000
③ 전체 | A | 800
④ 부산 | A | 700

**36.** `GROUP BY ROLLUP(A, B)`와 결과가 같은 것은?

① `GROUP BY GROUPING SETS((A, B), A, ())`
② `GROUP BY CUBE(A, B)`
③ `GROUP BY GROUPING SETS(A, B, ())`
④ `GROUP BY GROUPING SETS((A, B), (A), (B))`

### 37~41번 공통 [SCORE] 테이블

| NAME | CLS | PT |
| --- | --- | --- |
| A | 1 | 90 |
| B | 1 | 80 |
| C | 1 | 80 |
| D | 1 | 70 |
| E | 2 | 95 |
| F | 2 | 85 |

**37.** 다음 SQL에서 NAME이 D인 행의 (R1, R2) 값은?

```sql
SELECT NAME,
       RANK()       OVER (PARTITION BY CLS ORDER BY PT DESC) AS R1,
       DENSE_RANK() OVER (ORDER BY PT DESC)                  AS R2
FROM SCORE;
```

① (4, 3) ② (6, 5) ③ (3, 5) ④ (4, 5)

**38.** 다음 SQL에서 NAME이 B, C인 행의 S 값은?

```sql
SELECT NAME, SUM(PT) OVER (PARTITION BY CLS ORDER BY PT DESC) AS S
FROM SCORE;
```

① B 170, C 250
② B 250, C 250
③ B 170, C 170
④ B 250, C 320

**39.** 다음 SQL에서 NAME이 A, C, F인 행의 S 값은?

```sql
SELECT NAME,
       SUM(PT) OVER (ORDER BY NAME ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING) AS S
FROM SCORE;
```

① A 170, C 230, F 180
② A 90, C 230, F 85
③ A 170, C 240, F 180
④ A 260, C 230, F 275

**40.** 다음 SQL에서 NAME이 B, F인 행의 (L, N) 값은?

```sql
SELECT NAME,
       LAG(PT, 2, 0) OVER (ORDER BY NAME) AS L,
       LEAD(PT)      OVER (ORDER BY NAME) AS N
FROM SCORE;
```

① B (NULL, 80) / F (70, NULL)
② B (0, 80) / F (70, 0)
③ B (90, 80) / F (85, NULL)
④ B (0, 80) / F (70, NULL)

**41.** 다음 SQL에서 G 값이 1인 행의 수와 G 값이 4인 행의 수는?

```sql
SELECT NAME, NTILE(4) OVER (ORDER BY PT DESC, NAME) AS G
FROM SCORE;
```

① 2, 1 ② 1, 2 ③ 2, 2 ④ 1, 1

**42.** [SCORE] 테이블에서 PT가 높은 순서로 **상위 3명**을 정확히 구하는 SQL은?

① `SELECT NAME FROM SCORE WHERE ROWNUM <= 3 ORDER BY PT DESC;`
② `SELECT NAME FROM (SELECT NAME FROM SCORE ORDER BY PT DESC) WHERE ROWNUM <= 3;`
③ `SELECT NAME FROM (SELECT NAME, ROWNUM RN FROM SCORE ORDER BY PT DESC) WHERE RN <= 3;`
④ `SELECT NAME FROM (SELECT NAME FROM SCORE ORDER BY PT DESC) WHERE ROWNUM BETWEEN 1 AND 3 AND ROWNUM > 1;`

### 43~44번 공통 [ORG] 테이블

| ID | PID | NAME |
| --- | --- | --- |
| 1 | NULL | CEO |
| 2 | 1 | 영업 |
| 3 | 1 | 개발 |
| 4 | 2 | 영업1팀 |
| 5 | 2 | 영업2팀 |
| 6 | 3 | 개발1팀 |
| 7 | 6 | 앱파트 |

**43.** (가), (나)의 결과 행 수로 옳은 것은?

```sql
(가) SELECT NAME FROM ORG
     START WITH PID IS NULL
     CONNECT BY PRIOR ID = PID AND NAME <> '영업';
(나) SELECT NAME FROM ORG
     WHERE NAME <> '영업'
     START WITH PID IS NULL
     CONNECT BY PRIOR ID = PID;
```

① 4, 6 ② 6, 4 ③ 4, 4 ④ 6, 6

**44.** 다음 SQL 결과의 **마지막 행**의 NAME과 LV는?

```sql
SELECT NAME, LEVEL AS LV FROM ORG
START WITH NAME = '앱파트'
CONNECT BY ID = PRIOR PID;
```

① 앱파트, 1 ② CEO, 4 ③ CEO, 1 ④ 개발, 3

**45.** [Q_SALES] 테이블에 대해 다음 SQL을 실행한 결과로 옳은 것은?

| YR | QTR | AMT | REP |
| --- | --- | --- | --- |
| 2026 | Q1 | 100 | kim |
| 2026 | Q2 | 200 | kim |
| 2026 | Q1 | 50 | lee |
| 2027 | Q1 | 300 | kim |

```sql
SELECT *
FROM (SELECT YR, QTR, AMT FROM Q_SALES)
PIVOT (SUM(AMT) FOR QTR IN ('Q1' AS Q1, 'Q2' AS Q2))
ORDER BY 1;
```

①
| YR | Q1 | Q2 |
| --- | --- | --- |
| 2026 | 150 | 200 |
| 2027 | 300 | 0 |

②
| YR | Q1 | Q2 |
| --- | --- | --- |
| 2026 | 100 | 200 |
| 2026 | 50 | NULL |
| 2027 | 300 | NULL |

③
| QTR | 2026 | 2027 |
| --- | --- | --- |
| Q1 | 150 | 300 |
| Q2 | 200 | NULL |

④
| YR | Q1 | Q2 |
| --- | --- | --- |
| 2026 | 150 | 200 |
| 2027 | 300 | NULL |

**46.** 다음 SQL의 결과로 옳은 것은?

```sql
SELECT REGEXP_SUBSTR('tel:010-1234-5678', '[0-9]+', 1, 2),
       REGEXP_COUNT('a1b22c333', '[0-9]+')
FROM DUAL;
```

① 010, 3 ② 010, 6 ③ 1234, 3 ④ 1234, 6

**47.** 두 테이블에 대해 MERGE를 실행한 뒤 `SELECT COUNT(*), SUM(AMT) FROM TGT;`의 결과로 옳은 것은?

[TGT]

| ID | AMT |
| --- | --- |
| 1 | 100 |
| 2 | 200 |
| 3 | 300 |

[SRC]

| ID | AMT |
| --- | --- |
| 2 | 250 |
| 3 | 300 |
| 4 | 400 |

```sql
MERGE INTO TGT T
USING SRC S
ON (T.ID = S.ID)
WHEN MATCHED THEN
  UPDATE SET T.AMT = S.AMT
  DELETE WHERE T.AMT >= 300
WHEN NOT MATCHED THEN
  INSERT (T.ID, T.AMT) VALUES (S.ID, S.AMT);
```

① 4, 1050 ② 2, 650 ③ 2, 350 ④ 3, 750

**48.** 비어 있는 테이블 T(C NUMBER)에 대해 Oracle에서 다음을 순서대로 실행한 뒤 `SELECT COUNT(*) FROM T;`의 결과는?

```sql
INSERT INTO T VALUES (1);
SAVEPOINT SP1;
INSERT INTO T VALUES (2);
CREATE TABLE X (C NUMBER);
INSERT INTO T VALUES (3);
SAVEPOINT SP2;
INSERT INTO T VALUES (4);
ROLLBACK TO SP2;
ROLLBACK;
```

① 0 ② 1 ③ 2 ④ 3

**49.** 다음 테이블에 아래 INSERT 문을 ①부터 순서대로 실행할 때 **오류가 발생하는** 것은? (Oracle)

```sql
CREATE TABLE D49 (DEPT NUMBER PRIMARY KEY);
INSERT INTO D49 VALUES (10);
INSERT INTO D49 VALUES (20);

CREATE TABLE TB49 (
  ID    NUMBER PRIMARY KEY,
  EMAIL VARCHAR2(30) UNIQUE,
  DEPT  NUMBER REFERENCES D49(DEPT)
);
INSERT INTO TB49 VALUES (1, 'a@x', 10);
```

① `INSERT INTO TB49 VALUES (2, NULL, 20);`
② `INSERT INTO TB49 VALUES (3, NULL, NULL);`
③ `INSERT INTO TB49 VALUES (4, 'a@x', 20);`
④ `INSERT INTO TB49 VALUES (5, 'b@x', NULL);`

**50.** 다음 상황에 대한 설명으로 가장 적절한 것은?

```sql
-- 사용자 A (테이블 T의 소유자)
GRANT SELECT ON T TO B WITH GRANT OPTION;
-- 사용자 B
GRANT SELECT ON T TO C;
-- 사용자 A
REVOKE SELECT ON T FROM B;
```

① B만 권한을 잃고, C는 권한을 그대로 유지한다.
② REVOKE에 CASCADE CONSTRAINTS를 붙여야만 C의 권한이 회수된다.
③ B와 C 모두 SELECT 권한을 잃는다.
④ WITH GRANT OPTION 대신 WITH ADMIN OPTION을 썼다면 C의 권한도 함께 회수된다.

---

시작 시각과 종료 시각을 적고, 답은 10문항씩 이유와 함께 보내기
