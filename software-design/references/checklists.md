# Writing check lists people will really use

The verification part of a standard is run by people (and by machines). A long, badly ordered list gets skipped. Sources: [S14] Degani and Wiener, NASA CR-177549 (aviation); [S15] WHO Surgical Safety Checklist manual and the evidence on it; [S11] Google SRE.

## Design rules

1. **Pause points.** Run the list at fixed moments in the work, not "whenever". The WHO checklist uses three; in software the stages are design, build, go-live gate and repeating [S15] [S11].
2. **Short.** About five to nine items per pause point; each pause takes no more than about a minute for people to run [S15]. Long lists invite skipping and short-cuts [S14].
3. **Chunked.** Split a long list into short groups by system (for example data, login, storage) [S14].
4. **Critical first.** Put the most critical checks at the start, not the end; the chance of finishing falls as interruptions build up [S14].
5. **One action each.** Every item names one clear action with a pass or fail result [S15].
6. **Real value, not "OK".** The answer states the actual value or state observed ("restore took 4 min, 0 rows lost"), not "checked" [S14].
7. **Check after doing.** Do the work first, then confirm each item against the list (challenge and response). This keeps a second check; a list that is read and done step by step loses it [S14]. Use step-by-step lists only where the order is strict (for example a migration runbook) [S14].
8. **A clear end.** The last item says the list is complete [S14].
9. **Not comprehensive.** The list holds the checks most likely to be missed or most harmful if missed, not everything [S15].
10. **Adapt, test, then spread.** Change the list to fit your work; do not remove safety checks because they are hard; try it on one component or team first, fix it, then roll it out [S15].
11. **Automate where you can.** A check that runs in code on every build cannot be skipped [S11].

## Why "how it is run" matters [S15]

The evidence on the WHO checklist is mixed:

- The 2009 trial in 8 hospitals saw deaths fall from 1.5% to 0.8%.
- Mandated adoption across 101 Ontario hospitals (2014) found no significant change.
- An international cohort with meta-analysis (2018) found lower odds of death, with very mixed results across studies.
- A review of 300 studies (2022) found that only 38% described how the checklist was actually completed, and argued that how it is completed explains why it works in some places and not others.

Lesson for software: a check list that exists is not enough. Measure whether each check is really run, with evidence, at its pause point.
