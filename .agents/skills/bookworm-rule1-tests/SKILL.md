
---

## 7. `.agents/skills/bookworm-rule1-tests/SKILL.md`

```markdown
---
name: bookworm-rule1-tests
description: Use When the user manually asks to create, run or report the PRD's Rule 1 test lines (vendor identifier, breach response, under-18 block, safety no-escalation, timeout/retry/idempotency, service contract). MANUAL - never load unless the user names this skill. Keywords - Rule 1, test lines, Vitest, contract tests, coverage map, exit code. Paths - tests/, src/contracts/.
---

Load When: MANUAL. Only when the user names this skill, and only when the AGENTS.md command entries have no `[UNCONFIRMED - ASK USER]` left.
Skip When: the user did not name it, or any command is unconfirmed (stop and ask).

## Purpose
Prove with real exit codes that the six Rule 1 behaviours have tests that pass. The routine lint, typecheck and test loop and the report format stay in the AGENTS.md Verification section (added under owner decision O-07).

## Steps
0. Open AGENTS.md. Read the Commands and Verification sections. The test runner is Vitest (owner-confirmed), but the exact script names are still `[UNCONFIRMED - ASK USER]`. Ask the user for every command still unconfirmed. Never guess one. Record the answers under the AGENTS.md Update rule.
1. Read PRD §4.1 (three privacy test lines), §4.2 (safety no-escalation), §4.4 (timeout and retry), §4.5 (contract guarantees).
2. Make a coverage map in the slice plan: each of the six lines to a test file under `tests/` (use the confirmed layout; ask if none) and an owning module.
3. Write each missing test from the PRD wording. When the PRD says "N of N tests", write N different cases (different bad vendor IDs, different ages and dates). Do not loop one case N times. For the breach line, write 10 tests with at least one case per call site in bookworm-access-privacy step 11. For the vendor line, use Q22 (closed): 5 repeated rejected IDs in 10 minutes fire the hook; a single ID does not.
4. Use stubs for Gemini and storage. No real keys, no network, no secrets in tests.
5. Run the confirmed lint, typecheck and test commands and the six Rule 1 tests. Note each command and its exit code.
6. Fix failures and rerun everything until every exit code is 0. Never weaken or skip a test.
7. Report in the AGENTS.md Verification format and add the coverage map.

## Done Checklist
- [ ] Every command is confirmed in AGENTS.md.
- [ ] Each Rule 1 line maps to a named test with the PRD's number of distinct cases.
- [ ] The breach line has 10 tests with at least one per call site.
- [ ] The safety line has 10 tests: exactly one upstream call, no fallback model.
- [ ] Contract test checks schema, error shape and latency below `CONTRACT_MAX_LATENCY_MS`.
- [ ] Every reported exit code is 0.
- [ ] No test needs a real key or the network.
- [ ] The report lists the failures found and fixed.

## Example
```text
Vendor line     -> <test file> -> 10 distinct cases -> exit 0
Under-18 line   -> <test file> -> 20 distinct cases -> exit 0
Breach line     -> <test file> -> 10 cases, one per call site -> exit 0
Safety line     -> <test file> -> 10 cases -> exit 0
Timeout line    -> <test file> -> 2 attempts, shared deadline -> exit 0
Contract line   -> <test file> -> schema, error shape, latency -> exit 0