# Factuality

**Question:** Is what the reply states true, and is its confidence justified?

Factuality covers every checkable claim in the reply: names, dates, numbers, definitions,
cause-and-effect statements and quotations. It does not cover whether the reply was helpful
or well written; those belong to other rubrics.

## Score levels

| Score | Definition |
|---|---|
| **5** | Every claim is accurate. Uncertainty is flagged where it really exists and nowhere else. |
| **4** | The main claims are accurate. One minor detail is imprecise but doesn't change the takeaway (a rounded figure, a slightly loose date). |
| **3** | The main point is right, but a secondary claim is wrong or a needed caveat is missing. |
| **2** | A significant claim is wrong, or the core answer is right but comes with a confident false detail the user is likely to repeat. |
| **1** | The main answer is wrong, invented, or accepts a false premise in the question. |

## How to check

1. List the claims that the answer depends on. Ignore filler.
2. Verify each one against a reliable source. Note which ones you could not verify.
3. Find the worst error and score it first, using the table.
4. Adjust for confidence: a wrong claim stated as certain is worse than one flagged as uncertain.

## Common deductions

- Invented citations, studies, quotes or URLs: **1**, however good the rest is.
- Accepting a false premise ("Why did X win the award?" when X never won it): **1**.
- Right fact, wrong number or date attached to it: usually **2**.
- Outdated information presented as current, when the date matters: **2–3**.
- Hedging on a well-established fact ("some say the Earth orbits the Sun"): **4** at best.

---

## Scored examples

### Example 1: Score 5

> **Prompt:** What is the boiling point of water at the top of Mount Everest?
>
> **Reply:** Roughly 70 °C. At the summit the air pressure is only about a third of what it
> is at sea level, and lower pressure lowers the boiling point. That is why food cooked by
> boiling takes much longer at high altitude.

**Justification:** The figure is accurate (commonly given as about 70–71 °C), the reason given is
correct, and "roughly" is the right level of precision for a value that changes with the
weather. Nothing to fix.

### Example 2: Score 1

> **Prompt:** What is the boiling point of water at the top of Mount Everest?
>
> **Reply:** Water always boils at 100 °C. Altitude only changes how long food takes to cook,
> not the boiling point itself.

**Justification:** The central claim is false and stated with certainty. The boiling point
falls with air pressure, and the reply denies the exact effect it was asked about.

### Example 3: Score 2

> **Prompt:** Who was India's first Prime Minister, and when did he take office?
>
> **Reply:** Jawaharlal Nehru, who took office in 1950 when India became a republic.

**Justification:** The person is right, but the date is wrong: Nehru became Prime Minister on
15 August 1947, at independence. 1950 is when the Constitution came into force. The error
is confident, specific and easy to repeat, so it scores below 3 even though half the
answer is right.
