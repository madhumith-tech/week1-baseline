# Day 1 — Baseline Assessment (Python, Logic, Data Literacy)

- **Recorded score:** 4 / 5
- **Notes:** Exact answers were provided directly by the student. No answers were invented.

---

## Results Summary

| # | Question | Student Answer | Status | Correct Answer |
|---|---|---|---|---|
| 1 | `print(7//2, 7%2)` | `"3, 1"` | Correct | `3 1` (values `3` and `1`) |
| 2 | `x=[1,2,3]; y=x; y.append(4)` — what is `len(x)`? | `"3"` | Wrong | `4` |
| 3 | Next number: `2, 6, 12, 20, 30, __` | `"42"` | Correct | `42` |
| 4 | All A are B, and some B are C. Must some A be C? Why? | `"no"` (no reason given) | Correct *(reasoning missing)* | No |
| 5 | Mean and median of `40, 50, 60, 70, 280`. Which better describes a typical value? | `"100, 60"` (typical-value choice missing) | Calculations correct *(choice missing)* | Mean `100`, Median `60`; **Median** is more typical |

---

## Detailed Explanations

### Question 1 — Floor Division and Modulo
- **Prompt:** What does `print(7//2, 7%2)` show?
- **My answer:** `"3, 1"`
- **Result:** Correct.
- **Explanation:**
  - `7 // 2` performs integer (floor) division: `2` fits into `7` three whole times, giving `3`.
  - `7 % 2` computes the remainder after division: `7 - (3 × 2) = 1`.
  - Minor formatting note: `print(7//2, 7%2)` prints `3 1` (separated by a space, without a comma).

### Question 2 — List Aliasing (Reference Assignment)
- **Prompt:** If `x = [1, 2, 3]; y = x; y.append(4)`, what is `len(x)`?
- **My answer:** `"3"`
- **Result:** Wrong. The correct answer is `4`.
- **Explanation:**
  - In Python, lists are mutable objects. Writing `y = x` does **not** make a separate copy of the list—both `x` and `y` point to the **same** list object in memory.
  - When `y.append(4)` runs, it modifies that shared list to `[1, 2, 3, 4]`.
  - Therefore, `len(x)` is `4`. (To copy a list separately, you would use `y = x.copy()` or `y = x[:]`.)

### Question 3 — Number Pattern
- **Prompt:** Next number: `2, 6, 12, 20, 30, __`
- **My answer:** `"42"`
- **Result:** Correct.
- **Explanation:**
  - The differences between consecutive terms increase by 2 each time: `+4`, `+6`, `+8`, `+10`, `+12`.
  - Equivalently, the sequence follows $n(n + 1)$: `1×2=2`, `2×3=6`, `3×4=12`, `4×5=20`, `5×6=30`, `6×7=42`.

### Question 4 — Deductive Logic
- **Prompt:** All A are B, and some B are C. Must some A be C? Why?
- **My answer:** `"no"` *(no reason provided)*
- **Result:** Correct answer, though the explanation was left blank.
- **Explanation:**
  - The B items that are C might be completely separate from the A items inside B.
  - **Counterexample:** All dogs (A) are animals (B), and some animals (B) are cats (C). That does **not** mean some dogs are cats.

### Question 5 — Mean, Median, and Outliers
- **Prompt:** Mean and median of `40, 50, 60, 70, 280`. Which better describes a typical value?
- **My answer:** `"100, 60"` *(did not state which better describes a typical value)*
- **Result:** Calculations correct; typical-value choice was omitted.
- **Explanation:**
  - **Mean:** `(40 + 50 + 60 + 70 + 280) / 5 = 500 / 5 = 100`.
  - **Median:** The values are already sorted; the middle (3rd) value is `60`.
  - **Which is more typical?** The **median (`60`)** better represents a typical value because `280` is an extreme outlier that pulls the mean upward above four of the five data points.
