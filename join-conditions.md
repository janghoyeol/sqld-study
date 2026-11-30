# 조건이 '하는 중'에 들어올 때 · JOIN ON vs WHERE / 집합 연산 WHERE (2026-11-30)

[join-setops-review.md](join-setops-review.md) 6번(LEFT JOIN + ON 조건)을 틀린 뒤 따로 정리
확인 5문항 **5/5** (이유까지 전부 정확)

## 0. 조건이 적용되는 때
```
① FROM / JOIN … ON   ← 짝을 고르는 중
② WHERE              ← 다 붙인 뒤 행 거르기
③ GROUP BY → HAVING → SELECT
④ UNION / MINUS …    ← SELECT가 각각 끝난 뒤 합치기
⑤ ORDER BY           ← 맨 마지막 한 번
```

## 1. JOIN 중에 들어오는 조건
- **INNER JOIN**: ON에 쓰든 WHERE에 쓰든 결과 같음
- **LEFT JOIN**: 위치 × 어느 표 열이냐로 4가지

| | 오른쪽 표(T2) 열 조건 | 왼쪽 표(T1) 열 조건 |
| --- | --- | --- |
| **ON** | Ⓐ 짝 후보만 줄어듦, 왼쪽 행 전부 남음 | Ⓑ ⚠️ 왼쪽 행 **안 줄어듦**. FALSE인 왼쪽 행은 짝을 전부 잃고 오른쪽 칸 NULL |
| **WHERE** | Ⓒ NULL 채운 행 탈락 → INNER처럼 (`IS NULL`이면 짝 없던 행만 남음) | Ⓓ 왼쪽 행이 정상적으로 걸러짐 |

```
T1 LEFT JOIN T2 ON T1.K = T2.K AND T1.V = 'b'   → 5행 (3, NULL, NULL, NULL) 포함
T1 LEFT JOIN T2 ON T1.K = T2.K WHERE T1.V = 'b' → 2행
```
- NULL이 되는 건 **오른쪽 칸뿐**, 왼쪽 값은 그대로
- Oracle (+): **(+) 붙은 조건 = ON**, 안 붙은 조건 = WHERE (INNER처럼 됨)

### 푸는 순서
1. ON의 **키 조건만으로** 붙인 표 (조건 걸기 전)
2. ON 추가 조건으로 **짝 지우기** → 짝 다 잃은 왼쪽 행은 NULL 달고 남김
3. WHERE로 **행 지우기**

## 2. 집합 연산 중에 들어오는 조건
- WHERE는 **자기 SELECT 하나에만** 붙음 (맨 아래 WHERE가 전체에 걸리지 않음)
- 전체를 거르려면 ① 각 SELECT에 WHERE를 따로, 또는 ② **인라인 뷰로 감싸고 바깥 WHERE** (바깥에선 꺼낸 열만 사용 가능)
- MINUS 뒤쪽에 조건 → 빼는 양이 줄어 **결과가 늘어남**
- ORDER BY는 맨 끝 한 번

## 확인 5문항 (T1·T2는 [join-setops-drill.md](join-setops-drill.md)와 같음)
| 번호 | 내용 | 정답 |
| --- | --- | --- |
| 1 | LEFT + ON `T1.V IS NOT NULL` / WHERE 같은 조건 | 5, 4 |
| 2 | LEFT + ON `T2.V = 'b'` 결과에 나오는 행 | (3, NULL, NULL, NULL) |
| 3 | (+) 붙은 조건 / 안 붙은 조건 | 5, 1 |
| 4 | UNION 위쪽만 WHERE / 바깥 WHERE / 양쪽 WHERE (`K >= 2`, NULL 탈락) | 4, 3, 3 |
| 5 | MINUS 뒤쪽 WHERE / 바깥 WHERE / 반대 방향 | 3, 0, 3 |

## 한 줄
**ON은 짝을 고르고, WHERE는 행을 지운다. 집합 연산의 WHERE는 자기 SELECT만 지운다.**
