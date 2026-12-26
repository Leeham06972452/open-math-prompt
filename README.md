# Open Math Prompt

A reusable prompt for investigating open mathematical problems. It asks the solver to define what would settle the question, test proposed arguments against known pitfalls, and say exactly what remains unproved.

| Prompt | Read on GitHub | Copy the full text |
| --- | --- | --- |
| Reusable template | [Template](TEMPLATE.md) | [Plain text](https://raw.githubusercontent.com/Leeham06972452/open-math-prompt/main/TEMPLATE.md) |
| Worked example | [Twin Prime Conjecture](TWIN-PRIME-CONJECTURE.md) | [Plain text](https://raw.githubusercontent.com/Leeham06972452/open-math-prompt/main/TWIN-PRIME-CONJECTURE.md) |

## How to use it

1. Open the template as plain text and copy it into a new conversation.
2. Replace `[PROBLEM NAME OR DESCRIPTION]` with your question. Include the exact statement if several versions share a name.
3. Send the prompt. Check the proposed argument against the success criteria, especially any step labelled conditional or unresolved.

For a ready-to-use example, copy the Twin Prime Conjecture prompt as written. It shows why proving that some small prime gap recurs infinitely often still leaves the question of a gap of exactly two open.

<details>
<summary>What do the eight sections cover?</summary>

1. **Notation and definitions** — What do the terms and symbols mean?
2. **Solution framework** — What form could a resolution take?
3. **Success criteria** — What must the argument establish?
4. **Constraints** — Which assumptions or shortcuts would invalidate it?
5. **Problem statement** — What is the exact question?
6. **Known successful examples** — What works in simpler cases or related settings?
7. **Non-examples** — Where do plausible arguments fail?
8. **Current state of research** — What is known, and what step remains open?

</details>

A convincing answer can still contain a proof gap. Treat any claimed resolution as a candidate for independent mathematical review.
