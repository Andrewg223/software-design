# Sources

Every rule in this skill names one of these sources. Each entry says what the source is, what this skill takes from it, and whether its text is free. Paid texts are cited, never copied. Always check the publisher's page for a newer edition before you rely on an entry: the editions below were checked on 4 Dec 2026.

## How to use this list

- It is a starting library, not the full answer. For your component, search for the formal standard under its technical terms first (see SKILL.md, Steps 1 and 2).
- Prefer, in order: international standards (ISO, IEC, IEEE, W3C), sector and government frameworks (NIST, NASA, FAA, OWASP), official vendor documentation, large surveys and reviews, then single studies and articles.

## Verification, validation and conformity

**[S1] ISO 9000:2026, Quality management: Fundamentals and vocabulary (Edition 5, May 2026, replaces ISO 9000:2015).** Paid. Front matter and contents read in the publisher's preview (https://webstore.ansi.org/preview-pages/ISO/preview_ISO+9000-2026.pdf); the term entries were not read. The definitions below come from the 2015 edition (clauses 3.8.12 verification, 3.8.13 validation). The 2026 edition renumbered Clause 3: check the new clause numbers and wording before you quote them. Verification = objective evidence that specified requirements are fulfilled. Validation = objective evidence that requirements for a specific intended use are fulfilled. The same verification definition appears in the NIST glossary, citing ISO/IEC/IEEE 15288.
- https://csrc.nist.gov/glossary/term/verification

**[S2] ISO/IEC/IEEE 15288:2023, System life cycle processes (Edition 2, May 2023, replaces 2015).** Paid; contents page read. Verification (6.4.9) and validation (6.4.11) are separate processes; decision management (6.3.3) and risk management (6.3.4) are their own processes; tailoring is a normative annex (Annex A).
- https://en.wikipedia.org/wiki/ISO/IEC_15288
- https://iteh.eu/catalog/standards/iso/4109ef6c-8070-4ebe-89d8-c45ae8413981/iso-iec-ieee-15288-2023

**[S3] NASA Systems Engineering Handbook, SP-2016-6105 Rev 2.** Free (US Government work). Verification proves each "shall" statement by test, analysis, inspection or demonstration, or a combination.
- https://www.nasa.gov/sites/default/files/atoms/files/nasa_systems_engineering_handbook_0.pdf
- https://essp.larc.nasa.gov/EVI-6/pdf_files/NASA_SystemsEngineeringHandbookRev2.pdf

**[S4] Verification matrix.** Free. FAA guidance on the Verification Requirements Traceability Matrix (VRTM): how each requirement is verified, at which stage, by which method. NASA calls it the Requirements Verification Matrix (Appendix D).
- https://www.faa.gov/sites/faa.gov/files/2022-02/VVSPT-E5-GDE-017_VRTM_V3.0.pdf
- https://www.nasa.gov/reference/appendix-d-requirements-verification-matrix/

**[S5] OWASP Application Security Verification Standard (ASVS) 5.0.0, May 2025.** Free, CC BY-SA 4.0. 17 chapters, 345 requirements (70 at Level 1, 183 at Level 2, 92 at Level 3; levels are cumulative). Takes from it: every requirement is verifiable with pass or fail; requirements are "must", not "should"; documentation requirements are checked separately from implementation; pick a level by risk; tailored versions (forks) must keep requirement IDs stable; cite as `v5.0.0-chapter.section.requirement`; a verification report lists scope, level, all requirements checked, exceptions, non-applicable items and the methods used; evidence is required; automated tools alone are not enough; documentation-led testing is preferred to black-box testing.
- https://github.com/OWASP/ASVS/tree/master/5.0/en
- https://github.com/OWASP/ASVS/blob/master/5.0/en/0x03-What-is-the-ASVS.md
- https://github.com/OWASP/ASVS/blob/master/5.0/en/0x04-Assessment_and_Certification.md

**[S6] ISO/IEC 17000:2020, Conformity assessment: vocabulary and general principles; ISO/IEC 17067.** Paid; definitions read via free sources. Conformity assessment = demonstration that specified requirements are fulfilled; standards are often used as the specified requirements because they represent broad consensus; the result can be negative (gaps); first party = self-assessment, third party = independent body.
- https://blog.ansi.org/anab/third-ingredient-in-conformity-assessment/
- https://www.snv.ch/files/content/Dokumente/News%20und%20Newslettertexte/ISO_IEC%2017000_Conformity%20assessment_Vocabulary%20and%20general%20principles.pdf

## Requirements

**[S7] NASA SE Handbook Rev 2, Appendix C, How to Write a Good Requirement.** Free. "Shall" = requirement, "will" = fact, "should" = goal; one thought per statement; state what, not how; rationale and assumptions; avoid vague words; unique numbering; traceability both ways; verifiable by test, demonstration, inspection or analysis.
- https://www.nasa.gov/reference/appendix-c-how-to-write-a-good-requirement/

**ISO/IEC/IEEE 29148:2018, Requirements engineering (Edition 2, confirmed 2024; Edition 3 in draft).** Paid; contents page read only. Covers the requirement construct, the characteristics of single requirements and of sets, attributes, and change management. [S7] is used in its place in this skill.
- https://www.iso.org/standard/72089.html

## Testing

**[S17] ISO/IEC/IEEE 29119 series, Software testing.** Part 1:2022 concepts (listed free at ISO); Part 2:2021 test processes; Part 3:2021 test documentation; Part 4:2021 test techniques; Part 5:2024 keyword-driven testing. Testing is one of the four verification methods; this series governs that method only.
- https://www.iso.org/standard/81291.html
- https://www.iso.org/standard/79428.html

## Decisions

**[S8] NASA SE Handbook Rev 2, section 6.8, Decision Analysis.** Free. Steps: guidelines, criteria (mandatory and weighted), alternatives (including doing nothing), evaluation methods, evaluation on repeatable scales, recommendation, report. Formal analysis only when the decision warrants it.
- https://www.nasa.gov/reference/6-8-decision-analysis

**[S9] Michael Nygard, Documenting Architecture Decisions (2011).** Free. The architecture decision record (ADR): title, context, decision, status, consequences; one or two pages; reversed decisions are kept and marked superseded.
- https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions

**[S10] Martin Fowler, Architecture Decision Record (24 Mar 2026).** Free. Same model; statuses proposed, accepted, superseded; note what change in context should trigger a review.
- https://www.martinfowler.com/bliki/ArchitectureDecisionRecord.html

## Operations and launch

**[S11] Google, Site Reliability Engineering (2016), chapter 32 and Appendix E.** Free online, CC BY-NC-ND 4.0 (ideas stated in own words here; nothing copied). Production readiness review with a checklist specific to the service, built from a production guide; engage early (design, build, launch, post-launch); move proven practice into code so services are production ready by design; feed lessons from incidents back into the guide. Appendix E is a launch coordination checklist.
- https://sre.google/sre-book/evolving-sre-engagement-model/
- https://sre.google/sre-book/launch-checklist/

## Risk and levels

**[S12] NIST FIPS 199, Standards for Security Categorization (Feb 2004).** Free. Rate potential impact on confidentiality, integrity and availability as LOW (limited adverse effect), MODERATE (serious) or HIGH (severe or catastrophic); a system takes the highest rating (high-water mark).
- https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.199.pdf

**ISO 31000:2018, Risk management: guidelines (Edition 2, confirmed 2023, revision planned).** Paid; abstract read only. The international framework for identifying, assessing, treating, monitoring and communicating risk.
- https://www.iso.org/standard/65694.html

## Validation and usability

**[S13] GOV.UK Service Manual, Using moderated usability testing (updated 3 Oct 2017).** Free. Watch real or likely users do tasks while thinking aloud; use in alpha, beta and live; tasks with a clear goal that do not hint at the answer; support assistive technology on users' own devices.
- https://www.gov.uk/service-manual/user-research/using-moderated-usability-testing

**[S16] How many users: the field.** Free. Nielsen (2000): about 5 users per round, several rounds, each user group separately, about 20 for quantitative studies. Hwang and Salvendy (2010) meta-analysis: 10±2 for 80% problem discovery under basic conditions. Schmettow (2012): both rules can underestimate; for critical products add users until almost no new problems appear.
- https://www.nngroup.com/articles/why-you-only-need-to-test-with-5-users/
- https://cacm.acm.org/research/number-of-people-required-for-usability-evaluation
- https://cacm.acm.org/?p=43164

**ISO 9241-11:2018 (usability definitions) and ISO 9241-210:2019 (human-centred design).** Paid; abstracts and contents pages read. Usability = specified users reach specified goals with effectiveness, efficiency and satisfaction in a specified context of use. 9241-210 Annex B is a conformance checklist.
- https://www.iso.org/standard/63500.html
- https://www.iso.org/standard/77520.html

## Names and words

**[S18] Nielsen Norman Group, Match Between the System and the Real World (usability heuristic 2), Anna Kaley, 1 July 2018.** Free. Use words, phrases and concepts that users already know, not the terms of the system or the team. Never assume that users understand a word the way you do. Unknown words make people look elsewhere or give up. Familiar words are also the words that people search for. Read on 25 Dec 2026. The article says nothing about invented names or about readers who are specialists.
- https://www.nngroup.com/articles/match-system-real-world/

**[S19] GOV.UK Service Manual, Naming your service (published 18 Oct 2016).** Free. A good name uses the words that users use, is based on search data and user research, describes the task and not the technology, and is not led by brand or marketing. Test the name before and after launch. Read on 25 Dec 2026.
- https://www.gov.uk/service-manual/design/naming-your-service

## Checklists

**[S14] Degani and Wiener, Human Factors of Flight-Deck Checklists: The Normal Checklist, NASA CR-177549 (1990).** Free. Long lists invite skipping; chunk by system; most critical items first; responses state the actual value; explicit completion call; challenge-response keeps a second check that a do-list loses.
- https://ntrs.nasa.gov/citations/19910017830

**[S15] WHO Surgical Safety Checklist, Implementation Manual (2009), and the evidence on it.** Free. Pause points; one coordinator; spoken confirmation; five to nine items per section; no more than a minute per section; each item one clear action; adapt locally but do not remove safety steps; test with one team first. Evidence is mixed: large fall in deaths in the 2009 trial (Haynes et al.), no change after mandated adoption in Ontario (Urbach et al. 2014), lower odds of death with very mixed results across studies (ISOS 2018), and a 300-study review showing that how the checklist is actually completed explains much of the difference (Armstrong et al. 2022).
- https://www.leapfroggroup.org/sites/default/files/Files/WHO_SafeSurgeryChecklistImplementationManual.pdf
- https://www.nejm.org/doi/full/10.1056/NEJMsa0810119
- https://pubmed.ncbi.nlm.nih.gov/24620866/
- https://kclpure.kcl.ac.uk/portal/en/publications/the-surgical-safety-checklist-and-patient-outcomes-after-surgery-/
- https://pubmed.ncbi.nlm.nih.gov/35393355/
