---
name: software-design
description: A researched method for designing, building, migrating or launching any software (apps, websites, APIs, databases, backends, infrastructure, SaaS components). Find the best professional standards for each component, tailor them by risk, write pass-or-fail requirements, verify them in a verification matrix, check the system against them (conformity assessment), validate with real users, record design decisions, and update the standard after incidents. Use before and during any software design, build, migration or go-live work, and when someone asks "is this production ready", "which standard applies", "how do we prove it works" or "how should we decide between these options".
---

# Software design

**This skill is a method, not a library of documents.** It teaches how to do the work: go out and find the best (global maximum) standards for any component, tailor them, write requirements, verify them, assess the system against them, fix the gaps and keep the standard current. The standards named in `references/sources.md` (ISO, NASA, FAA, NIST, OWASP, Google SRE, WHO) are examples of what professionals use. They are named and linked, never copied. Always look for the newest edition yourself.

Every rule below names its source in square brackets, for example [S7]. The source list with links is in `references/sources.md`. Nothing here is invented: where the skill joins two sources into one step, it says so.

## Words used in this skill

| Word | Meaning | Source |
|---|---|---|
| Requirement | A statement of what the product shall do or be. It must be verifiable with a pass or fail result. | [S2] [S5] |
| Verification | Proof, with objective evidence, that the specified requirements are met. "Did we build it right?" | [S1] |
| Validation | Proof, with objective evidence, that the requirements for the intended use are met. "Did we build the right thing?" | [S1] |
| Verification method | How a requirement is proved: test, inspection, analysis or demonstration. | [S3] |
| Verification matrix | A table: each requirement, its verification method and the stage where it is checked. | [S4] [S3] |
| Conformity assessment | Showing whether specified requirements are met. It can show gaps (a negative result). | [S6] |
| Level | How strict a requirement set is (for example Level 1, 2, 3). Chosen by risk. | [S5] [S12] |
| Standard document | The document that holds a component's requirements and its verification part. Keep one per component, or one per project with one section per component. | Method of this skill |

## When to use it

- Before any design or build work on a component. If the component has no standard yet, write it first.
- During the build: run the verification checks that belong to the build stage.
- Before go-live: run the full conformity assessment.
- After any incident: update the standard (step 9).

## The method (10 steps)

Do the steps in order. Each step lists what it produces. Steps 1 and 2 are the research method of this skill (standards first, highest authority, latest edition, primary text); the reason a standard can serve as the requirements is [S6]. Detail and templates are in the reference files.

### Step 1. Name the component and its field

1. Split the system into components (login, database, file storage, email, UI, and so on). Each component gets its own standard: its own standard document, or its own section in a project's standard document.
2. For each component, write down the technical terms professionals use for it. Search under those terms, not under product names. Keep this list: these are the names you use from now on (hard rule 7).
3. Search for the formal standard first, then official vendor documentation, then best-practice research, then real-world examples. Do not start from competitors or from the system you already have.

Produces: a list of components with their technical terms.

### Step 2. Find the global maximum standard for each component

1. Map the field before choosing: find the international standards, sector standards, government frameworks and large surveys that cover the component. Report what they agree on and where they differ.
2. Pick the highest-authority source. Standards are used as the specified requirements because they represent broad agreement [S6].
3. Check that you have the latest edition: look on the publisher's own page for revisions and drafts.
4. Read the primary text of the parts you use. If it is paid and you cannot read it, say so plainly, name the price, and use the best free primary source in its place. Never fill a gap from memory.

Produces: for each component, the named standards with links, edition and date. See `references/sources.md` for a starter list.

### Step 3. Tailor the standard and pick a level by risk

1. Remove the parts that do not apply (for example, a machine-to-machine API does not need web front-end requirements) [S5].
2. Rate what a failure of this component would do to confidentiality, integrity and availability: low (limited harm), moderate (serious harm) or high (severe or catastrophic harm) [S12]. The highest of the three is the component's rating [S12].
3. Pick the level that matches the rating. Where a standard has levels, low → Level 1, moderate → Level 2, high → Level 3. (This mapping joins [S12] and [S5]; it is the method of this skill, not a rule from either source.)
4. A project may set a stricter default, for example "always the highest reasonable level". Any requirement kept below its target is a deviation: write it down with its reason and the person who approved it.
5. If you make your own version of a standard, keep traceability: a requirement ID must keep one meaning [S5].

Produces: a tailored requirement set and a target level per component. Detail: `references/risk-and-levels.md`.

### Step 4. Make design choices on purpose

1. List every serious option, including "do nothing" [S8].
2. Set criteria. Mandatory criteria remove options; weighted criteria rank the rest [S8].
3. Use a formal trade study only when the choice is complex, uncertain, has many criteria or many stakeholders. Use a quick decision for clear-cut choices [S8].
4. Record each significant choice as a decision record: context, decision, status, consequences (good and bad), and the options rejected. Never edit a reversed decision; mark it superseded and link the new one [S9] [S10].

Produces: decision records. Detail and templates: `references/decisions.md`.

### Step 5. Write the requirements

1. Use "shall" for a requirement, "will" for a fact, "should" for a goal [S7].
2. One requirement, one thought, one unique ID [S7].
3. Say what is needed, not how to build it [S7].
4. Give the rationale and the assumptions [S7].
5. Every requirement must be verifiable with a pass or fail result [S5] [S7]. Vague words ("fast", "easy", "user-friendly", "as appropriate", "etc.") fail review [S7].
6. Where a decision must be documented (for example which file types may be uploaded), write a documentation requirement and a matching implementation requirement. Check them separately [S5].
7. Cite external requirements with their version, for example `v5.0.0-1.2.5` for OWASP ASVS [S5].

Produces: the Requirements part of each component section. Detail: `references/requirements.md`.

### Step 6. Write the verification part (the verification matrix)

For every requirement, add one row:

| Field | What to write |
|---|---|
| Check ID | Unique, stable ID |
| Requirement | The requirement ID it proves |
| Level | Level 1, 2 or 3 |
| Method | Test, inspection, analysis or demonstration [S3] |
| Evidence | What proves a pass: test log, screenshot, script output, configuration export, measured value [S5] |
| Stage | Design, build, go-live gate, or repeating (for example a monthly backup restore) [S4] [S11] |
| Automated | Yes or no. Automate wherever possible [S5] [S11] |

Rules:

- Testing is one of four methods. Setup and operation are mostly proved by inspection or demonstration [S3].
- An off-the-shelf scanner is not enough on its own. Business logic and access control need checks written for this application, usually as unit or integration tests [S5].
- Check early, from design onwards. A weak design found late has to be unwound [S11].
- Keep each stage's list short and put the most critical checks first (see `references/checklists.md`) [S14] [S15].

Produces: the Verification part of each component section. Template: `references/templates.md`.

### Step 7. Validate with real users

1. Validation is its own step. It asks whether the product does the job for its intended users, not whether it meets the written requirements [S1] [S2].
2. Watch real or likely users try real tasks, thinking aloud. Tasks have a clear goal and do not hint at the answer [S13].
3. Test early and in small, repeated rounds: fix, then test again [S13] [S16].
4. Test each distinct user group separately. Include people who use assistive technology, on their own devices [S13] [S16].
5. Use more participants when the product is critical; the field disagrees on one fixed number [S16].
6. Turn each finding into a new or changed requirement, or a defect, and verify the fix.

Produces: validation findings and changes. Detail: `references/validation.md`.

### Step 8. Run the conformity assessment

1. Compare the built system against every requirement in scope [S6].
2. Write a report that states: the scope, the level aimed for, every requirement checked with its result, the failures and how to fix them, the requirements not applicable and why, the methods used (so the check can be repeated), and the evidence [S5].
3. State who did the assessment: the team itself (first party) or an independent body (third party) [S6].
4. Prefer assessments with full access to documentation and code over black-box testing [S5].
5. Fix every gap and verify again. Go live only when every go-live-gate check passes, or each failure is a written, approved deviation.

Produces: a conformity assessment report. Template: `references/templates.md`.

### Step 9. Keep it running and learn from incidents

1. Run the repeating checks on their schedule (for example backup restore tests).
2. After every incident, add what was learned to the standard as new or changed requirements and checks [S11].
3. Over time, turn proven checks into code, so new work meets the standard by default [S11].

Produces: an updated standard document.

### Step 10. Report

Tell the owner, in plain words: the scope, what passed, what failed, the deviations and what still needs their decision. This is the conformity assessment report from Step 8 in short form [S5].

## Hard rules

1. No requirement without a verification method [S3] [S5].
2. No "pass" without evidence [S5].
3. No standard used without checking its latest edition and reading the primary text of the parts used. Paid texts that were not read are named as not read.
4. No guessing: every requirement and every number traces to a source or is labelled as the team's own decision.
5. Verification and validation are two separate activities [S1] [S2].
6. A standard document is a living document: it changes after every incident [S11].
7. No invented names. For everything you name, use the term that its readers already know: the user's own word on a page, in a menu, a product, a course or a message [S18] [S19], and the professional's established term in a specification, a database or code. Before you use a name, find it in real use (search data, user research, standards, well-known products) and note where. If a term is known only to professionals and users must see it, explain it in plain words the first time. The owner may choose a brand name; that is the only exception, and it is recorded as a decision. (The rule for users comes from the two sources. The same rule for specifications and code, the check for real use and the exception are the method of this skill.)

## Reference files

| File | Read it when |
|---|---|
| `references/sources.md` | Finding standards; checking a source; adding a citation |
| `references/requirements.md` | Writing or reviewing requirements (Step 5) |
| `references/verification.md` | Choosing methods, writing the matrix, assessing conformity (Steps 6 and 8) |
| `references/risk-and-levels.md` | Rating a component and picking its level (Step 3) |
| `references/decisions.md` | Choosing between options and recording the choice (Step 4) |
| `references/validation.md` | Testing with users (Step 7) |
| `references/checklists.md` | Writing short, usable check lists for each stage |
| `references/templates.md` | Copy-ready templates: standard section, matrix row, decision record, assessment report |

## Licence

This skill is released under CC BY-SA 4.0 (see `LICENSE.md`). It states ideas from its sources in its own words and links to them. No ISO, IEEE or Google SRE text is copied.
