# AGENTS.md — Bookworm Coding Agent Rules

## Layer 1: Project Summary & Context Map

### Project Summary
- Build scope, locked decisions, and deferred items are owned by `docs/bookworm_prd_v1_4.md` (§1.1–1.2, §3.1, §4.2, §5.2–5.5).
- Age-gate source of truth: `docs/bookworm_prd_v1_4.md` (100L–500L, adult DOB discarded → `age_verified_18_plus: true` + timestamp) supersedes `docs/audit/fix-log.md.md`.

### Context Map
| File | Read When |
|---|---|
| `docs/bookworm_prd_v1_4.md` | Before planning any slice, changing scope, or writing tests (§1.2, §3.2, §4.1–4.5, §5.2–5.5). |
| `docs/bookworm_prd_v1_4.md` §4.1–4.5 | Before changing config/env keys, age/vendor/breach/retry/contract logic, or their Rule 1 tests. |
| `docs/bookworm_prd_v1_4.md` §5.4–5.5 | Before touching a slice gated by Q20–Q24 or checking deferred scope. |
| `AGENTS.md` | At the start of every task and whenever confirmed stack/command values or paths are added. |

---

## Layer 2: Tech Stack, Commands & Folder Structure

### Tech Stack, Versions & Installations
- Stack (Q24 confirmed): React + Vite PWA (`src/client/`) paired with a Node/TypeScript backend (`node v26.13.0`), package manager `pnpm@12.31.0`.
- Exact pinned tools (`docs/bookworm_prd_v1_4.md` §4.2): `zod@4.6.7`, `vitest@5.1.2`, `date-fns@4.4.0` (fixed UTC+1 / WAT, no external time-zone add-on), ClamAV (malware scanning; mocked behind interface until live daemon is wired).
- Confirmed defaults: Q21 `AGE_GATE_RETRY_COOLDOWN_SECONDS=900` (salted IP hash); Q22 `SECURITY_VENDOR_REJECT_THRESHOLD=5` (10-min window, in-memory).
- Build v1 uses interface-backed mocks/stubs for Gemini, PostgreSQL/vector search, object storage, email OTP, and ClamAV until live credentials/infra are connected.

### Commands
- Install: `pnpm install`
- Dev: `pnpm run dev`
- Lint: `pnpm run lint`
- Typecheck: `pnpm run typecheck`
- Unit / integration / contract tests: `pnpm test`
- Build: `pnpm run build`

### Folder Structure
- `src/client/` — installable React + Vite PWA frontend (confirmed).
- `src/config/env.ts` — Zod-validated §4.2 environment config contract.
- `src/config/deferred-scope.ts` — inert non-blocking placeholders (§5.2, §5.4–5.5).
- `src/contracts/` — Zod schemas, error/SLA contracts, and `messages.ts` student-message copy file (confirmed) (§4.5).
- `src/modules/access-gate/` — age-gate enforcement, `age_verified_18_plus` flag, and retry cooldown (§3.2 F1, §4.1).
- `src/modules/vendor-guard/` — vendor allowlist check (§4.1, §3.2 F22).
- `src/modules/security-incident/` — `reportSecurityIncident()` logging & revocation hook (§4.1, §4.2).
- `src/modules/session-orchestrator/` — pipeline, deadlines, retries, idempotency (§4.4).
- `src/modules/session-orchestrator/quality-gate/` — F12 quality gate, after generation and before scoring (§3.2 F12, §4.2, §4.4).
- `src/modules/gemini-adapter/` — Gemini integration & fallbacks (§3.2 F22, §4.2).
- `src/modules/content-repo/` — placeholder content interfaces (§3.2 F11, §5.4 Q13).
- `src/modules/reviewer-console/` — F11 reviewer console (confirmed).
- `src/modules/measurement/` — F15 daily KPI export & alerts (confirmed).
- `tests/` — unit, integration, contract, and F23 AI behaviour tests (§3.2 F23, §4.1, §4.4, §4.5).

---

## Layer 3: Coding Conventions & Security

### Coding Conventions
- Require TypeScript `strict: true` and zero implicit `any` in every modified or added `.ts`/`.tsx` file.
- Validate all external inputs, AI responses, and contract boundaries with explicit Zod runtime schemas (`docs/bookworm_prd_v1_4.md` §4.2, §4.5).
- Keep one responsibility per module under `src/modules/*`; explain any function over 60 lines in the slice plan.
- Remove dead code and unused imports before finishing a slice; add no unrequested dependencies.

### Security, Privacy & Domain Pointers
- Never hardcode secrets, API keys, tokens, or `.env` values in code or tests; never expose server/vendor keys to client code (`docs/bookworm_prd_v1_4.md` §4.1).
- Load configuration and environment variables per `docs/bookworm_prd_v1_4.md` §4.2 rather than literal constants.
- Follow `docs/bookworm_prd_v1_4.md` §3.2, §4.1, §4.2, §4.4, and §4.5 for age-gate, vendor-guard, breach-response, retry/idempotency, safety no-escalation, and contract behavior.
- What may be logged: see skill `bookworm-access-privacy` step 9.
- Wording of student-facing text: see skill `bookworm-ai-quality` step 10.
- KPI definitions: see skill `bookworm-measurement` step 2.

---

## Layer 4: Boundaries & Hard Gates

### Boundaries
- Follow `docs/bookworm_prd_v1_4.md` §1.2, §3.1, §4.2, and §5.2–5.5; block all users under 18 (including 16–17) in Build v1, discard adult DOB after verification (store `age_verified_18_plus: true` + timestamp only), and keep deferred items out of scope.

### Always Run Tests Before Saying "Done"
- Run lint, typecheck, and relevant unit/integration/contract tests; include exact commands and `0` exit codes in the final report. Never weaken or skip a test.

### Ask Permission First
- Stop and ask the user before deleting files/directories, running DB schema changes/migrations on shared/production environments, altering locked PRD decisions (`docs/bookworm_prd_v1_4.md` §1.2), or editing `.env`/deploy config.

### Never Push Secret Keys
- Check staged changes (`git diff --cached`) before any commit or push; abort immediately if secrets, keys, tokens, or `.env` files are present.

### Never Build Anything Outside the PRD
- Do not add unrequested features, abstractions, or refactors not tied to a section ID in `docs/bookworm_prd_v1_4.md`.

---

## Layer 5: Agent Workflow, Definition of Done & Self-Update

### Workflow
1. Read `docs/bookworm_prd_v1_4.md` sections mapped to the task and inspect relevant files.
2. State a numbered plan with PRD section/test IDs before editing code.
3. Build one small slice at a time.

### Build One Small Piece at a Time, Then Report
- Complete one module or contract slice per cycle and report status before starting the next.

### Definition of Done (Verification Loop)
Repeat until exit code `0` on all checks:
1. Apply the single planned slice.
2. Run `pnpm run lint`, `pnpm run typecheck`, `pnpm test`, and `pnpm run build` (including Rule 1 tests in `docs/bookworm_prd_v1_4.md` §4.1, §4.4, §4.5 when affected).
3. Fix any failure and re-run step 2.
4. Verify zero secrets and zero out-of-scope edits in diff.

### Reporting & Self-Update
- Every report must list: files changed, PRD IDs covered, commands run with exit codes, and open questions/risks.
- Update `AGENTS.md` (keeping pointers only and under 150 lines) whenever the user confirms `[UNCONFIRMED - ASK USER]` items or Proposed paths. Never fill an Open question with a guess.

---

## Skill Triggers
Skills are in `.agents/skills/<name>/SKILL.md`. At the start of each task, load every skill whose trigger matches the task or the files you will touch. Do not load the others. Do not copy skill text into this file.

| Skill | Load when the task mentions or touches | Mode |
|---|---|---|
| `bookworm-access-privacy` | age gate, DOB, age flag, retry cooldown, consent, vendor allowlist, incident or breach, logging or analytics content, redaction, deletion, export, reviewer console or 2FA; `src/modules/access-gate/`, `vendor-guard/`, `security-incident/`, `reviewer-console/`, `src/config/deferred-scope.ts` | Auto |
| `bookworm-ai-calls` | any Gemini call, timeout, retry, AI idempotency key, fallback model, error contract, token cost; `src/modules/gemini-adapter/`, `src/contracts/` | Auto |
| `bookworm-session-flow` | session states, diagnosis, explain-back, attempts, charging a session, submission key, review schedule; `src/modules/session-orchestrator/`, `content-repo/` | Auto |
| `bookworm-ai-quality` | quality gate (`session-orchestrator/quality-gate/`), grounding, injection, integrity guard, safety flows, AI label, wording of any student-facing message, AI behaviour suite files in `tests/` | Auto |
| `bookworm-input-parsing` | capture, upload, compression, malware scan, parse confirmation, masking, out-of-coverage | Auto |
| `bookworm-offline-client` | `src/client/`, PWA, service worker, offline lessons, queue and sync, read-aloud, equation keypad, LaTeX display, screen states | Auto |
| `bookworm-measurement` | KPI export, KPI definitions, analytics event schema, cost reconciliation, failure-rate alerts, Screen 25; `src/modules/measurement/` | Auto |
| `bookworm-rule1-tests` | only when the user names it, and only after all Commands are confirmed | **Manual** |

If a skill says a path, command or setting is unconfirmed, ask the user before going on.
