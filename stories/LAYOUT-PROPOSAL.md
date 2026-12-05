# Proposed layout for queued stories

```
stories/
  log.md                          # unchanged: one row per story actually told
  queue/                          # pre-written by the scheduled task, not yet told
    2026-12-05-ai-navier-stokes.md
  told/                           # moved here (git mv) after the drive
    2026-12-05-ai-navier-stokes.md
  sessions/                       # what happened while listening, one file per drive
    2026-12-06-ai-navier-stokes.md
```

- **File name:** `YYYY-MM-DD-<topic>-<short-slug>.md`, dated the day it was researched. Topic is one of `ai`, `ml`, `space`, `biology`, `animals`, `surprise`.
- **Story file:** front matter (`id`, `topic`, `status`, `trust`, `primary_link`), then: what I found, chapters, 2-line recap, rabbit holes, sources, research notes (not read aloud).
- **Queue size:** the scheduled task keeps about 3 stories waiting, at most one per topic, and skips anything already in `log.md` or `queue/`.
- **Freshness:** before telling a queued story older than about 2 weeks, re-check the "things to recheck" line in its research notes.
- **After a drive (one PR per session):** move the story `queue/ -> told/`, add the row to `log.md`, and add `sessions/<date>-<slug>.md` with each interruption (question, short answer, how the story changed afterward).
