
### `.agents/skills/bookworm-session-flow/SKILL.md`

```markdown
---
name: bookworm-session-flow
description: Use When implementing or changing the study session loop - states and transitions, pipeline step order, diagnostic items, prerequisite tree, analogy step, explain-back attempts, pass and fail rules, session consumption, submission keys, review scheduling, free-plan allowance, or stage timing events. Keywords - session, state machine, diagnosis, explain-back, attempts, Revisit, post-check, delayed check, session consumed, submission key, free plan, race condition, double charge, duplicate submission, network drop, lost response. Paths - src/modules/session-orchestrator/, src/modules/content-repo/, src/contracts/ (Proposed).
---

Load When: a task changes what happens between "start session" and "review scheduled", or decides who is charged a session, or a submission can arrive twice, late, concurrently or after a dropped connection.
Skip When: the task is only about how one AI call is made, how an image is parsed, or offline storage.

## Purpose
Own the core loop as a testable state machine. A session is charged once, and only when the first score is delivered. Charging stays correct when two requests arrive at the same moment or a response is lost (Non-happy path rules).

## Steps
1. Read PRD §1.4 definitions, F4, F5, F6, F9, F13 (Free plan only), §3.4 core flow, §4.4, E7-E10, E12, E14, E29, E30, Journeys A-C.
2. Write the allowed states and transitions as one table in code. Take them from the §3.4 core flow and invent none. Reject any other transition.
3. Follow the §4.4 order. The age-class gate is first. Nothing is generated before the parse is confirmed. The quality gate is pipeline step 10 and lives in `src/modules/session-orchestrator/quality-gate/` (rules: bookworm-ai-quality). Note: the PRD says "12-step" but lists 13 items; ask the owner to fix the count.
4. Reach the model only through the adapter (bookworm-ai-calls). A failed call or a safety refusal means no state change and no charge (E30).
5. Submission key: one per submission, made by the client when the student submits (bookworm-offline-client step 6). Session charging uses it. AI calls use `<key>:<task>:<generation number>`.
6. When a session starts, check the free allowance. If none is left, show the status and hold queued work (E14). This check is advice only (NH3).
7. Charge one session only on the first delivered mastery-check score, in one atomic write guarded by the key. The database enforces it (NH1-NH7).
8. Pass mark, attempt limit and misconception cap come from F6. Keep them as named constants in one file. Ask before adding config keys. Empty, off-topic or copied answers do not use an attempt (E10). Answers copying 80%+ of the analogy receive no pass. Valid method absent from the matrix: mark "Needs review"; no penalty (E7). Keyword list with no reasoning: no credit for unconnected terms (E8). Correct definition plus a critical misconception: cap at 69 and name the misconception (E9).
9. After the last failed attempt, set `revisit`, schedule review for the next day, and award no pass (Journey B).
10. Prerequisite tree: follow the depth rule in F5. Check for cycles when content loads, and fail the load if one is found.
11. Schedule reviews and the delayed check per F9. Reviews cost no session and no generation.
12. Free-plan reset: 00:00 WAT on the 1st, with date-fns. WAT is UTC+1 with no daylight saving. date-fns may need a time-zone add-on: ask before adding a package. Build no Premium or payment code (Phase 2).
13. Record client stage timestamps. Events carry IDs and durations only (bookworm-access-privacy step 9). Add timing tests: F4 first sentence ≤ 5 s and full analogy ≤ 10 s (p95); F5 diagnostic items ≤ 3 s and prerequisite tree ≤ 3 s (p95); F6 score ≤ 12 s (p95) including one regeneration (Q23 open; ask first).
14. A corrected concept matrix keeps old scores tied to their version (E29). Notify affected students and offer a free retry.
15. Before changing charging, keys, retries or the order of score delivery, read the Non-happy path rules below and add the matching tests to the Done Checklist.

## Non-happy path rules
The database enforces these. A check followed by a separate write is a race and is not allowed (step 7). Error codes below are Proposed names in the §4.5 shape. Ask before adding config keys.

NH1. One key, one submission row. `submissions` is UNIQUE on `(user_id, submission_key)`. A request first inserts its intent row (`status = in_progress`, `payload_hash`, `lease_until`) and commits. If the insert hits the unique key, the request is a duplicate: it makes no model call and no charge. It returns the saved result when `status = done`, or a retryable `SUBMISSION_IN_PROGRESS` with `retryAfterMs` while the first request still runs. Two requests with the same key at the same moment produce one model call and one charge. A failed or timed-out call releases the intent, so a retry with the same key starts again (step 4; bookworm-ai-calls step 4).
NH2. One charge per session, committed with the result. In one transaction: save the validated score, insert the charge ledger row `session_charges (session_id UNIQUE, submission_key UNIQUE, user_id, period, created_at)`, and, only when that row is new, decrement the allowance with a conditional write: `UPDATE allowance SET remaining = remaining - 1 WHERE user_id = ? AND period = ? AND remaining > 0`. A ledger conflict means the session was already charged (attempt 2 or 3, or a racing duplicate): commit the result and charge nothing. A conditional write that changes 0 rows means no allowance is left: roll back the result, deliver no score, and hold the item with the "Waiting: no sessions left this month" label (E14).
NH3. The start-of-session check (step 6) is advice only. The conditional charge at delivery (NH2) is the authority. Two sessions that pass the start check with one session left produce one charge; the loser is held per NH2.
NH4. Lost response. The result and the charge commit together (NH2), so a client that loses the response after the commit retries with the same key and receives the saved result: no new model call, no new charge. The client keeps the item queued until it receives the saved result, not until it sends the request (bookworm-offline-client step 7).
NH5. Stuck in-flight. A retry with the same key may take over an `in_progress` row whose `lease_until` has passed (the scoring deadline plus a margin; a named constant, ask before adding a config key). The takeover is one conditional update, so only one retry wins. It keeps the same key and the same AI key `<key>:score:<generation>` (bookworm-ai-calls step 6), so the adapter still runs the call once.
NH6. Same key with a different answer is refused (`SUBMISSION_KEY_CONFLICT`, no charge, saved result unchanged). A new attempt, or an edited answer, gets a new submission key.
NH7. Month boundary: `period` is the WAT month at the moment of the atomic charge, not at session start. A charge that lands at 00:00 WAT on the 1st uses the new period.
NH8. Payments are Phase 2 and no payment code is built in Build v1 (step 12). When Premium arrives, the payment webhook is a signal only. The grant reuses this ledger rule, so a duplicate or late webhook grants once, and a webhook that never arrives is resolved by verifying with the provider before granting (E27, E28).

## Done Checklist
- [ ] Test: every transition not in the table is rejected.
- [ ] Test: the same key sent twice charges once.
- [ ] Test: attempt 1 charges; attempts 2 and 3 do not.
- [ ] Test: adapter error, timeout, out-of-coverage input and safety refusal each leave the session count unchanged.
- [ ] Test: a network drop during scoring keeps the answer and gives exactly one result.
- [ ] Test: cyclic prerequisite data is rejected at load.
- [ ] Test: no allowance left holds the item and starts nothing.
- [ ] Test: the monthly reset fires at 00:00 WAT on the 1st.
- [ ] Test (race): two requests with the same key fired at the same moment make one model call and one charge; the second gets the saved result or `SUBMISSION_IN_PROGRESS`.
- [ ] Test (race): two different keys for the same session fired at the same moment charge once.
- [ ] Test (race): two sessions started with one session left charge once; the loser delivers no score and is held.
- [ ] Test (lost response): drop the connection after the charge commits and retry the same key; the saved result comes back with one charge and one model call.
- [ ] Test (stuck in-flight): a retry takes over an expired `in_progress` row once and makes one upstream call.
- [ ] Test: same key with a different answer is refused and charges nothing.
- [ ] Test: a charge landing just after 00:00 WAT on the 1st uses the new period.
- [ ] Test: 80%+ analogy copy receives no pass.
- [ ] Test: E7, E8 and E9 cases behave as stated.
- [ ] Test: E29 corrected matrix notifies students and offers a free retry.
- [ ] Timing tests: F4 ≤ 5 s / ≤ 10 s; F5 ≤ 3 s / ≤ 3 s; F6 ≤ 12 s (p95) with Q23 confirmed.

## Example
Pseudo-code:
```ts
// Server: the database decides who wins a race; no check-then-act.
const intent = await db.submissions.insertIfAbsent({ userId, key, payloadHash }); // UNIQUE (user_id, submission_key)
if (!intent) return duplicateOutcome(userId, key); // saved result, or SUBMISSION_IN_PROGRESS

const scored = await adapter.run("score", { key: `${key}:score:0` }); // bookworm-ai-calls
if (!scored.ok) { await db.submissions.release(key); return scored; } // no charge; client retries the same key

return db.transaction(async (tx) => {
  await tx.submissions.complete(key, scored.value);                       // validated score only
  const first = await tx.sessionCharges.insertIfAbsent({ sessionId, submissionKey: key, userId, period: watPeriod(now()) }); // UNIQUE (session_id)
  if (first && !(await tx.allowance.tryConsume(userId, period))) {        // UPDATE ... WHERE remaining > 0
    throw new HoldItem(key);                                              // roll back: no score delivered, no charge (E14)
  }
  return scored.value;
});