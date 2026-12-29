
### `.agents/skills/bookworm-ai-calls/SKILL.md`

```markdown
---
name: bookworm-ai-calls
description: Use When writing or changing any Gemini call, model routing, timeouts, retries, idempotency keys on AI calls, Zod response checks, safety or refusal handling, fallback model, static fallback, token and cost metadata, or the normalized error contract. Keywords - Gemini, timeout, retry, idempotency key, Zod, fallback model, RETRY_RECOMMENDED, correlationId, CONTRACT_MAX_LATENCY_MS. Paths - src/modules/gemini-adapter/, src/contracts/ (Proposed).
---

Load When: a feature needs the model to parse, generate or score, or a task changes how calls fail, retry or return errors. (Voice transcription is F8, Should have, off in Build v1 unless its gates pass.)
Skip When: the task never calls the model, or only uses a result that is already validated.

## Purpose
One adapter is the only door to Gemini. Every AI feature gets the same deadline, retry, validation and failure shape.

## Steps
1. Read PRD §4.2, §4.4 (timeout and retry), §4.5, F22.
2. Write one adapter function per task (parse, analogy, score). No other code imports the Gemini SDK.
3. Call vendor-guard first. Use the `gemini-primary` ID and the model keys in §4.2.
4. Use the per-task timeout and retry keys in §4.2. `RETRY_MAX_ATTEMPTS=2` means 2 attempts in total: the first try plus one retry (owner decision). One logical call has one total deadline shared by all attempts. Q23 is open: F6 wants 12 s including one regeneration, but `GEMINI_SCORE_TIMEOUT_MS` is 10 s. Ask before fixing the score deadline.
5. Retry only transient errors (network, rate limit, server error, timeout). Never retry schema, safety or validation failures.
6. The caller gives the idempotency key (format: bookworm-session-flow step 5). The same key runs once and returns the saved result from the caller's submission record (bookworm-session-flow NH1). A regeneration must use a new key.
7. Check every response with a Zod schema, including shape rules: the analogy's three sentences and at most 75 words. Bad output returns the error contract, never raw model text.
8. Safety blocks, policy blocks and refusals never go to the fallback model and are never retried (owner decision). Return a structured flag, keep the session going, consume no session (E30), and hand the case to the safety flow in bookworm-ai-quality.
9. For other schema or quality failures: fallback Gemini model, then cached or static content, then a retry message (wording: bookworm-ai-quality step 9). Put the tier used in the result metadata. If no score is delivered, consume no session.
10. Return failures in the §4.5 error shape with a correlation ID. The adapter knows nothing about sessions or billing.
11. Record token use and cost per call as metadata (F15 cost check). Logging: metadata only (bookworm-access-privacy step 9).
12. Reconcile AI cost to the daily ledger within 5% (F15). Ask the owner which skill owns the daily KPI export and alerts.

## Done Checklist
- [ ] Search or lint test: no Gemini SDK import outside the adapter folder.
- [ ] Stub tests cover success, attempts used up, timeout, safety block, bad schema and bad vendor. Each returns a schema-valid shape.
- [ ] A failing call makes exactly 2 upstream attempts in total.
- [ ] Same key twice: the upstream stub is called once. New key: called again.
- [ ] Fake-timer test: total time stays inside the task deadline; waits grow and stay inside the jitter bounds.
- [ ] A safety block or refusal makes exactly one upstream call in 10 of 10 tests and never touches the fallback model; no session is consumed.
- [ ] Analogy schema test rejects more than 75 words.
- [ ] The sentinel log test from bookworm-access-privacy passes on this path.
- [ ] Cost reconciliation test is within 5%.

## Example
```ts
const r = await adapter.run("analogy", { conceptId, key: `${submissionKey}:analogy:0` });
if (!r.ok) return r; // { ok:false, error:{ code, message, retryable, correlationId } }