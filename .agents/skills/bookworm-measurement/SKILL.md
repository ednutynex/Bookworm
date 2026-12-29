
---

## 2. `.agents/skills/bookworm-measurement/SKILL.md` (new, O-02)

```markdown
---
name: bookworm-measurement
description: Use When building or changing the daily KPI export, KPI definitions, analytics event schemas, AI cost reconciliation, failure-rate alerts, or the Screen 25 export screen. Keywords - KPI, weekly active learner, WAL, retention, mastery gain, coverage rate, analytics, cost reconciliation, alert, F15, Screen 25. Paths - src/modules/measurement/ (Proposed), tests/ (Proposed).
---

Load When: a task touches F15, the KPI definitions in PRD §1.4, the daily export, cost reconciliation, or alerting.
Skip When: the task only emits a single event for another feature, or only changes student-facing text.

## Purpose
Own F15: one daily KPI export, cost reconciliation within 5%, and a failure alert within 10 minutes. Analysts read numbers, never student content.

## Steps
1. Read PRD F15, §1.4 (KPI definitions, starting point, target, window, data source), §4.1 (cost limits), Screen 25.
2. KPI definitions live in one file and follow §1.4 exactly. A session is consumed when a mastery-check score is delivered. WAL is a rolling 7-day window. Coverage rate is the share of in-course submissions matched to an approved concept. Do not redefine them in code comments or queries.
3. Analytics and log events carry IDs, task names, durations, counts and error codes only. The logging rule lives in bookworm-access-privacy step 9; point to it.
4. Build the daily export (Screen 25): KPI, coverage and cost figures. One row per day. Ask the owner where it is stored and who reads it.
5. Cost reconciliation: compare recorded per-call token cost against the daily ledger. Fail the export if the gap is over 5%.
6. Alert rule: a failure rate over 5% across 15 minutes raises an alert within 10 minutes. The alert carries counts and codes only.
7. Coverage rate tracking: a weekly unmatched-topic list drives new concepts (PRD §5.1, risk row "Uploads match too few approved concepts").
8. Sentinal test: a marker string planted in an upload, prompt and answer never appears in any export, log or alert.

## Done Checklist
- [ ] Test: each §1.4 KPI is computed from the event log and matches the definition.
- [ ] Test: the daily export contains no image, audio, transcript, free text, prompt, model output, email or token.
- [ ] Test: cost reconciliation fails the export when the gap is over 5%.
- [ ] Test: a simulated 6% failure rate over 15 minutes raises an alert within 10 minutes.
- [ ] Sentinel test passes.
- [ ] Screen 25 export downloads and matches the daily figures.

## Example
```ts
// daily export row: counts and durations only
{ date: "2026-12-17", wal: 62, sessionsScored: 140, coverageRate: 0.64, costNgn: 18240 }