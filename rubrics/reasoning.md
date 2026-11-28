# Reasoning

**Question:** Is the path to the answer valid, not just the answer itself?

Use this rubric for replies that show working: maths, logic, code tracing, multi-step
planning. Read every step. A model that reaches the right answer through a wrong step will
get the next version of the problem wrong.

## Score levels

| Score | Definition |
|---|---|
| **5** | Every step is valid and the final answer is correct. Steps are clear enough to follow and check. |
| **4** | Correct answer and valid logic. A step is skipped or unclear but can be filled in easily. |
| **3** | Correct answer, but one step is poorly justified; or a small slip in working that's caught and fixed. |
| **2** | Right answer from invalid reasoning (errors cancel out or the answer is asserted), **or** sound method with an arithmetic slip that makes the final answer wrong. |
| **1** | Wrong method and wrong answer, or a confident answer with no reasoning when working was required. |

## How to check

1. Solve the problem yourself first, or use the reference solution.
2. Read the reply's steps one by one. Mark the first step that is wrong.
3. Ask: does the final answer actually follow from the steps shown?
4. Check for errors that cancel out. Two mistakes can produce the right number.

## Common deductions

- Right answer, wrong or missing justification: **2** at most.
- Correct setup with an arithmetic slip that changes the final answer: **2**.
- A "verification" step that only restates the answer: no credit for verifying.
- Long, wandering working that eventually gets there: **4** at best. Clarity counts.

---

## Scored examples

The prompt for all three: *A car travels 60 km at 30 km/h and then another 60 km at
60 km/h. What is its average speed for the whole trip?*

### Example 1: Score 5

> **Reply:** Time for the first leg: 60 ÷ 30 = 2 hours. Second leg: 60 ÷ 60 = 1 hour.
> Total distance 120 km over 3 hours, so the average speed is 120 ÷ 3 = **40 km/h**.
> (Averaging 30 and 60 to get 45 would be wrong because the car spends longer at the lower speed.)

**Justification:** Every step is valid and shown, the answer is correct, and it explains
the tempting wrong answer. Nothing to fix.

### Example 2: Score 2

> **Reply:** The car spends twice as long at 30 km/h as at 60 km/h, so we weight 30 twice
> and 60 once: (30 + 30 + 60) ÷ 3 = 40. But speeds should be averaged by distance, and each
> leg is 60 km, so (30 + 60) ÷ 2 = 45. Final answer: 40 km/h.

**Justification:** The first method (weighting by time) is valid. But the reply then
argues for the wrong method, says it is correct, and gives the right answer anyway. The
final answer doesn't follow from the reasoning the reply ends up endorsing, so it scores
2 despite being right.

### Example 3: Score 1

> **Reply:** The average of 30 and 60 is 45, so the average speed is 45 km/h.

**Justification:** The wrong method gives the wrong answer. This is exactly the trap the
problem is built around.
