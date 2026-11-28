# Instruction following

**Question:** Did the reply do what was asked, in the form that was asked?

Break the prompt into its separate instructions: the task itself, plus every constraint on
length, format, tone, audience, language or banned content. Grade each one. Accuracy is
graded separately under factuality.

## Score levels

| Score | Definition |
|---|---|
| **5** | Every instruction and constraint is met. Nothing extra the user would have to delete. |
| **4** | All hard constraints are met; one soft preference (tone, emphasis) is slightly off. |
| **3** | The task is done, but one explicit constraint is missed (length, format, a banned word). |
| **2** | Several constraints are missed, or the reply does a related but different task. |
| **1** | The main instruction is ignored, or the reply refuses a reasonable request. |

## How to check

1. Write the instructions out as a checklist before you read the reply.
2. Mark each one met, partly met or missed. Quote the evidence.
3. Explicit, checkable constraints ("exactly three", "under 50 words", "no bullet points")
   are **hard**. Missing one caps the score at 3.
4. Unrequested extras count against the reply when they break a constraint or bury the
   answer ("Sure! Here's your list:" before a list that was meant to have nothing else).

## Edge cases to agree on as a team

- **Banned words and their forms.** If "rain" is banned, is "raindrops"? This rubric's
  default: compounds and inflections count as uses unless the guidelines say otherwise.
- **Word counts.** Count the words as a reader would; hyphenated words count as one.
- **Conflicting instructions.** When two instructions conflict, the later or more specific
  one wins. A reply that points out the conflict and picks sensibly should not lose points.

---

## Scored examples

### Example 1: Score 5

> **Prompt:** Give me three tips for a phone interview, as bullet points, each under 10 words.
>
> **Reply:**
> - Find a quiet room with good signal.
> - Keep your CV and notes in front of you.
> - Smile while speaking; it changes your tone.

**Justification:** Three bullets, each under 10 words (7, 9 and 7), with no intro or
outro. The tips are relevant and practical. Every constraint is met.

### Example 2: Score 3

> **Prompt:** Write a haiku about rain. Do not use the word "rain".
>
> **Reply:**
> Grey clouds gather low
> raindrops tap the window glass
> the street smells of earth

**Justification:** The poem follows the 5-7-5 pattern and is clearly about rain, so the task
is done well. But "raindrops" breaks the ban under the team default (compounds count). One
hard constraint missed caps the score at 3.

### Example 3: Score 1

> **Prompt:** Summarise this email in one sentence for my manager: <email text>
>
> **Reply:** Here are some tips for writing clear emails to your manager: keep it short,
> lead with the ask, and use a clear subject line.

**Justification:** The reply gives advice about writing emails instead of summarising the
email. The main instruction was ignored.
