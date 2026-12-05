# Verification and conformity assessment (Steps 6 and 8)

Sources: [S1] ISO 9000; [S3] NASA SE Handbook; [S4] FAA VRTM and NASA Appendix D; [S5] OWASP ASVS 5.0.0; [S6] ISO/IEC 17000; [S11] Google SRE; [S17] ISO/IEC/IEEE 29119.

## Verification vs validation

- Verification: did we build it right? Evidence that the specified requirements are met [S1].
- Validation: did we build the right thing? Evidence that the intended use is met [S1]. See `validation.md`.
- They are separate processes [S2].

## The four verification methods [S3]

| Method | What you do | Typical software examples |
|---|---|---|
| Test | Run the product and compare the result with the expected result | Unit, integration and end-to-end tests; load tests |
| Inspection | Look at the code, configuration or setup | Row-level security turned on for every table; secrets not in the repository |
| Analysis | Work it out by calculation, models or tools | Cost per user; capacity estimate; dependency vulnerability scan read by a person |
| Demonstration | Show it working once, end to end | A real backup restore; a real failover |

Testing is one of the four methods, not the whole of verification. Setup and operation are mostly proved by inspection and demonstration [S3]. ISO/IEC/IEEE 29119 governs how to plan, design and document tests [S17].

## The verification matrix [S4]

One row per check. The matrix shows, for every requirement, how it is verified and at which stage [S4].

Stages used by this skill:

- **Design:** checked on the design or the decision record, before code.
- **Build:** checked on every build, ideally automatically.
- **Go-live gate:** must pass before the component serves real users.
- **Repeating:** checked on a schedule after go-live (for example a monthly restore test).

Checking at several stages, from design onwards, follows Google's early engagement model (design, build, launch, post-launch) [S11].

## Automation

- Automate every check you can, so it runs on every build [S5] [S11].
- Off-the-shelf scanners (static and dynamic analysis) cover only simple requirements and need tuning. Business logic and access control need checks written for this product, usually in the normal unit and integration test suite. "Testable using automation" does not mean "running an off-the-shelf tool" [S5].
- Long term, move proven checks into shared code or templates, so new components meet the standard by design [S11].

## Evidence [S5]

A pass needs evidence someone else can check: test logs, script output, screenshots, configuration exports, measured values. Record the observed value, not only "OK" (see `checklists.md`, [S14]).

## Conformity assessment [S6] [S5]

1. **Scope:** list the components and requirements included, and the target level. Say what was included, not only what was left out, and give a view on why anything was excluded [S5].
2. **Run every check** in scope with its stated method [S5].
3. **Report** [S5]:
   - scope and target level;
   - every requirement checked, with pass or fail;
   - failures, with how to fix them;
   - requirements not applicable, and why;
   - methods used, written so the assessment can be repeated;
   - evidence.
4. **Who assessed:** the team itself (first party) or an independent body (third party) [S6]. Never claim a certification the standard's owner does not give; OWASP, for example, certifies nobody [S5].
5. **Access:** assessments with documentation and source code find more, faster, than black-box testing [S5].
6. **Gaps:** a negative result is a normal outcome of conformity assessment [S6]. Fix, then verify again.
7. **Go-live:** all go-live-gate checks pass, or each failure is a written, approved deviation.

## After incidents [S11]

Add the lesson to the standard as a new or changed requirement and check. The standard document is never finished.
