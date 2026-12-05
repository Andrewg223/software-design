# Validation with real users (Step 7)

Sources: [S1] ISO 9000 (2015 edition clause 3.8.13; 2026 edition entry not read); [S2] ISO/IEC/IEEE 15288 (validation process 6.4.11); [S13] GOV.UK Service Manual; [S16] Nielsen 2000, Hwang and Salvendy 2010, Schmettow 2012; ISO 9241-11:2018 and ISO 9241-210:2019 (paid, abstracts only).

## What validation is

- Validation checks the intended use: can the intended users do their real tasks with the product? [S1]
- It is a separate process from verification [S2]. A product can pass every requirement and still fail validation, if the requirements were wrong.
- Usability, the usual target of validation for software, is the extent to which specified users reach specified goals with effectiveness, efficiency and satisfaction in a specified context of use (ISO 9241-11:2018 definition, as widely cited; the standard's text was not read).

## How to run it [S13]

1. **Who:** actual or likely users of the product. Not the team, not friends.
2. **What:** tasks with a clear goal that are relevant, believable and do not hint at the answer. Several small tasks in a logical order usually work better than one long one.
3. **How:** watch each person try the tasks and think aloud. Stay quiet. Tell them you are testing the product, not them.
4. **Data:** use their own data only where the product can handle it securely; otherwise give them a made-up character and dummy documents.
5. **Access needs:** let people use their own devices and assistive technology (screen readers, magnifiers, speech recognition). Learn how those tools work first, so you can tell a product problem from a tool problem.
6. **When:** on prototypes early (alpha), on the built product (beta), and on the live product. Also on an existing product before you redesign it.
7. **Record:** decide on recording and a note-taker for every session; store personal data securely.

## How many users: what the field says [S16]

| Source | Finding | Conditions |
|---|---|---|
| Nielsen (2000) | About 5 users per round find most problems; run several small rounds instead of one big one | Qualitative think-aloud; each distinct user group tested separately; about 20 users for quantitative studies |
| Hwang and Salvendy (2010), meta-analysis of 27 experiments | 10±2 users to find 80% of problems | Basic conditions; weak fit for expert review methods |
| Schmettow (2012) | Fixed numbers can underestimate the sample, because some problems are hard to see | When usability is critical, keep adding users until almost no new problems appear |

Agreed across the field: real users, real tasks, test early, test in repeated rounds, fix and re-test. Split: the number per round. Why: different methods, problem visibility, evaluator skill and how critical the product is.

Rule for this skill: small repeated rounds by default; each user group separately; more users, or test until no new problems appear, for critical products.

## Turning findings into work

- Each finding becomes a new or changed requirement, or a defect against an existing one.
- Verify the fix, then validate it in the next round.
- Human-centred design (ISO 9241-210:2019) treats this as a loop through the whole life cycle; its Annex B checklist supports a claim of conformance (abstract only; text not read).
