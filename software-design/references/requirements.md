# Writing requirements (Step 5)

Sources: [S7] NASA SE Handbook Appendix C; [S5] OWASP ASVS 5.0.0; [S2] ISO/IEC/IEEE 15288 and ISO/IEC/IEEE 29148 (paid, cited only).

## Words

| Word | Use it for | Source |
|---|---|---|
| shall | A requirement. It is verified. | [S7] |
| will | A fact or a statement of purpose. It is not verified. | [S7] |
| should | A goal. It is not a requirement. | [S7] |

ASVS uses "must" in the same sense as "shall": it holds requirements only, never recommendations [S5].

## Form

- Product requirement: "The <component> shall <do or be something measurable>." [S7]
- People requirement: active voice, name who does what. [S7]
- State what is needed, not how to build it. Ask "why do we need this?" to find the real requirement. [S7]
- Give tolerances for performance values. [S7]
- Prefer positive statements; avoid "shall not" where you can. [S7]
- Give the rationale and the assumptions. Confirm assumptions before the requirement is agreed. [S7]
- Few open values. If a value is not known, write the best estimate, mark it "to be resolved", and record who resolves it and by when. [S7]

## Review checklist (one pass per requirement)

From [S7], Requirements Validation Checklist, grouped and shortened:

1. **Clear:** one thought, one subject and one verb; no "as appropriate", "etc.", "and/or", no indefinite pronouns.
2. **Verifiable:** it can be tested, demonstrated, inspected or analysed at the level where it is written; success criteria can be stated; no words such as "fast", "easy", "flexible", "user-friendly".
3. **Needed:** ask what the worst outcome would be without it. Separate needs from wants.
4. **Traceable:** unique ID; traced up to its source (standard, need or decision) and down to its check.
5. **At the right level:** no implementation detail, no operating procedure, no task assignment.
6. **Consistent:** no conflict with other requirements; terms match the glossary.
7. **Feasible and correct:** technically possible; tolerances defensible, not over-tight.
8. **Complete as a set:** functional, performance, interface, environment, safety, security, operability, maintainability and reliability (including error detection and recovery) are all considered.

## Documentation requirements

Some rules differ for every product (which file types may be uploaded, session timeouts, which data is sensitive). A standard cannot fix them in advance. Write two requirements [S5]:

1. A documentation requirement: the decision is written down (in a document, or in a shared code library everyone must use).
2. An implementation requirement: the product does what the document says.

Verify the two separately [S5].

## Citing external standards

Always include the version: for example `v5.0.0-6.2.1` for OWASP ASVS 5.0.0, chapter 6, section 2, requirement 1. Without the version, the ID may point to a different requirement after an update [S5].

## Tailoring and forks

- Drop chapters or sections that do not apply, and say why [S5].
- Raise individual requirements to a higher level if your risk calls for it [S5].
- If you publish your own version, keep each requirement ID's meaning unchanged [S5].
- ISO/IEC/IEEE 15288 makes tailoring a formal, normative step (Annex A) [S2].
