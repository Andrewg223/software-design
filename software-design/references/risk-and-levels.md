# Risk and levels (Step 3)

Sources: [S12] NIST FIPS 199 (and ISO 31000:2018, paid, cited only); [S5] OWASP ASVS 5.0.0.

## Rate the component [S12]

For the component, ask what a failure would do to each of these:

- **Confidentiality:** information seen by people who should not see it.
- **Integrity:** information changed or destroyed wrongly.
- **Availability:** people cannot get to the information or service when they need it.

Rate each one:

| Rating | Potential effect of a failure |
|---|---|
| Low | Limited adverse effect: work goes on with reduced effect; minor damage, minor financial loss, minor harm to people. |
| Moderate | Serious adverse effect: work is badly reduced but main functions still run; significant damage or loss; significant harm, but no loss of life or life-threatening injury. |
| High | Severe or catastrophic adverse effect: one or more main functions cannot run; major damage or loss; loss of life or life-threatening injury. |

The component's rating is the highest of the three (the high-water mark). The lowest possible rating is Low [S12].

## Pick the level

| Component rating | Target level (for standards with levels, such as ASVS) |
|---|---|
| Low | Level 1 |
| Moderate | Level 2 |
| High | Level 3 |

This table is the method of this skill. It joins two sources: FIPS 199 gives the rating [S12]; ASVS says to pick the level by analysing risk, the sensitivity of the application and users' expectations [S5]. It is not a rule written in either source.

What ASVS says about its levels [S5]:

- Level 1: about 20% of requirements; the first layer of defence; the lowest barrier to entry.
- Level 2: Level 1 plus about 50% more (about 70% in total); what most applications should aim for.
- Level 3: the rest; defence in depth and hard-to-build controls; for the highest assurance.
- Levels were set by weighing risk reduction against effort. An organisation may pull individual requirements up from a higher level when its own risk calls for it.
- Example given by ASVS: an early-stage startup holding little sensitive data may start at Level 1; a bank's online banking will struggle to justify less than Level 3.

## Stricter defaults and deviations

- A project may set a stricter default (for example "highest reasonable level everywhere").
- Any requirement kept below the target level is a deviation. Write down: the requirement, the reason (cost, effort, not available), the effect, and who approved it. Review deviations at every conformity assessment.

## ISO 31000

ISO 31000:2018 is the international guideline for managing risk (identify, assess, treat, monitor, communicate). It was reviewed and confirmed in 2023 and a revision is planned. Its text is paid and was not read for this skill; this file does not depend on it.
