
---

## 9. `skill-triggers.md` (K-01 path fix + new row)

```markdown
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