---
name: bookworm-access-privacy
description: Use When building or changing the 18+ age gate, date-of-birth screen, age_verified_18_plus flag, retry cooldown after a rejection, sign-up and consent, under-18 blocking, vendor allowlist checks, breach/incident handling, logging and analytics rules, PII redaction, account suspension, deletion and export, or the reviewer console (F11). Keywords - age gate, UNDER_18, cooldown, vendor-guard, INVALID_VENDOR_ID, reportSecurityIncident, redaction, deletion, export, reviewer console, 2FA. Paths - src/modules/access-gate/, src/modules/vendor-guard/, src/modules/security-incident/, src/modules/reviewer-console/ (Proposed), src/config/deferred-scope.ts.
---

Load When: a task touches age eligibility, sign-up order, consent, vendor ID checks, incident handling, deletion or export, the reviewer console, or what may be written to logs and analytics.
Skip When: the task only changes scoring, parsing, offline sync, or UI styling, and writes no logs or identity data.

## Purpose
Enforce age, privacy, vendor-trust, logging and reviewer-console rules in server code and config. The rule text is in the PRD. This skill is the build procedure.

## Steps
1. Read PRD F1, F11 and F16, §4.1 (the three privacy test lines), Screen 1, Screen 24, E19, E25.
2. Read age settings only from the `AGE_GATE_*` keys (§4.2). Never write a literal age in code.
3. Check config at startup. Stop with an error (fail closed means: refuse when unsure) if min age is not 18, strict mode is off, or the guardian flag is on. Build no guardian path.
4. Work out age on the server. A client check is only for the user's comfort.
5. Order the flow: date of birth, email, consent. No account, upload, session, token or AI call may exist before age and consent are recorded.
6. Blocked user: save nothing (no DOB, no account, no consent row). Send only the redacted `UNDER_18` event through one audit writer. Wording of the notice: bookworm-ai-quality step 10.
7. Adult user: never store the date of birth. After the check, keep only `age_verified_18_plus: true` and a timestamp.
8. Retry after a rejection: keep short-lived server-side state (a cooldown or rate limit), never client state alone. It expires by itself, uses a hashed client identifier only, is never logged, and creates no account or consent record. Q21 is closed: `AGE_GATE_RETRY_COOLDOWN_SECONDS=900`, identifier is a salted hash of the IP address (Proposed values; confirm at the age-gate slice).
9. Logging rule (this skill owns it): log IDs, task names, durations, counts and error codes only. Never log images, audio, transcripts, free text, prompts, model output, emails or tokens. Other skills point here.
10. Vendor guard: every outbound call passes it first. It checks the ID against the allowlist before any I/O or DB write, then returns the §4.5 error with `INVALID_VENDOR_ID`. One bad ID writes nothing. Repeated bad IDs or a suspected key leak go to step 11. Q22 is closed: `SECURITY_VENDOR_REJECT_THRESHOLD=5` inside a 10-minute window, counted in process memory so the zero-mutation rule holds (Proposed values; confirm at the vendor-guard slice).
11. `src/modules/security-incident/` exports `reportSecurityIncident()`: write the redacted entry, then revoke the affected account's sessions and tokens (when an account exists). A failed log write must not stop revocation. Call it from: access-gate (tampered age gate or unauthorized access), vendor-guard (suspected compromise or repeated bad IDs), and auth, session, storage and upload code (token or session compromise, data exposure, malware or integrity breach).
12. Privacy controls (F16): delete one submission or the account, and export, within the PRD limits. E25 (adult later found under 18): suspend processing, then delete study data under the written policy.
13. Keep deferred items only as inert placeholders in `src/config/deferred-scope.ts` (owner-confirmed path).
14. Add rate limiting to the auth and upload boundaries (§4.1). Keep the age-retry cooldown separate from step 8. Limits are (Proposed): 5 email-code requests per hour per email/IP; 30 uploads per hour per account.
15. Reviewer console (F11, owner decision O-01): reviewer accounts require 2FA (F11 test: 10 of 10). The console supports approve, revert within 5 minutes, and records licence/source metadata. In Build v1 the source loader is the generic content interface for Circuit Theory and Thermodynamics; state-licensed textbook sources stay deferred and must not be claimed. Console path is `src/modules/reviewer-console/` (Proposed).

## Done Checklist
- [ ] Integration test: upload, AI call and session start are each rejected before eligibility and consent.
- [ ] Blocked-age tests: 20 different ages and dates (including 15, 16 and 17); each leaves zero accounts, zero consent rows and only the `UNDER_18` bucket event.
- [ ] Adult sign-up tests: 10 of 10 records have the flag and timestamp and no DOB field.
- [ ] Retry tests: 10 of 10 second attempts inside the cooldown are refused with no client state; the cooldown record holds no account, consent row, raw identifier or log entry.
- [ ] Startup test: each bad `AGE_GATE_*` value stops the app.
- [ ] Vendor tests: 10 different invalid IDs each leave a DB snapshot identical and do not fire the incident hook.
- [ ] Incident tests: 10 tests, at least one per call site in step 11; no tokens, emails or payloads in the output; revocation still runs if logging throws.
- [ ] Sentinel test: a marker string in an upload, prompt and answer never appears in logs or analytics.
- [ ] Deletion and export: ≤ 3 taps, active deletion ≤ 7 days, backup ≤ 35 days, export ≤ 7 days.
- [ ] Backup restore rehearsal passes.
- [ ] Reviewer console: 2FA enforced in 10 of 10 tests; revert succeeds within 5 minutes; licence/source metadata is recorded.
- [ ] Generic content interface loads placeholder/seed concepts for Circuit Theory and Thermodynamics without claiming state licensure.

## Example
Vitest style (helper names are illustrative):
```ts
it("blocks under-18", async () => {
  const res = await submitDob("2010-03-01");
  expect(res.ok).toBe(false);
  expect(await countUsers()).toBe(0);
  expect(auditEvents).toEqual([{ bucket: "UNDER_18" }]); // no dob, ip or email
});
```