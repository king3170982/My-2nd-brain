---
description: Log every edit decision for a finished video and flag candidate rules
argument-hint: <video title or slug>
---

A video was just finished: $ARGUMENTS

1. Create `decisions/YYYY-MM-DD-<slug>.md` from `decisions/_template.md`. Fill it from this
   conversation and any edit project files. Ask me only for what you genuinely can't find
   (mainly: where the raw footage and export live, and anything I overrode that you missed).
2. Be specific in **Decisions** and **My overrides**: timestamps, values, my words.
3. Add any new B-roll used to `broll/index.md` and fill its "Used in" column.
4. Read all other logs in `decisions/`. For each pattern now seen in 2+ logs that isn't
   already in `style/rules.md` or rejected in `style/candidates.md`, add a candidate to
   `style/candidates.md` with evidence.
5. If this video broke an approved rule that was also broken in an earlier log, propose
   revising or retiring that rule as a candidate.
6. Do not touch `style/rules.md`. End by listing new candidates and asking if I want to
   review them now.
