# Bookworm Context Audit: `bookworm_prd_v1_3.md` vs `AGENTS.md`

**Date:** 17 December 2026 | **Role:** Senior Context Engineer

---

## 1. Ownership Table

| Topic | Owner | Where it appears in PRD | Where it appears in AGENTS.md | Status |
|---|---|---|---|---|
| Product identity, tracks, session flow & locked decisions | `PRD` | §1.1, §1.2, §3.1, §3.4 | Layer 1 (Project summary), Layer 4 (Scope Boundaries) | Repeated |
| Age gate (18+ adult-only alpha, under-18 block, no guardian flow in Build v1) | `PRD` | §1.1, §1.2, §1.5, §2.1, §2.2, §3.1, §3.2 (F1, F20), §3.4, §4.1, §5.2, §5.3, §5.4, §5.5 | Layer 1 (Project summary), Layer 3 (Security & secrets), Layer 4 (Scope Boundaries) | Repeated / Conflict |
| AI provider (Gemini single provider, spike pass criteria & fallbacks) | `PRD` | §1.2, §3.1, §3.2 (F22), §4.2, §4.4, §5.2, §5.4 | Layer 1 (Project summary), Layer 2 (Tech stack) | Repeated |
| Deferred items (guardian consent F20, salary funding Q1, state-licensed sources Q13) | `PRD` | §1.2, §2.1, §2.2, §3.1, §3.2 (F11, F20), §3.4, §5.2, §5.3, §5.4, §5.5 | Layer 1 (Project summary), Layer 2 (Folder structure), Layer 4 (Scope Boundaries) | Repeated |
| KPIs, mastery gain, budgets, roadmap phases & edge cases | `PRD` | §1.4, §4.1, §5.1–5.5 | — | OK |
| AI behavior rules (R1–R24) & quality/safety gates (F12, F14, F23) | `PRD` | §3.2 (F12, F14, F23), §3.3, §4.4 | — | OK |
| Rule 1 test lines (vendor ID, breach hook, under-18 block, timeout/retry/idempotency, contract SLA) | `PRD` | §4.1, §4.4, §4.5, Reliability Check | Layer 3 (Security & secrets), Layer 5 (Definition of Done) | Repeated |
| Env vars & config contract (`AGE_GATE_*`, `GEMINI_*`, `RETRY_*`, `APPROVED_VENDOR_IDS`, etc.) | `PRD` | §4.2 | Layer 3 (Security & secrets), Layer 4 (Ask permission first) | Repeated |
| Context map & reading order | `AGENTS.md` | §4.3 | Layer 1 (Context Map) | OK |
| Tech stack, versions, installations & CLI commands | `AGENTS.md` | §4.2 (starting choices) | Layer 2 (Tech Stack, Commands) | Missing (unsettled) |
| Repository folder structure | `AGENTS.md` | — | Layer 2 (Folder Structure) | OK |
| Coding conventions & TypeScript/schema/module rules | `AGENTS.md` | — | Layer 3 (Coding Conventions) | OK |
| Secrets/credential protection & git/permission gates | `AGENTS.md` | §4.1 (partial security) | Layer 3 (Security & secrets), Layer 4 (Mandatory Verification Gates) | OK (minor overlap) |
| Agent workflow, single-slice execution, verification loop & self-update | `AGENTS.md` | — | Layer 5 | OK |

---

## 2. Findings Audit (Conflicts, Duplications, Gaps, and Bloat)

### Conflicts
1. **Filename mismatch:** `AGENTS.md` Layer 1 referenced `Bookworm-PRD-v1.3.md` instead of `bookworm_prd_v1_3.md`.
2. **Under-16 vs. Under-18 scope contradiction:** `AGENTS.md` Layer 4 listed `under-16 access` as out of scope, contradicting `bookworm_prd_v1_3.md` §1.2 which blocks **all under-18 sign-ups (including ages 16–17)** for Build v1.
3. **Build v1 vs. Phase 1/2/MVP framing drift:** Clarified across `bookworm_prd_v1_3.md` §5.2/§5.5 and `AGENTS.md` pointers.

### Duplications
4. Age gate, vendor ID, and breach response requirements were restated in `AGENTS.md` Layer 3 instead of pointing to `bookworm_prd_v1_3.md` §3.2 F1 and §4.1.
5. Deferred feature lists were repeated across `AGENTS.md` Layers 1, 2, and 4.
6. Environment variable names were repeated in `AGENTS.md` Layer 3 instead of pointing to `bookworm_prd_v1_3.md` §4.2.

### Gaps
7. All runtime stack versions, SDKs, and CLI commands remain `[UNCONFIRMED - ASK USER]` in `AGENTS.md` Layer 2.
8. Missing explicit stop/ask rule when a required command is `[UNCONFIRMED - ASK USER]` (resolved in `AGENTS.md` Layer 4 & Layer 5).

### Bloat & Structural Noise
9. Inline code formatting inside Markdown table cells in `AGENTS.md` Layer 1.
10. Verbose prior-version changelog prose in `bookworm_prd_v1_3.md` §1.6 (compacted).

---

## 3. Risk-Ranked Fix Plan

| Rank | Finding | Target File | Exact Change |
|---|---|---|---|
| **Critical** | #2 — Under-16 vs. Under-18 contradiction | `AGENTS.md` | Replace `under-16 access` with `any user under 18 (including ages 16–17)` and point to `bookworm_prd_v1_3.md` §1.2, §3.2 F1/F20, §4.1. |
| **High** | #1 — Filename mismatch | `AGENTS.md` | Standardise all references to `bookworm_prd_v1_3.md`. |
| **High** | #3 — Build v1 vs. Phase 1/2/MVP framing | `bookworm_prd_v1_3.md` & `AGENTS.md` | Point `AGENTS.md` to §5.2 and §5.5. |
| **High** | #7 & #8 — Unconfirmed commands stalling verification loop | `AGENTS.md` | Keep `[UNCONFIRMED - ASK USER]` tags and add explicit ask-first rule before running guessed commands. |
| **Medium** | #4 — Duplicated Rule 1 requirements | `AGENTS.md` | Replace restated requirements in Layer 3 with pointers to `bookworm_prd_v1_3.md` §3.2, §4.1, §4.2, §4.4, §4.5. |
| **Medium** | #5 & #6 — Duplicated scope & env vars | `AGENTS.md` | Point scope and env config strictly to `bookworm_prd_v1_3.md`. |
| **Low** | #9 & #10 — Table noise & changelog bloat | `bookworm_prd_v1_3.md` & `AGENTS.md` | Clean formatting and compact §1.6 historical changelog. |

---

## 4. Short Change Log

- **`AGENTS.md`:** Fixed filename references to `bookworm_prd_v1_3.md`, replaced `under-16 access` with `all users under 18 (including 16–17)`, stripped duplicated product/security requirements and env var lists into concise section-ID pointers, added ask-first handling for `[UNCONFIRMED - ASK USER]` commands, and kept the file strictly under 150 lines.
- **`bookworm_prd_v1_3.md`:** Preserved all approved v1.3 decisions, Build v1 (18+ adult-only alpha), Gemini single-provider spike/fallback rules, deferred items, and Rule 1 test lines while compacting historical changelog text in §1.6.
- **Outcome:** One conflict-free source of truth where `bookworm_prd_v1_3.md` owns *what* and *why*, and `AGENTS.md` owns *how to behave while building*.