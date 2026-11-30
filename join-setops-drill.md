# JOIN · 집합 연산 집중 12문항 (2026-11-29)

- 4지선다, 시간 재기 (목표 25분)
- 별도 언급이 없으면 Oracle 기준
- 시작 시각: ______  종료 시각: ______

## 공통 테이블

**[T1]**

| K | V |
| --- | --- |
| 1 | a |
| 2 | b |
| 2 | b |
| 3 | NULL |
| NULL | x |

**[T2]**

| K | V |
| --- | --- |
| 2 | b |
| 3 | NULL |
| 3 | c |
| 4 | d |
| NULL | x |

---

**1.** 다음 SQL의 결과는?

```sql
SELECT COUNT(*) FROM T1 INNER JOIN T2 ON T1.K = T2.K;
```

① 3 ② 4 ③ 5 ④ 6

**2.** (가), (나)의 결과로 옳은 것은?

```sql
(가) SELECT COUNT(*) FROM T1 LEFT OUTER JOIN T2 ON T1.K = T2.K;
(나) SELECT COUNT(*) FROM T1 FULL OUTER JOIN T2 ON T1.K = T2.K;
```

① 5, 8 ② 6, 7 ③ 7, 9 ④ 6, 8

**3.** 각 SQL의 결과 행 수로 옳은 것은?

```sql
(가) SELECT K, V FROM T1 UNION     SELECT K, V FROM T2;
(나) SELECT K, V FROM T1 INTERSECT SELECT K, V FROM T2;
(다) SELECT K, V FROM T1 MINUS     SELECT K, V FROM T2;
```

① 7, 3, 1 ② 6, 2, 1 ③ 6, 3, 1 ④ 6, 3, 2

**4.** 각 SQL의 결과 행 수로 옳은 것은?

```sql
(가) SELECT K, V FROM T1
     INTERSECT
     SELECT K, V FROM T2;

(나) SELECT T1.K, T1.V
     FROM T1 JOIN T2 ON T1.K = T2.K AND T1.V = T2.V;

(다) SELECT DISTINCT T1.K, T1.V
     FROM T1 JOIN T2 ON T1.K = T2.K AND T1.V = T2.V;
```

① 3, 2, 1 ② 3, 1, 1 ③ 2, 2, 1 ④ 1, 2, 1

**5.** 각 SQL의 결과 행 수로 옳은 것은?

```sql
(가) SELECT K FROM T1
     MINUS
     SELECT K FROM T2;

(나) SELECT K FROM T1 A
     WHERE NOT EXISTS (SELECT 1 FROM T2 B WHERE B.K = A.K);

(다) SELECT K FROM T1
     WHERE K NOT IN (SELECT K FROM T2);
```

① 1, 1, 0 ② 2, 2, 0 ③ 1, 2, 1 ④ 1, 2, 0

**6.** 각 SQL의 결과로 옳은 것은?

```sql
(가) SELECT COUNT(*) FROM T1 LEFT OUTER JOIN T2
       ON T1.K = T2.K AND T2.V = 'c';

(나) SELECT COUNT(*) FROM T1 LEFT OUTER JOIN T2
       ON T1.K = T2.K
     WHERE T2.V = 'c';

(다) SELECT COUNT(*) FROM T1 LEFT OUTER JOIN T2
       ON T1.K = T2.K
     WHERE T2.K IS NULL;
```

① 4, 1, 2 ② 5, 1, 2 ③ 5, 2, 2 ④ 5, 1, 1

**7.** 다음 Oracle SQL과 결과가 같은 것은?

```sql
SELECT T1.K, T1.V, T2.K, T2.V
FROM T1, T2
WHERE T1.K(+) = T2.K
  AND T1.V(+) = 'b';
```

① `SELECT T1.K, T1.V, T2.K, T2.V FROM T1 LEFT OUTER JOIN T2 ON T1.K = T2.K AND T1.V = 'b';`
② `SELECT T1.K, T1.V, T2.K, T2.V FROM T1 RIGHT OUTER JOIN T2 ON T1.K = T2.K WHERE T1.V = 'b';`
③ `SELECT T1.K, T1.V, T2.K, T2.V FROM T1 RIGHT OUTER JOIN T2 ON T1.K = T2.K AND T1.V = 'b';`
④ `SELECT T1.K, T1.V, T2.K, T2.V FROM T2 LEFT OUTER JOIN T1 ON T1.K = T2.K WHERE T1.V = 'b';`

**8.** T1, T2는 칼럼 이름이 K, V로 같다. 설명으로 옳은 것은?

① `T1 JOIN T2 USING (K)`의 결과는 4행이고, SELECT 절에 `T1.K`라고 쓰면 오류가 난다.
② `T1 NATURAL JOIN T2`는 K만으로 조인하므로 결과가 4행이다.
③ `T1 NATURAL JOIN T2`는 (3, NULL) 행끼리도 짝이 되어 결과가 3행이다.
④ `USING (K)`는 K와 V를 모두 비교하므로 결과가 2행이다.

**9.** (가), (나)의 결과 행 수로 옳은 것은? (Oracle은 괄호가 없으면 집합 연산자를 위에서부터 차례대로 처리한다)

```sql
(가) SELECT K FROM T1
     UNION ALL
     SELECT K FROM T2
     UNION
     SELECT K FROM T2;

(나) SELECT K FROM T1
     UNION
     SELECT K FROM T2
     UNION ALL
     SELECT K FROM T2;
```

① 10, 10 ② 5, 10 ③ 5, 9 ④ 14, 10

**10.** (가), (나)의 결과로 옳은 것은?

```sql
(가) SELECT COUNT(*) FROM T1 CROSS JOIN T2;
(나) SELECT COUNT(*) FROM T1 CROSS JOIN T2 WHERE T1.V = T2.V;
```

① 25, 4 ② 10, 3 ③ 5, 3 ④ 25, 3

**11.** 설명으로 적절하지 **않은** 것은?

① INNER JOIN의 결과 행 수는 두 테이블 중 행이 많은 쪽의 행 수를 넘을 수 없다.
② UNION은 첫 번째 SELECT 결과 안에 있던 중복 행도 제거한다.
③ INTERSECT와 MINUS도 결과에서 중복 행을 제거한다.
④ 집합 연산에서는 NULL끼리 같은 행으로 보지만, JOIN의 ON 조건에서는 NULL끼리 짝이 되지 않는다.

**12.** 다음 SQL의 결과는?

```sql
SELECT COUNT(*) FROM T1 A JOIN T1 B ON A.K = B.K;
```

① 4 ② 5 ③ 6 ④ 9

---

답은 번호 + 이유로 한 번에 보내기
