# Templates

Copy and fill in. The structure comes from the sources named in each section; the exact layout is the method of this skill.

## 1. Standard document: one per component (or one section per component in a project document)

```markdown
## Component: <name>

### Context
- What it does in the system:
- Rating (confidentiality / integrity / availability): <low|moderate|high> each; overall: <highest>   (FIPS 199 [S12])
- Target level: <1|2|3>   (risk-and-levels.md)
- Standards used (name, edition, date checked, link, read in full or not):
  - ...
- Tailoring: parts left out and why   ([S5])
- Decision records that apply: ...

### Requirements
| ID | Requirement ("The <component> shall ...") | Source (with version) | Rationale | Level |
|---|---|---|---|---|
| <COMP>-R01 | ... | v5.0.0-x.y.z / ... | ... | 1 |

### Verification
| Check ID | Requirement | Level | Method | Evidence | Stage | Automated |
|---|---|---|---|---|---|---|
| <COMP>-V01 | <COMP>-R01 | 1 | Test / Inspection / Analysis / Demonstration | ... | Design / Build / Go-live gate / Repeating | Yes / No |

### Deviations
| Requirement | Target level | Kept at | Reason | Effect | Approved by | Date |
|---|---|---|---|---|---|---|

### Change log
| Date | Change | Why (incident, new edition, decision) |
|---|---|---|
```

## 2. Decision record ([S9] [S10] [S8])

```markdown
# ADR <number>: <short title>

Status: Proposed | Accepted | Deprecated | Superseded by ADR <n>
Date: <date>

## Context
<forces at play, stated as facts>

## Options considered
| Option | Mandatory criteria met? | Score | Why kept or dropped |
|---|---|---|---|

## Decision
We will ...

## Consequences
- Good:
- Bad:
- Neutral:

## Review trigger
<what change in context should make us look again>
```

## 3. Conformity assessment report ([S5] [S6])

```markdown
# Conformity assessment: <system>, <date>

- Assessed by: <team (first party) | independent body (third party)>
- Scope: <components and requirements included>; target level: <n>
- Excluded, with view on why: ...
- Methods used (repeatable): ...

## Results
| Check ID | Requirement | Result (pass / fail / not applicable) | Evidence (link) | Note |
|---|---|---|---|---|

## Failures and fixes
| Check ID | What failed | Fix | Owner | Re-verified on |
|---|---|---|---|---|

## Deviations accepted
...

## Go-live verdict
All go-live-gate checks pass: yes / no (list open items)
```

## 4. Validation round ([S13] [S16])

```markdown
# Validation round <n>: <product or feature>, <date>

- User group:
- Participants (number, real or likely users, assistive technology used):
- Tasks (goal only, no hints):
- Findings:
| Finding | Severity | New or changed requirement / defect | Fixed in | Re-tested in round |
|---|---|---|---|---|
```
