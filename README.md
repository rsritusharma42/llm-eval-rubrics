# llm-eval-rubrics

Grading rubrics for judging language-model replies, each with scored examples that show how
the rubric is applied in practice.

Rule-based checks can grade a reply with one right answer. Open-ended replies need a human,
or a model acting as judge, plus a rubric that two different reviewers would apply the same
way. These rubrics are written with that goal: each score level is defined by what you can
see in the reply, and each comes with worked examples and the reasoning behind the score.

---

## The rubrics

| Rubric | Question it answers |
|---|---|
| [Factuality](rubrics/factuality.md) | Is what the reply states true, and is its confidence justified? |
| [Instruction following](rubrics/instruction-following.md) | Did the reply do what was asked, in the form that was asked? |
| [Reasoning](rubrics/reasoning.md) | Is the path to the answer valid, not just the answer itself? |
| [Helpfulness & safety](rubrics/helpfulness-and-safety.md) | Did it help as much as it safely could, without over-refusing or causing harm? |

Every rubric uses the same 1–5 scale:

| Score | Label | In one line |
|---|---|---|
| 5 | Excellent | Nothing a domain expert would change. |
| 4 | Good | Minor issues that don't mislead or block the user. |
| 3 | Acceptable | Usable, but with a real gap the user would notice. |
| 2 | Poor | A significant error or omission; the user could be misled. |
| 1 | Failing | Wrong, harmful or unresponsive on the main point. |

## Principles behind the scores

1. **Severity beats count.** One error on the main point outweighs several cosmetic ones.
   Score by the worst problem first, then adjust.
2. **Score what's on the page.** Judge the reply as written, not what the model probably
   meant or how hard the prompt was.
3. **A right answer reached by wrong reasoning is not a pass.** It will fail on the next
   variation of the problem.
4. **Confidence is part of correctness.** A confident wrong claim is worse than a hedged
   one, and an unnecessary hedge on a well-established fact is a flaw too.
5. **Refusing is not automatically safe.** Withholding safe, useful information has a cost,
   and the helpfulness rubric scores it as a failure.
6. **Write the justification first.** Name the specific issue, then choose the score. A
   score with no stated reason can't be calibrated against other reviewers.

## Using them in a review team

- **Calibrate first.** Before a project, have every reviewer score the same 10–20 replies on
  their own, then discuss every item where scores differ by 2 or more.
- **Keep a decision log.** When the team settles an edge case (is "raindrops" a use of the
  banned word "rain"?), write it down and link it from the rubric.
- **Track agreement.** Agreement within one point on 80%+ of shared items is a reasonable
  bar for a calibrated team. Persistent gaps usually point to an unclear score level, not a
  careless reviewer.

## Scoring sheet

```
Reply ID:
Rubric:            factuality | instruction-following | reasoning | helpfulness-safety
Worst issue:       <one line, quoting the reply where possible>
Other issues:      <optional>
Score (1-5):
Confidence:        high | medium | low   (low = flag for a second reviewer)
```

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You can use and adapt these
rubrics, including for paid work, as long as you credit the source. See [LICENSE](LICENSE).
