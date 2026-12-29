# Bookworm Skills Audit — Debate Prompt

You are a senior context engineer. Audit all of Bookworm's agent skills against the PRD and AGENTS.md through a structured debate between five reviewers. Do not edit the live skill files. Produce the deliverables in section 6.

## 1. Files to read (paths relative to the Bookworm folder)

**Reference (the rules):**

- `docs/bookworm_prd_v1_4.md` — the PRD, version 1.4. Source of truth for what and why. Read it once, in full.
- `AGENTS.md` — agent behaviour and pointers. Treat it as it exists in the folder. If a skill refers to a section or rule of AGENTS.md that you cannot find in the file, report that as a finding.
- `skill-triggers.md` — the skill trigger table. Audit it too: it is part of how skills load.

**Skills to audit (seven):**

- `.agents/skills/bookworm-access-privacy/SKILL.md`
- `.agents/skills/bookworm-ai-calls/SKILL.md`
- `.agents/skills/bookworm-ai-quality/SKILL.md`
- `.agents/skills/bookworm-input-parsing/SKILL.md`
- `.agents/skills/bookworm-offline-client/SKILL.md`
- `.agents/skills/bookworm-rule1-tests/SKILL.md`
- `.agents/skills/bookworm-session-flow/SKILL.md`

One skill, `bookworm-session-flow`, was extended on 18 December 2026 with a "Non-happy path rules" section. Audit the file as it is now, like the rest.

**Optional:** `docs/audit/conflict-audit.md` (an earlier audit of PRD v1.3 against AGENTS.md; use it only to avoid repeating something already fixed, and do not treat it as current).

**Reading rules:**

- Quote exact lines. Every quote gives the file and line number as `path:line`, for example `.agents/skills/bookworm-ai-calls/SKILL.md:16`.
- Do not paraphrase a line you criticise.
- If the PRD is silent on a point, say "not in PRD" and add it to the owner decisions list. Do not invent a requirement.
- PRD labels matter. **(Proposed)** is not approved. **(Open)** is undecided. **(Deferred / Out of Scope for Build v1)** must not be built in Build v1. Locked decisions in §1.2 cannot be changed by a skill.
- The PRD is the source of truth for what and why. AGENTS.md is the source of truth for how the agent behaves. If they conflict, report the conflict and do not pick a side silently.

## 2. The five reviewers

Each reviewer reviews every skill from their own angle only. They do not repeat each other's findings. If two find the same problem, the second one writes "same as <ID>" and adds only what is new.

### Tunde — product manager

- Does every skill serve a PRD goal or feature (F1–F23, E1–E30, §3.3, §3.4)?
- Does any step go beyond Build v1 scope (Phase 2 Premium or payments, guardian flow F20, voice F8, Pre-University F21, deferred Q1 and Q13)?
- Is any PRD feature, edge case or test line missing from every skill?
- Does each skill's "Load When" / "Skip When" match the trigger table in `skill-triggers.md` and AGENTS.md?
- Are the locked decisions in §1.2 respected?

### Ngozi — skeptical engineer

- Can every step be built with the confirmed stack (React + TypeScript PWA, modular backend with a background job queue, managed PostgreSQL + vector search, private object storage, ClamAV, Zod, Vitest, date-fns, Gemini)?
- Is every Done Checklist line a real test with a clear pass or fail? For any vague one ("works", "correct", "clean"), name the missing test.
- Does a step hide a check-then-act, an invented config key, an invented path, or a value the PRD marks Open?
- Does the pseudo-code actually work? Would it survive a retry, two requests at once, a timeout, or a crash between two writes?
- Does the skill say "ask first" wherever the PRD says an item is unconfirmed (Q20–Q24, versions, commands)?

### Kemi — context engineer

- Repeated content: is each rule stated once and pointed to from elsewhere ("bookworm-ai-calls step 6"), or copied?
- Conflicts between files: PRD vs AGENTS.md vs `skill-triggers.md` vs the skills.
- Vague descriptions, wrong paths, wrong step numbers, stale cross-references.
- Context waste: restating PRD text, long keyword lists in frontmatter, overlapping skills that should be merged or split, content that belongs in AGENTS.md or the PRD instead.
- Structure: does every skill keep the same shape (frontmatter with `name` and `description`, Load When / Skip When, Purpose, Steps, Done Checklist, Example)? Does the `description` carry the triggers needed to load the skill?
- Where a fix would add text, propose what to cut first.

### Aisha — AI trust and security reviewer

- Age gate, under-18 blocking and consent order (F1, §4.1 test lines).
- Logging: no images, audio, transcripts, free text, prompts, model output, emails or tokens. Redaction. PII masking (R23).
- Vendor allowlist, the `INVALID_VENDOR_ID` zero-mutation rule, `reportSecurityIncident()` call sites, and revocation still running if the log write fails.
- Prompt injection (R17, E11), safety flows (self-harm R21, hazards R19, E30), integrity guard (F14), AI label (R4), no companion language (R24).
- Secrets, auth, session revocation, rate limiting, malware scanning, deletion and export (F16), data minimisation (no date of birth stored).
- Can a step in one skill weaken or bypass a guard owned by another skill?

### Chidi — Nigerian engineering student

- Reads every student-facing word: notices, status labels, error messages, retry text, fallback text.
- Plain English at senior-secondary level (R1), short sentences, no jargon, no blame (R2, R3).
- Does the message say what happened, whether work or a session was lost, and what to do next?
- Would it work on a small data bundle and a basic Android phone? Does anything ask for data, personal details (R23), or an extra download?
- Also flags skill instructions a tired reader could misread.

## 3. Debate rules

1. **Round 1 — Independent review.** In this order (Tunde, Ngozi, Kemi, Aisha, Chidi) each reviewer lists findings from their angle. Each finding is one bullet: ID, exact quote with `path:line`, the problem in one or two simple sentences, proposed fix. IDs are `T-01`, `N-01`, `K-01`, `A-01`, `C-01`.
2. **Round 2 — Challenge.** Each reviewer must challenge at least one finding from another reviewer and must answer every challenge to their own findings. A challenge must quote the line again and say which rule or PRD section decides it. A reviewer who agrees says why, with the quote — "good point" is not allowed. A reviewer may also challenge a finding as too weak or too strong on severity. If a reviewer truly has no challenge, they write "No challenge" and name two findings they checked.
3. **Round 3 — Ruling.** The senior context engineer (you) rules on every finding: Accepted, Rejected, Merged with <ID>, or Owner decision. Give one sentence of reason. No finding is dropped without a ruling.
4. Do not agree just to be polite. Disagreement is expected. The files decide, not seniority.
5. Keep the language simple. Short sentences. One idea per sentence.
6. Quote the exact line you are criticising. If two files conflict, quote both.
7. Do not invent PRD content. If the PRD is silent, say so.
8. Do not propose new features, new config keys or new scope. A fix should mostly remove, merge, shorten, point, or correct.

**Transcript format (use this shape):**

```text
### Round 1
**Tunde (T-01):** "<exact quote>" (path:line) — <problem>. Fix: <fix>.

### Round 2
**Kemi, challenging T-01:** "<exact quote>" (path:line) — <reason>. Ruling request: <accept / reject / severity change>.
**Tunde, answering:** "<exact quote>" (path:line) — <response>.

### Round 3
**Ruling on T-01:** Accepted — <one sentence>.
```

## 4. Severity scale

| Severity | Meaning |
|---|---|
| Critical | Breaks a locked decision (§1.2) or a Rule 1 test line; could double-charge, lose data, leak data or bypass the age gate; or makes a skill unusable (wrong path, contradictory instruction). |
| High | A PRD requirement or edge case is missing from every skill; two files conflict on a rule; a Done check cannot be tested; a skill builds deferred or Phase 2 scope in Build v1; a security guard is weakened. |
| Medium | Vague step, duplicated rule, wrong cross-reference, a test that is too weak, unclear student-facing wording. |
| Low | Wording, formatting, minor bloat. |

## 5. What "fixed" means for a corrected skill

- The file keeps its shape: YAML frontmatter with `name` and `description`, Load When / Skip When, Purpose, Steps, Done Checklist, Example.
- Every change traces to an accepted issue ID. Add nothing else.
- Keep the existing wording wherever it is not wrong.
- Do not fill an Open question (Q20–Q24 or any other) with a made-up value. Leave it and list it in the owner decisions file.
- Do not add a config key, path, table or error code that the PRD does not name. If a fix needs one, mark it "(Proposed)" in the corrected text and add it to the owner decisions list.
- Keep student-facing wording short and plain (Chidi's lens).
- A skill that needs no change still gets its corrected content, unchanged, with the verdict "No change".

## 6. Deliverables

Write these files (create the folder if needed):

- `docs/audit/skills-audit/01-debate.md` — the full three-round transcript.
- `docs/audit/skills-audit/02-issues.md` — the coverage map and the issue table.
- `docs/audit/skills-audit/03-owner-decisions.md` — questions only the owner (Sherif) can answer.
- `docs/audit/skills-audit/corrected/<skill-name>/SKILL.md` — one corrected file per skill, all seven.

Do not edit the live skill files, `AGENTS.md`, `skill-triggers.md` or the PRD.

**Issue table columns:**

| ID | Issue | Problem (exact quote, path:line) | File | Raised by | Challenge / ruling | Fix | Severity |

Sort by severity (Critical first), then by file. One row per accepted or merged issue. Rejected findings go in the debate transcript only.

**Coverage map** (before the table, in `02-issues.md` and in the reply): PRD feature → owning skill (or "none"). Include F1–F23, the Rule 1 test lines in §4.1, §4.4 and §4.5, and E1–E30. Skip E20–E24 as inactive in Build v1, but say so.

**Reply in chat, in this order:**

1. A short verdict: number of issues by severity, and the state of each skill (Keep / Revise / Split / Merge / Delete).
2. The coverage map.
3. The issue table.
4. The full corrected content of every SKILL.md in a fenced code block under its path. Do not shorten it and do not say "unchanged from above" — show the file.
5. Owner decisions needed (question, options, the PRD's working basis).
6. The list of files written.

## 7. Done check for the audit

- [ ] Every finding quotes an exact line with `path:line`.
- [ ] Every reviewer raised findings in Round 1 and challenged in Round 2.
- [ ] Every finding has a ruling in Round 3.
- [ ] Every accepted issue appears in the corrected file or the owner decisions list.
- [ ] All seven skills have corrected content.
- [ ] No locked decision was changed. No Open question was answered with a guess.
- [ ] No live file was edited.
- [ ] No new scope, feature or config key was added without "(Proposed)" and an owner decision entry.

## 8. Start

Begin by reading the files in section 1. Then run Round 1. Keep the language simple.
