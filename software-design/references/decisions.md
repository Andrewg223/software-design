# Choosing between options and recording the choice (Step 4)

Sources: [S8] NASA SE Handbook 6.8 Decision Analysis; [S9] Nygard 2011; [S10] Fowler 2026; [S2] ISO/IEC/IEEE 15288 (decision management is its own process, 6.3.3; paid, cited only).

## Formal or quick? [S8]

- **Quick decision:** clear-cut choices that a short discussion or clear advice settles. Steps can be combined.
- **Formal trade study:** the choice is complex, inputs are uncertain, there are many criteria, or many stakeholders. It costs time, so use it only when the decision is worth it.
- In both cases, the effort matches the consequences of the decision.

## The decision analysis steps [S8]

1. **Frame it.** What is being decided, in what context, with what intended outcome; who decides.
2. **Set criteria.** For each: what it measures, its scale, its acceptable range, its weight.
   - Mandatory criteria: an option that fails one is dropped.
   - Weighted criteria: used to rank the options that are left.
   - Criteria are objective, measurable and able to tell the options apart.
3. **List the options.** Brainstorm, search the literature and the standards, and prune a "trade tree". Include "do nothing". Record the options you drop and why. Even a single option goes in the matrix for a major decision.
4. **Choose how to evaluate.** For example a weighted trade-off matrix, a trade study, a simulation, a test or prototype, a user review.
5. **Evaluate.** Score every option against every criterion. Define each scale so that two people would give the same score ("a repeatable, measurable number"). Look at uncertainty only where it could change the ranking.
6. **Recommend.** Usually the top score. If you recommend a lower-scoring option, say why, and check whether the criteria or weights were wrong. Recommend more than one if they are close or uncertainty could swap them.
7. **Report.** Context, criteria, options, methods, assumptions, uncertainties, sensitivities, results, the decision with its rationale, and lessons learned.

## Recording the decision: the decision record (ADR) [S9] [S10]

Write one record for each architecturally significant decision: one that affects structure, non-functional characteristics (speed, security, cost), dependencies, interfaces or construction techniques [S9].

| Part | What goes in it | Source |
|---|---|---|
| Title | Short phrase with a number, for example "ADR 9: Managed Postgres for tenant data" | [S9] |
| Context | The forces at play, stated as facts, including the ones in tension | [S9] |
| Decision | Full sentences, active voice: "We will ..." | [S9] |
| Status | Proposed, accepted, later deprecated or superseded (with a link to the new record) | [S9] [S10] |
| Consequences | All of them: good, bad and neutral | [S9] |
| Options considered | The options rejected and why (from step 3 above) | [S8] |
| Review trigger | What change in context should make us look at it again | [S10] |

Rules:

- Keep it short: one or two pages [S9].
- Number records in order; never reuse a number [S9].
- Never rewrite a reversed decision. Keep it, mark it superseded, and link the record that replaces it [S9] [S10].
- The trade study is the evidence; the decision record is the record. Link them.
- Not every choice needs a record; only the significant ones [S9].
