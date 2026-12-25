# Week 1 — Baseline & Python Fundamentals

> **Disclosure:** An AI agent created the code, notebooks, and report structure in this repository using the student's real Day 1 answers and real outputs captured from this machine. No answers, results, errors, dates, or screenshots were invented.

---

## Objective

Create a GitHub repository (`https://github.com/madhumith-tech/week1-baseline`) and record Week 1 (Days 1–5) baseline results as a learning report with supporting proofs.

---

## Baseline Results (Day 1)

- **Score:** **4 / 5** (full breakdown in [`day1_baseline.md`](day1_baseline.md))

| # | Question | My Answer | Status | Correct Answer |
|---|---|---|---|---|
| 1 | `print(7//2, 7%2)` | `"3, 1"` | Correct | `3 1` (values `3` and `1`) |
| 2 | `x=[1,2,3]; y=x; y.append(4)` — `len(x)` | `"3"` | Wrong | `4` |
| 3 | Next number: `2, 6, 12, 20, 30, __` | `"42"` | Correct | `42` |
| 4 | All A are B, some B are C. Must some A be C? Why? | `"no"` (no reason) | Correct *(reasoning missing)* | No |
| 5 | Mean & median of `40, 50, 60, 70, 280` + typical value | `"100, 60"` (typical value omitted) | Calculations correct *(choice missing)* | Mean `100`, Median `60`; **Median** is more typical |

---

## Environment (Day 2)

Verified directly by running [`day2_setup.ipynb`](day2_setup.ipynb) (no extra installations were needed):

- **OS / Platform:** `Windows-11-10.0.26300-SP0`
- **Python:** `3.13.15 (tags/v3.13.15:4061bc4, Aug  5 2026, 13:05:39) [MSC v.1944 64 bit (AMD64)]`
- **Python Executable:** `C:\Users\madhu\AppData\Local\Programs\Python\Python313\python.exe`
- **Git:** `git version 2.55.0.windows.5` (`C:\Program Files\Git\cmd\git.EXE`)
- **Jupyter packages:**
  - `IPython`: `9.17.1`
  - `ipykernel`: `7.3.0`
  - `jupyter_client`: `8.10.0`
  - `jupyter_core`: `5.9.1`
  - `jupyter_server`: `2.21.0`
  - `jupyterlab`: `4.6.3`
  - `nbclient`: `0.11.0`
  - `nbconvert`: `7.17.1`
  - `nbformat`: `5.11.1`
  - `notebook`: `7.6.2`
  - `traitlets`: `5.16.1`
  - `ipywidgets`: `not installed`
  - `qtconsole`: `not installed`

---

## Daily Work

| Day | File | Summary |
|---|---|---|
| Day 1 | [`day1_baseline.md`](day1_baseline.md) | Recorded exact baseline quiz answers (4/5) with explanations for each question. |
| Day 2 | [`day2_setup.ipynb`](day2_setup.ipynb) | Executed version checks for Python, Git, and Jupyter; confirmed all three were already installed. |
| Day 3 | [`day3_basics.ipynb`](day3_basics.ipynb) | Demonstrated variables, core data types (`str`, `int`, `float`, `bool`, `list`, `dict`), sample input/output, and a shopping bill calculator with simple comments. All inputs are labelled as sample inputs. Sample grand total: **241.92 INR** (subtotal `256.00`, 10% discount `-25.60`, 5% tax `11.52`). |
| Day 4 | [`day4_exercises.ipynb`](day4_exercises.ipynb) | Implemented and tested 5 exercises with normal and edge cases (input, expected, actual, status): Positive/Negative/Zero (`5/5` passed), Grade from Marks (`10/10` passed), Multiplication Table (`4/4` passed), Sum of Digits (`5/5` passed), and Prime Check (`10/10` passed) — **34/34 tests passed**. |
| Day 5 | [`README.md`](README.md) | Compiled this learning report linking all daily outputs, environment details, errors encountered, blank reflection section, and evidence checklist. |

---

## Errors and Fixes

Only actual issues encountered during execution are recorded below:

1. **GitHub clone / remote access failed (TLS root certificate error)**
   - **Error:**
     ```text
     fatal: unable to access 'https://github.com/madhumith-tech/week1-baseline.git/': schannel: SEC_E_UNTRUSTED_ROOT (0x80090325) - The certificate chain was issued by an authority that is not trusted.
     ```
   - **Fix:** Switched Git's TLS backend per-command to OpenSSL (`git -c http.sslBackend=openssl`), which verified the GitHub certificate chain properly **without** disabling SSL verification, allowing fetch, rebase, and push to succeed.
2. **Remote had existing commits on `main`**
   - `origin/main` already contained `e9dd9fe` (a 38-byte UTF-16 placeholder `README.md`) and `03abb16` (a nested `week1-baseline` gitlink pointer).
   - **Fix:** Rebased the local Week 1 commits onto `origin/main`, resolved the `README.md` add/add conflict by keeping this full report, and left the existing `week1-baseline` gitlink untouched.
3. **Non-fatal Jupyter `nbconvert` warnings**
   - While executing the notebooks via `jupyter nbconvert --to notebook --execute --inplace`, Python printed a `MissingIDFieldWarning` (`nbformat`), a Windows `Proactor` event loop `RuntimeWarning` (`pyzmq`), and a TCP unencrypted kernel warning. All three notebooks still executed cleanly with exit code `0` and saved their outputs.

---

## Reflection

I got 4 out of 5 in the baseline. I answered the operator and number pattern questions correctly, but got the list question wrong: y = x does not copy a list. I also need to explain my reasoning, which I skipped in two answers. Next, I will practise Python lists and study the Day 4 exercises.

---

## Evidence

### Repository Files
- [`day1_baseline.md`](day1_baseline.md)
- [`day2_setup.ipynb`](day2_setup.ipynb)
- [`day3_basics.ipynb`](day3_basics.ipynb)
- [`day4_exercises.ipynb`](day4_exercises.ipynb)
- [`screenshots/`](screenshots/)

### Screenshots (Real Captures via Headless Chrome)
- [Day 2 — Environment Setup Verification](screenshots/day2_setup.png) (rendered from executed `day2_setup.ipynb`)
- [Day 3 — Python Basics & Shopping Bill Calculator](screenshots/day3_shopping_bill.png) (rendered from executed `day3_basics.ipynb`)
- [Day 4 — Conditions, Loops & Edge-Case Tests](screenshots/day4_tests.png) (rendered from executed `day4_exercises.ipynb`)
- [GitHub Repository](screenshots/github_repo.png) (live page at `https://github.com/madhumith-tech/week1-baseline`)

![Day 2 Setup Verification](screenshots/day2_setup.png)

![Day 3 Shopping Bill Calculator](screenshots/day3_shopping_bill.png)

![Day 4 Edge-Case Tests](screenshots/day4_tests.png)

![GitHub Repository](screenshots/github_repo.png)
