# Bookworm harmonisation audit: Steps 1 and 2

Files: PRD v1.1 (draft) and AGENTS.md as attached on 5 December 2026. Nothing has been changed.

## Step 1: ownership table

PRD or AGENTS line numbers are written as L. P = PRD, A = AGENTS.

| Topic | Owner | Home | Also appears in | Action |
|---|---|---|---|---|
| Product summary | PRD | 1.1 | AGENTS L4 | point |
| Locked decisions | PRD | 1.2 | PRD L893; AGENTS L105, L106, L110 | keep stops |
| Problem, users, journeys | PRD | 1.3, 2 | none | keep |
| KPIs and terms | PRD | 1.4, 1.5 | none | keep |
| Change log | PRD | 1.6 | PRD L971 | keep |
| Scope and out of scope | PRD | 3.1 | PRD L84, L875; AGENTS L107, L108 | keep, point |
| Feature behaviour and criteria | PRD | 3.2 | AGENTS L68, L78, L80, L90 | point |
| Age, consent, guardian | PRD | F1, F20 | PRD 3.4, 5.3; AGENTS L80, L83, L116 | move L83, L116 |
| Privacy and deletion | PRD | F16, 4.1 | AGENTS L76, L78, L116 | merge, point |
| Upload checks | PRD | F2, 4.1 | AGENTS L77 | move ClamAV rule |
| AI behaviour rules | PRD | 3.3, F23 | AGENTS L5, L79 | point |
| Screens | PRD | 3.4 | AGENTS L11, L116 | point |
| Quality targets | PRD | 4.1 | AGENTS L52, L74, L76 | point |
| Technology constraints | PRD | 4.2 | AGENTS L24-L34 | split |
| Tool names and versions | AGENTS | 3 | PRD 4.2 | merge |
| Provider approval and routing | PRD | F22 | PRD L225, L603, L646; AGENTS L81, L105 | point |
| AI cost limits | PRD | 4.1, F22 | AGENTS L98 | keep |
| Live-call approval and test budget | AGENTS | 8 | PRD L614 (product spend, different topic) | keep |
| Pipeline and contracts | PRD | 4.4, 4.5 | none | keep |
| Context files | AGENTS | 2 | PRD 4.3 | split |
| Install, commands, folders | AGENTS | 3-5 | none | keep |
| Code rules and coverage | AGENTS | 6 | none | keep |
| Permissions | AGENTS | 8 | none | keep |
| Workflow, Git, CI | AGENTS | 9 | none | keep |
| Definition of done, reporting | AGENTS | 10, 11 | PRD L909-L917 (release, different) | keep |
| Phases and exit gates | PRD | 5.2 | PRD 5.5; AGENTS L88, L112 | keep, point |
| Current phase | AGENTS | 9 | PRD L963 (verdict) | keep |
| Build order | PRD | 5.5 | AGENTS L123 | point |
| Prerequisites and release checklist | PRD | 5.5 | AGENTS L113, L148 | delete L148 |
| Risks, edge cases, open questions | PRD | 5.1, 5.3, 5.4 | AGENTS L13, L109 | point |
| Budget and team | PRD | 1.2, 5.2 | PRD L959 | keep |
| External references | PRD | 4.6 | none | keep |
| Document reliability check | PRD | end | none | shorten |
| Lessons | AGENTS | end | none | keep, empty |

## Step 2: findings

IDs show type: C conflict, D duplication, G gap, B bloat, W wrong place, S stale or broken.

| Type | Critical | High | Medium | Low | IDs |
|---|---|---|---|---|---|
| Conflict | 3 | 8 | 4 | 0 | C2, C3, C4, C5, C6, C7, C8, C9, C10, C11, C1, C12, C13, C14, C15 |
| Gap | 3 | 5 | 4 | 0 | G1, G2, G3, G4, G5, G6, G7, G8, G9, G10, G11, G12 |
| Duplication | 0 | 0 | 3 | 3 | D1, D2, D3, D4, D5, D6 |
| Bloat | 0 | 0 | 0 | 1 | B1 |
| Wrong place | 0 | 2 | 1 | 0 | W1, W2, W3 |
| Stale or broken | 0 | 1 | 2 | 2 | S1, S2, S3, S4, S5 |
| **Total** | **6** | **16** | **14** | **6** | 42 findings |

### Critical

#### C1. Vendors may receive no email or phone, yet sign-in and consent need both
- Risk: Critical. Type: Conflict.
- Quote:
  - PRD L604: "Vendors receive no name, email, phone number or guardian number."
  - PRD L242: "Email sign-in with a one-time code"
  - PRD L454: "The guardian receives a one-time code by SMS"
  - AGENTS L81: "Vendors receive no direct identifiers."
- What goes wrong: The agent either cannot send a sign-in or guardian code, or breaks the privacy rule to do it. Payment and error tools are also unclear.
- Fix: PRD 4.1: "AI and analytics vendors receive no name, email, phone number or guardian number. Delivery and payment vendors receive only the identifier needed to deliver the service, after legal review." AGENTS: "AI requests carry no direct identifiers (4.1)."
- Needs your decision: Yes: decision 1

#### C2. The own-number guardian check cannot work
- Risk: Critical. Type: Conflict.
- Quote:
  - PRD L836: "Reject numbers matching the student's sign-in phone"
  - PRD L242: "Email sign-in with a one-time code"
- What goes wrong: No sign-in phone exists, so the check always passes. A minor can enter their own number and consent for themselves.
- Fix: Replace the check in PRD 5.3 with the chosen control and add an F20 "Done when" line for it.
- Needs your decision: Yes: decision 2

#### C3. Under-16 users may have their email stored before the age check
- Risk: Critical. Type: Conflict.
- Quote:
  - PRD L247: "no data beyond the in-browser check is stored"
  - PRD L539: "Explain the session; sign in"
  - PRD L540: "Enter year and month of birth; record consent choices"
  - PRD L162: "enters year and month of birth"
- What goes wrong: Following screen order, the agent stores an email at screen 1, then blocks the child at screen 2.
- Fix: Put the age check before sign-in: swap the order in 3.4 and say so in F1. Screen numbers stay.
- Needs your decision: Yes: decision 3

#### G1. Age in the birthday month has no PRD rule
- Risk: Critical. Type: Gap.
- Quote:
  - PRD L248: "Only year and month of birth are stored."
  - AGENTS L83: "In the birthday month, use the younger age until the month ends (ASSUMPTION)."
- What goes wrong: A 15-year-old could be treated as 16, or a 17-year-old as an adult, if the agent reads only the PRD. The AGENTS rule is mine and you have not confirmed it.
- Fix: Move the rule to PRD F1 with test cases at 15/16 and 17/18. Delete A83.
- Needs your decision: Yes: decision 4

#### G2. A minor can be asked for improvement consent that only a guardian may give
- Risk: Critical. Type: Gap.
- Quote:
  - PRD L242: "separate optional consent for using submissions to improve Bookworm"
  - PRD L606: "For minors, the guardian gives it."
  - PRD L454: "reads a plain-language notice and consents"
- What goes wrong: The agent shows the improvement tick box to a 16-year-old and uses their content.
- Fix: F1: show the optional consent to adults only. PRD 4.1: replace the guardian opt-in line with "Minors' content is never used for improvement." Add a test. If you pick option (a) in decision 5, add a separate unticked guardian choice to F20 instead.
- Needs your decision: Yes: decision 5

#### G3. Guardians cannot delete or export data anywhere in the product
- Risk: Critical. Type: Gap.
- Quote:
  - PRD L418: "A student or guardian can delete a single submission or the whole account in at most 3 taps from settings."
  - PRD L543: "Guardian enters SMS code, reads notice, consents or withdraws"
  - PRD L912: "for a student and for a guardian"
  - AGENTS L116: "Screen 5 includes guardian data deletion (F16)."
- What goes wrong: The agent builds student settings only. A guardian has no account or settings screen. A116 covers deletion, not export, and is unconfirmed.
- Fix: F16 and screen 5: guardian re-verifies by SMS code, then can delete the account or request export. Remove from A116.
- Needs your decision: Yes: decision 6

### High

#### S1. AGENTS says readings were approved. They were not
- Risk: High. Type: Stale or broken.
- Quote:
  - AGENTS L115: "Approved readings of PRD gaps (ASSUMPTION):"
- What goes wrong: The agent treats five product readings as your decisions. I proposed them; your numbered answers did not accept them. This was my error.
- Fix: Delete the block. Each reading becomes its own PRD decision below (decisions 6, 10, 11, 12) or an AGENTS reporting rule.
- Needs your decision: No

#### C4. Release checklist needs one matched pair; the delayed check needs two
- Risk: High. Type: Conflict.
- Quote:
  - PRD L906: "6 items and a matched pair"
  - PRD L332: "2 of which are matched items"
  - AGENTS L116: "Each concept needs 2 matched pairs (F9, 5.5)."
- What goes wrong: The agent passes a concept with one pair, and its delayed check cannot be built.
- Fix: PRD 5.5 item 2: "two matched pairs".
- Needs your decision: Yes: decision 10

#### C5. The alpha gate asks for criteria that cannot pass in alpha
- Risk: High. Type: Conflict.
- Quote:
  - PRD L783: "all Phase 1 Done When criteria pass"
  - PRD L483: "over at least 200 sessions before pilot release"
  - PRD L362: "the pilot holds at least 30 per course"
  - PRD L463: "before the first minor account opens"
  - AGENTS L117: "Exit gate criteria stay in their phase until the owner moves them."
- What goes wrong: Alpha can never exit, or the agent decides on its own which criteria to skip.
- Fix: Add a "Phase" note to each F11, F13, F20 and F22 criterion that belongs to Phase 2.
- Needs your decision: Yes: decision 11

#### C6. F20 is built in Phase 1 but its SMS provider arrives later
- Risk: High. Type: Conflict.
- Quote:
  - PRD L780: "F20 (built, not yet opened to minors)"
  - PRD L902: "SMS provider for guardian codes"
  - PRD L868: "Voice off until F8 gates pass"
  - AGENTS L116: "F20 uses a fake SMS adapter in Phase 1."
- What goes wrong: The agent stalls, or picks an SMS vendor itself.
- Fix: PRD 5.2: Phase 1 tests F20 against a fake SMS adapter; the live provider is needed before Phase 2.
- Needs your decision: Yes: decision 12

#### C7. Build order puts consent last and leaves out the free plan
- Risk: High. Type: Conflict.
- Quote:
  - PRD L886: "(7) accounts, consent, privacy, measurement, integrity guard, test suite"
  - PRD L246: "No upload, recording or AI request is accepted before age class and consent are recorded."
  - PRD L881: "free plan of F13"
  - AGENTS L80: "Check age class and consent before each upload"
- What goes wrong: At step 2 the agent builds upload with no consent to check. F13 is never scheduled.
- Fix: New order: (1) F11; (2) F1, F20 and F22 gate; (3) F2, F3; then the present steps; add the F13 free plan with F15.
- Needs your decision: Yes: decision 13

#### G4. Phase 0 does not say what may be created
- Risk: High. Type: Gap.
- Quote:
  - AGENTS L120: "Build only the PRD 4.2 spike, in `spike/` (ASSUMPTION)."
  - AGENTS L87: "Run lint, type-check, tests and build before saying done."
  - PRD L648: "On the real stack"
- What goes wrong: The agent cannot tell if it may create package.json and scripts. With none, no piece can ever be "done".
- Fix: AGENTS: Phase 0 allows a minimal scaffold (package, lint, type-check, test, build) plus spike/. Spike done = checks pass and measurements recorded.
- Needs your decision: Yes: decision 14

#### G5. The spike has no rule for where its images come from
- Risk: High. Type: Gap.
- Quote:
  - PRD L648: "on 100 labelled images"
  - PRD L895: "Any real student data; any minor account"
  - AGENTS L82: "The repo, tests and agent context contain 0 real student records."
- What goes wrong: The agent or team uses photos of real students' notes before legal advice.
- Fix: PRD 4.2: "Spike and test images are team-written or licensed, with no real student data."
- Needs your decision: Yes: decision 15

#### G6. Spike fallbacks are promised but mostly missing
- Risk: High. Type: Gap.
- Quote:
  - PRD L648: "Each missed line has the fallback stated in its feature."
- What goes wrong: Only F3 and the 4.1 download limit state one. A missed 12 s score or ₦35 cost has no path.
- Fix: PRD 4.2: for score time and cost, "no fallback: stop and ask the owner".
- Needs your decision: Yes: decision 16

#### G7. A prerequisite for starting Phase 0 is not shown as closed
- Risk: High. Type: Gap.
- Quote:
  - PRD L894: "Written source of salary funding for the team"
  - AGENTS L120: "**Current phase: 0.**"
  - AGENTS L148: "Q1 is partly open"
- What goes wrong: The agent starts work the PRD says cannot start. You confirmed Phase 0, but the files record no waiver.
- Fix: Record in PRD 5.5 either the closed prerequisite or your written waiver.
- Needs your decision: Yes: decision 17

#### C8. A voice session can exceed the data limit
- Risk: High. Type: Conflict.
- Quote:
  - PRD L256: "at most 400 KB"
  - PRD L324: "no more than 400 KB"
  - PRD L585: "at most 700 KB in total"
  - AGENTS L100: "or an upload limit for voice (F8, 4.1)"
- What goes wrong: Code meeting F2 and F8 fails 4.1.
- Fix: Change one number in the PRD.
- Needs your decision: Yes: decision 18

#### C9. Retry timeout is longer than the response targets
- Risk: High. Type: Conflict.
- Quote:
  - PRD L680: "exceeds 20 seconds is retried once"
  - PRD L302: "within 12 seconds of submission (p95)"
  - PRD L259: "at most 15 seconds (p95)"
- What goes wrong: A retried call always misses the target.
- Fix: PRD 4.4: set a timeout per task, below that task's target.
- Needs your decision: Yes: decision 19

#### C10. Recorded responses cannot test a changed prompt or model
- Risk: High. Type: Conflict.
- Quote:
  - AGENTS L53: "AI tests on recorded responses"
  - PRD L482: "tests pass on the new provider"
  - PRD L646: "Every change reruns the F3, F6, F12 and F14 tests."
- What goes wrong: The agent changes a prompt, replays old answers and reports a pass.
- Fix: AGENTS: a prompt, model, provider or threshold change needs an approved live run. Otherwise report "not verified".
- Needs your decision: No

#### W1. Malware scanning exists only in AGENTS and is credited to the PRD
- Risk: High. Type: Wrong place.
- Quote:
  - AGENTS L77: "Uploads pass F2 and 4.1 type, size, metadata and ClamAV checks."
  - PRD L595: "type-checked, size-checked and stripped of location metadata"
- What goes wrong: The agent builds an unbudgeted scanning service as if required. A failed scan blocks all uploads.
- Fix: Add the requirement to PRD 4.1, or drop ClamAV from AGENTS.
- Needs your decision: Yes: decision 7

#### W2. Services that receive personal data are not in the PRD
- Risk: High. Type: Wrong place.
- Quote:
  - AGENTS L32: "Cloudflare R2, Resend, Paystack, Vercel"
  - AGENTS L33: "PostHog (no replay or autocapture); Sentry (scrubbed)"
  - PRD L479: "Each provider on the approved list has a stored written review"
  - PRD L601: "before any real student data is processed"
- What goes wrong: The agent sends student data to a service nobody reviewed; F22 covers AI providers only.
- Fix: PRD 4.1: every service receiving personal data needs a recorded legal and transfer review before real data. Tool names stay in AGENTS.
- Needs your decision: Yes: decision 8

#### C11. "Authenticated user" blocks the guardian and age-entry flows
- Risk: High. Type: Conflict.
- Quote:
  - PRD L709: "All contracts require an authenticated user"
  - PRD L698: "Accepts age entry and consent actions"
  - PRD L543: "Guardian enters SMS code"
- What goes wrong: The agent requires sign-in before a guardian can consent or withdraw.
- Fix: PRD 4.5: except age entry and guardian actions, which use a single-use code.
- Needs your decision: Yes: decision 9

#### G8. The guardian withdrawal link has no identity check
- Risk: High. Type: Gap.
- Quote:
  - PRD L202: "The guardian opens the link from the consent message and chooses "Withdraw"."
  - PRD L459: "from the consent message"
- What goes wrong: Anyone holding the link, including the student, can act as guardian.
- Fix: F20: guardian actions require a fresh SMS code.
- Needs your decision: Yes: decision 9

### Medium

#### C12. Level range promises more than the courses deliver
- Risk: Medium. Type: Conflict.
- Quote:
  - PRD L213: "100L–500L"
  - PRD L141: "400L–500L content is outside the MVP"
- What goes wrong: The agent builds level choices with no content.
- Fix: PRD 3.1: say which levels the picker offers. Locked row stays unchanged.
- Needs your decision: Yes: decision 20

#### G9. Plan rules are incomplete
- Risk: Medium. Type: Gap.
- Quote:
  - PRD L381: "Free gives 5 sessions per calendar month."
  - PRD L389: "refund terms appear on one screen"
  - PRD L888: "refund in full within 7 days"
- What goes wrong: Reset time zone, whether Premium keeps free sessions, and the refund rule are guessed or missed.
- Fix: Add open questions Q21 to Q23 for reset time zone, free sessions under Premium, and refund terms. If you pick option (a) in decision 21, write the values into F13 instead.
- Needs your decision: Yes: decision 21

#### G10. Reviewer two-factor sign-in has no feature
- Risk: Medium. Type: Gap.
- Quote:
  - PRD L592: "require two-factor sign-in"
  - PRD L242: "Email sign-in with a one-time code"
- What goes wrong: The agent gives reviewers the student sign-in.
- Fix: F11: add a two-factor "Done when" line.
- Needs your decision: No

#### S2. Old decision numbers point to a file that is not attached
- Risk: Medium. Type: Stale or broken.
- Quote:
  - PRD L393: "owner decision D2"
  - PRD L529: "decision D9"
  - PRD L654: "Audit report `Bookworm-PRD-Audit.md`"
- What goes wrong: The agent searches for D2 or D9 and finds nothing.
- Fix: Replace D-numbers with Q3 and Q9.
- Needs your decision: No

#### C13. AGENTS cannot hold 10 lessons within its line limit
- Risk: Medium. Type: Conflict.
- Quote:
  - AGENTS L145: "Keep it under 150 lines after each update."
  - AGENTS L147: "up to 10 lines"
- What goes wrong: The file is 148 lines, so a second new lesson breaks the limit.
- Fix: Free at least 12 lines during the rewrite.
- Needs your decision: No

#### W3. Project status is stored as a lesson
- Risk: Medium. Type: Wrong place.
- Quote:
  - AGENTS L148: "the salary memo of 4 December 2026"
- What goes wrong: The status goes stale and the memo is not in the repo.
- Fix: Delete. Track under PRD Q1.
- Needs your decision: No

#### C14. CI needs a secret scan with no tool
- Risk: Medium. Type: Conflict.
- Quote:
  - AGENTS L54: "Secret scan | ND"
  - AGENTS L128: "build and secret scan before a merge"
- What goes wrong: No merge can pass.
- Fix: Keep ND and mark merges blocked until you choose.
- Needs your decision: Yes: decision 22

#### C15. Nobody is told to push, yet CI must pass before merge
- Risk: Medium. Type: Conflict.
- Quote:
  - AGENTS L103: "or push to any remote"
  - AGENTS L128: "before a merge"
- What goes wrong: The agent commits and waits.
- Fix: AGENTS: "The owner pushes and merges."
- Needs your decision: No

#### G11. Scope rule accepts any section number
- Risk: Medium. Type: Gap.
- Quote:
  - AGENTS L107: "each change needs a feature ID or section number"
- What goes wrong: The agent cites 1.3 to justify an unlisted feature.
- Fix: Require a feature ID or "Done when" line, or a 4.x rule; add PRD 3.1 out-of-scope to the context map.
- Needs your decision: No

#### G12. Position-based citations drift when the PRD is edited
- Risk: Medium. Type: Gap.
- Quote:
  - AGENTS L18: "`5.3 row 12`"
- What goes wrong: After one new row, the test names the wrong case.
- Fix: Add fixed IDs to PRD 5.3 (E1...) and 3.3 (R1...), then cite them.
- Needs your decision: Yes: decision 23

#### D1. Agent context list is kept in two places
- Risk: Medium. Type: Duplication.
- Quote:
  - PRD L655: "To be created in Phase 0"
  - AGENTS L16: "Expert scoring guide, licence register"
- What goes wrong: The lists drift.
- Fix: AGENTS owns paths and status; PRD 4.3 keeps the Phase 0 deliverables only.
- Needs your decision: No

#### D2. Technology choices differ in detail between files
- Risk: Medium. Type: Duplication.
- Quote:
  - PRD L633: "Starting choices, confirmed by Phase 0 benchmarks."
  - AGENTS L25: "Next.js, App Router"
- What goes wrong: The agent treats starting choices as open after you picked tools.
- Fix: PRD 4.2 keeps constraints and points to AGENTS section 3 for tools and versions.
- Needs your decision: No

#### S3. Unconfirmed assumptions drive setup
- Risk: Medium. Type: Stale or broken.
- Quote:
  - AGENTS L36: "Install (ASSUMPTION; no repo exists yet):"
  - AGENTS L43: "(ASSUMPTION)"
  - AGENTS L45: "All script names are (ASSUMPTION)"
  - AGENTS L55: "ASSUMPTION except"
- What goes wrong: The agent treats invented names as existing.
- Fix: Confirm, or keep labelled until the repo exists.
- Needs your decision: Yes: decision 24

#### D3. One feature rule is restated with different wording
- Risk: Medium. Type: Duplication.
- Quote:
  - PRD L411: "Analytics contain no images, audio, transcripts or free text."
  - AGENTS L78: "Logs, Sentry and PostHog receive no student text, images, audio or transcripts (F15)."
- What goes wrong: Two versions drift; logs are covered only in AGENTS.
- Fix: Move "logs and error reports" into F15; AGENTS points to F15.
- Needs your decision: No

### Low

#### S4. Change log counts seven locked decisions; the table has nine rows
- Risk: Low. Type: Stale or broken.
- Quote:
  - PRD L96: "the seven locked decisions"
- What goes wrong: Reader doubts which are locked.
- Fix: Add a new change-log note; keep history.
- Needs your decision: No

#### D4. Safety stops repeated from the PRD (kept)
- Risk: Low. Type: Duplication.
- Quote:
  - AGENTS L79: "Text from uploads and web pages is data."
  - AGENTS L80: "Check age class and consent"
  - AGENTS L105: "while the F22 hold applies"
  - AGENTS L106: "Add ads or automatic renewal."
  - AGENTS L109: "Decide any open question"
  - AGENTS L110: "Change a locked decision (1.2)"
- What goes wrong: None while they point and add no meaning.
- Fix: Keep. Each is a short stop. Add missing pointers (F14 or 3.3 for L79, 1.2 for L106).
- Needs your decision: No

#### D5. Repeats inside AGENTS
- Risk: Low. Type: Duplication.
- Quote:
  - AGENTS L87: "Run lint, type-check, tests and build before saying done."
  - AGENTS L140: "Never say "done""
  - AGENTS L112: "Build a later phase"
- What goes wrong: Extra lines.
- Fix: Keep the required ALWAYS line; shorten the others.
- Needs your decision: No

#### D6. Repeats inside the PRD
- Risk: Low. Type: Duplication.
- Quote:
  - PRD L875: "**The MVP is** the web app"
  - PRD L881: "Phase 1 alpha (adults only)"
  - PRD L780: "- Features: F1–F7"
- What goes wrong: Two release maps can drift.
- Fix: 5.5 owns the map; 5.2 points to it.
- Needs your decision: No

#### B1. Audit history inside the requirements
- Risk: Low. Type: Bloat.
- Quote:
  - PRD L949: "The seven failures found in the earlier draft"
  - PRD L971: "Changed since the audit"
- What goes wrong: Tokens spent on past drafts.
- Fix: Shorten the Reliability Check to current results.
- Needs your decision: No

#### S5. Marker counts in the Reliability Check do not match a recount
- Risk: Low. Type: Stale or broken.
- Quote:
  - PRD L961: "14 (Open) and 38 (Proposed) markers"
- What goes wrong: My count, leaving out the label definitions and this line, is 13 and 39. The method may differ.
- Fix: Recount after editing and state the method.
- Needs your decision: No

## Named areas

| Area | Result |
|---|---|
| 1. Age, consent, privacy, deletion, student data | C1, C2, C3, G1, G2, G3, G5, C11, G8 |
| 2. Provider, Gemini hold, routing, live-call cost | No issue found with the Gemini hold itself. C9, C10, W2 |
| 3. Phase lock, gates, build order, prerequisites, done | C5, C6, C7, G4, G7 |
| 4. Numbers that must agree | C4, C8, C9, C13. Stage budgets add up to 120 s and 180 s |
| 5. Tools or controls in one file only | W1, W2 |
| 6. Approved readings and Lessons | S1, W3 |
| 7. Change log and Reliability Check | S4, B1, S5. Marker counts and the five untested items need recounting after edits |
| 8. Rules that cannot run yet | G4, C10, C14, S3. Design system, AI test sets and context files do not exist |

## Stress test

| Task | Lines read | One answer? |
|---|---|---|
| Build photo upload (F2) | P F2, L595, L886; A L77, L80 | No. Consent is not built yet (C7) and ClamAV is only in AGENTS (W1). |
| Build age gate (F1) | P L242-L249, L539-L540; A L83 | No. Screen order stores data first (C3); birthday rule is outside the PRD (G1). |
| Build explain-back scoring (F6) | P L295-L309, L680; A L100 | No. 12 s target against a 20 s timeout (C9). Also Phase 1, so Phase 0 blocks it. |
| Build guardian consent (F20) | P L453-L463, L836, L902; A L116 | No. No provider (C6) and a check that cannot run (C2). |
| Run the Phase 0 handwriting spike | P L648, L776; A L98, L120 | No. Image source (G5) and scaffold (G4) are unstated. Live calls clearly need approval. |

## Decisions needed

| No. | Question | Options | Recommended |
|---|---|---|---|
| 1 | Who may receive an email or phone number? | (a) Delivery and payment vendors only, after legal review; (b) Self-host delivery (an SMS carrier still needs the number) | a |
| 2 | How to stop a student acting as guardian? | (a) Keep SMS, flag reused numbers, and let the legal opinion set the control; (b) Collect the student's phone to compare (more personal data); (c) Open no minor accounts until a stronger method exists | a |
| 3 | Age check order? | (a) Age before sign-in; (b) Sign in first, delete the email on block | a |
| 4 | Birthday month? | (a) Treat as the younger age until the month ends; (b) Collect the day too (changes F1 storage) | a |
| 5 | Improvement consent for 16-17? | (a) Guardian gives it separately; off by default; (b) No improvement use of minors' content | b |
| 6 | Guardian deletion and export? | (a) Screen 5 after a fresh SMS code; (b) Manual request to the support contact | a |
| 7 | Malware scanning? | (a) Add to PRD 4.1 and budget it; (b) Drop ClamAV; keep type, size and metadata checks | a |
| 8 | Review for non-AI services? | (a) Required for every service that receives personal data; (b) AI providers only | a |
| 9 | Guardian identity for later actions? | (a) Fresh single-use SMS code; (b) Expiring link only | a |
| 10 | Matched pairs per concept? | (a) Two; (b) One, and change F9 | a |
| 11 | Phase 2 criteria in the alpha gate? | (a) Mark them Phase 2: pilot content count, payment criteria, F20 legal opinion line, 200-session cost; (b) Keep all and delay alpha exit | a |
| 12 | F20 in Phase 1 without a provider? | (a) Fake SMS adapter; (b) Contract the provider before Phase 1 | a |
| 13 | Build order? | (a) Consent gate second; add free plan; (b) Keep order, use only team test data until step 7 | a |
| 14 | What may Phase 0 create? | (a) Minimal scaffold plus spike/; (b) spike/ only, with its own checks | a |
| 15 | Spike images? | (a) Team-written or licensed only; (b) Student images after legal advice | a |
| 16 | Missed score time or cost with no fallback? | (a) Stop and ask you; (b) Define fallbacks now (tell me them) | a |
| 17 | Salary funding prerequisite? | (a) Add the source, period and signatures; (b) Record your written waiver for Phase 0 | a |
| 18 | Voice data limit? | (a) Voice sessions may use 1.1 MB; others stay 700 KB; (b) Cut audio to 250 KB (needs the accuracy gate retested) | a |
| 19 | Vendor timeouts? | (a) Per task, below its target, values set from spike results; (b) Keep 20 s and exclude retries from p95 | a |
| 20 | Level picker? | (a) Offer 100L-500L, show which courses exist; (b) Offer only levels with courses | a |
| 21 | Plan rules? | (a) Reset at 00:00 West Africa Time on the 1st; free allowance used first; move the proposed refund rule into F13; (b) Leave open as new questions Q21-Q23 | b |
| 22 | Secret scanner? | (a) Choose gitleaks; (b) Leave NOT DECIDED and block merges | a |
| 23 | Add IDs for rules and edge cases? | (a) Yes: R and E numbers; (b) No, keep positions | a |
| 24 | Setup assumptions (install steps, variable names, scripts, folders, spike/)? | (a) Confirm as written; (b) Keep labelled (ASSUMPTION) until the repo exists | b |

## Limits of this audit

- Quotes and line numbers were checked by script. Judgements about risk and meaning are mine, from reading.
- I wrote the current AGENTS.md, so this is not an independent review of it.
- I did not take legal advice or check Nigerian law. The Critical findings need your legal adviser.
