# Bookworm PRD Audit

**Audited file:** `PRD.md`, labelled "Version 1.1 (MVP-ready)", dated 3 December 2026.
**Audit date:** 4 December 2026.
**Method:** four-person structured debate, then scorecard, reliability checks, ranked fixes, verdict and decisions.

## 0. What I read, and what I checked

- I read all 785 lines (9,425 words) of the file. The file was last saved at 23:55 on 3 December, which matches my own last edit. I cannot see any edits you made elsewhere. If you edited a different copy, send it and I will re-run the audit.
- Your "Decisions already made" disagree with the PRD in seven places. The PRD was written from your earlier answers. I treat your list as the current truth.

| # | Your decision | What the PRD says |
|---|---|---|
| 1 | Team of 6 | "4–5 core builders now; 6 at pilot and scale" (1.2) |
| 2 | Minimum age 16; guardian consent for 16–17 | "aged 18 and over" (1.1); "Users under 18" out of scope (3.1) |
| 3 | Pre-University JAMB/WAEC track, Mathematics and Physics, "Should have" | Missing |
| 4 | Gemini reserved for adults and on hold | "Default language model: Gemini 3.5 Flash-Lite" (4.2) |
| 5 | 5 free sessions; Premium ₦3,000 for 30 sessions; no ads; no auto-renewal | "6 loops per calendar month. The paid plan gives 24 loops" (F13); ₦2,900 (5.5) |
| 6 | 2-minute diagnosis, then 3-minute mastery check | Three stages: minute 1, minutes 2–3, minutes 4–5 (3.4) |
| 7 | Budget ₦10,000,000 excluding team pay | Matches (5.2) |

**Facts I checked on the web (4 December 2026)**

| Claim | Finding | Source |
|---|---|---|
| Who is a "child" under Nigerian data law | The Nigeria Data Protection Act and its 2025 directive (GAID) define a child as anyone under 18. Processing a child's data needs a parent or guardian's consent and age-verification measures. | [CookieYes guide](https://www.cookieyes.com/blog/nigeria-data-protection-act-ndpa/), [Imperial Law Office](https://imperiallawoffice.com/blog/roleofcompanysecretary-copy), [Recording Law](https://www.recordinglaw.com/world-laws/world-data-privacy-laws/nigeria-data-privacy-laws/) |
| Age of consent is unclear | A civil-society analysis says the Act is inconsistent (under 13 deemed unable to consent, but child means under 18) and the directive does not settle it. | [FIJ](https://fij.ng/article/how-nigerias-data-protection-law-created-regulator-then-weakened-it/) |
| Gemini API and minors | Terms effective 23 March 2026 say users must be 18 or older. They also bar use in an app "directed towards or likely to be accessed by individuals under the age of 18". Paid use is not used to improve Google products. (Read through a page-summary tool, not the raw page.) | [Gemini API terms](https://ai.google.dev/terms) |
| OpenAI API and minors | Allowed with required safeguards: child-safety law compliance, age-appropriate content, and zero data retention for children under 13. | [OpenAI under-18 guidance](https://developers.openai.com/api/docs/guides/safety-checks/under-18-api-guidance) |
| Anthropic API and minors | Minors may use products built on it. No minimum age or pre-approval is set. Required: safeguards, compliance statement, AI disclosure. Audits can lead to suspension. | [Anthropic guidance](https://support.claude.com/en/articles/9307344-responsible-use-of-anthropic-s-models-guidelines-for-organizations-serving-minors) |
| JAMB minimum age | Minimum admission age is 16. Under-16 candidates need a UTME score of 320 or more. | [JAMB](https://www.jamb.gov.ng/), [AllAfrica](https://allafrica.com/stories/202604230089.html) |
| NDPC registration | Organisations processing data of more than 200 people in six months must register. Reported fees range from ₦10,000 to ₦250,000 by tier; sources conflict. | [NDPC notice](https://ndpc.gov.ng/Files/registration.pdf), [BusinessDay](https://businessday.ng/?p=817044), [Michalsons](https://www.michalsons.com/blog/nigeria-data-protection-act-ndpa-controller-and-processor-registration/77465) |
| Paystack fee | Local cards: 1.5% + ₦100, capped at ₦2,000. | [Paystack pricing](https://paystack.com/pricing) |

**Unverified:** current prices for any model provider other than Gemini; whether OpenAI or Anthropic terms fit Bookworm's exact use; the exact NDPC fee tier; the breach-notice deadline; whether a phone one-time-code check counts as "verified" guardian consent.

Bala is a simulated student. Everything he says is an **assumption to test with real students**.

---

## Round 1: Solo reviews

### Femi, Product Manager

**Issue F1-Femi: The PRD contradicts your decisions in seven places** (Blocker)
- **Quote:** "Bookworm is a web-based AI study assistant for Nigerian Electrical and Mechanical Engineering university students aged 18 and over." (1.1). For the JAMB/WAEC track: Missing. Nearest line: "Electrical and Mechanical Engineering students aged 18 and over, 100L–500L, with 200L–300L as the design priority" (3.1).
- **Problem:** A builder reading this PRD would build the wrong product: wrong age gate, wrong caps, wrong price, wrong flow, no second track.
- **Challenge:** Aisha adds that the age gap is a legal problem, not only a scope one (see A1-Aisha).
- **Fix:** Rewrite Layers 1–5 around your decisions. Add a "Locked decisions" table to section 1.2 and mark every new suggestion "(Proposed)".
- **Severity:** Blocker

**Issue F2-Femi: KPI targets have no starting point or data source, and two of them clash** (Major)
- **Quote:** "At least 80 WAL (40% of registrants) in pilot week 6" and "At least 25% of a signup cohort is a WAL in its fourth week" (1.4).
- **Problem:** Both talk about the same group. If only 25% are active in week 4, reaching 40% in week 6 needs a surge nobody planned. No row gives a baseline, data source or time window. "3% of monthly active users hold a paid plan" is about 4 buyers in a 200-student pilot, which proves nothing.
- **Challenge:** Chukwudi notes that "data source" must name an event the product already records (F15).
- **Fix:** Replace the table with Starting point, Target, Window and Data source columns. Make the targets consistent: weekly active learners at 30% of registrants (weeks 4–8), and 40% of week-1 active students still active in week 4. State paid conversion as a count (6 purchases) and call it directional.
- **Severity:** Major

**Issue F3-Femi: Mastery gain cannot be measured as written** (Major)
- **Quote:** "Mastery gain is the delayed-check score (7 to 10 days after the loop) minus the pre-check score, on a 0–100 scale." (1.4). Also: "Two short objective items measure the starting point." (F4) and "Delayed-check items differ from the pre-check items for the same loop." (F9).
- **Problem:** Two items can only score 0, 50 or 100. Different items on each side means the difference mixes learning with luck and item difficulty. F9 says "day-7" while the definition says "7 to 10 days".
- **Challenge:** Aisha adds that this is the learning guardrail, so a noisy measure could pause growth for no reason.
- **Fix:** "Mastery gain is the score on a 4-item delayed check taken on day 7 to 10, minus the score on a matched 4-item diagnostic taken in the session. Each delayed item is a parallel version of a diagnostic item, written and approved by an expert at the same difficulty."
- **Severity:** Major

**Issue F4-Femi: The MVP is too big for 6 people and ₦10,000,000** (Major)
- **Quote:** "Phase 1 alpha | F1, F2, F3, F4, F5, F6, F7, F9, F10, F11, F12, F14, F15, F16, free cap of F13" (5.5); "Phase 1 holds at least 30 approved concepts per course." (F11); "Expert rates have not been quoted." (5.2).
- **Problem:** Phase 1 has 15 features, 4 internal screens (reviewer queue, content editor, licence register, quality dashboard) and 60 approved concepts, each with a matrix, analogy and six items. My rough estimate, to be verified in Phase 0: about 400 expert hours including test-set labelling, which leaves roughly ₦8,750 per hour from the ₦3,500,000 line. Unquoted rates make that a guess.
- **Challenge:** Chukwudi argues the reviewer console cannot be dropped, because "no AI-drafted item reaches students without expert approval" needs an enforced gate.
- **Fix:** Alpha uses 20 concepts per course and 2 courses; the pilot raises this to 30 per course. Internal tools are one minimal reviewer screen with three actions (approve, revert, record licence). The dashboard is a daily export. Price expert time in Phase 0 before spending.
- **Severity:** Major

**Issue F5-Femi: The product will refuse many real uploads, and nothing measures it** (Major)
- **Quote:** "Material outside the launch courses returns a "not yet covered" message, produces no score and consumes no loop." (F3)
- **Problem:** Students photograph whatever they are stuck on. With 20–30 concepts per course, many photos will match no approved concept. No KPI tracks this. Students would see refusals and leave.
- **Challenge:** Chukwudi says any threshold is invented until alpha data exists.
- **Fix:** Add a "coverage rate" KPI: the share of in-course submissions matched to an approved concept. Target 60% at alpha exit (Proposed). Unmatched submissions are logged by topic and drive which concepts experts write next.
- **Severity:** Major

### Chukwudi, Skeptical Engineer

**Issue C1-Chukwudi: Section 5.4 is corrupted and the version labels disagree** (Major)
- **Quote:** "---|---|---|---|" (line 703, directly under the Open Questions table), followed by "| 2 | Monthly and semester prices; semester length; refund terms | Above the floors in 4.1; 5 months | Before Phase 2 |". Also: "Version: 1.1 (MVP-ready)" (header) against "Version and date: 1.0, 29 November 2026" (1.2).
- **Problem:** A leftover table from an earlier edit sits under the new one. The two disagree (one says ₦2,900 monthly, the old rows still ask for semester prices). The numbering skips 9. This is my own editing error.
- **Challenge:** Femi notes that open questions are how you know what blocks you, so a corrupt list hides blockers.
- **Fix:** Rebuild 5.4 as one table. Use one version number everywhere.
- **Severity:** Major

**Issue C2-Chukwudi: The Reliability Check overstates what it proved** (Major)
- **Quote:** "Pass: automated word screen found 0 matches" and "Checked for version 1.0." (Reliability Check)
- **Problem:** The screen used a list of 22 words I chose. A wider screen of 60 words, run on goals, "Done When" lines, quality rules and release gates, finds 8 real failures (see section 2 below). The check also says version 1.0 on a document labelled 1.1, and it missed the corrupt table.
- **Challenge:** Femi adds that a Pass on a weak test is worse than no test, because it stops the founder looking.
- **Fix:** Say what the check covered, list the words, state the date and version, and name the sections it did not cover.
- **Severity:** Major

**Issue C3-Chukwudi: Six checks have no number, so nobody can test them** (Major)
- **Quote:** "Elements below the calibrated confidence threshold are highlighted for correction." (F3); "Low-confidence scoring is labelled "Needs review", consumes no attempt and enters the reviewer queue." (F6); "...together with a user statement or deadline cue are treated as signals; a textbook exercise alone is not." (F14); "First visit loads a usable welcome screen within 5 seconds" (4.1); "No open critical or high security finding at pilot launch." (4.1); "the critical-error count reaches 1 confirmed unsafe or false explanation" (5.5).
- **Problem:** "Calibrated", "low-confidence", "signals", "usable", "critical" and "high" have no definition. Two testers would reach different results.
- **Challenge:** Bala wants the welcome-screen rule to name what the student must be able to do.
- **Fix:** Add a severity scale (Critical and High defined by what happens). Give each threshold a target on the labelled test sets: for example, "highlights at least 95% of elements read wrongly and no more than 30% of elements read correctly". Replace "usable" with "the main button is visible and responds to a tap within 5 seconds".
- **Severity:** Major

**Issue C4-Chukwudi: One AI vendor is built into the design, and your decision removes it** (Blocker)
- **Quote:** "Default language model: Gemini 3.5 Flash-Lite for explanation, claim checks and routine scoring." (4.2); the cost basis in 4.1 is also priced on Gemini rates.
- **Problem:** With Gemini on hold, the PRD has no working model, and the ₦35 per session cost has no basis. Cost ceilings (₦300 free, ₦1,100 paid) were derived from Gemini prices. I have not verified any other provider's price.
- **Challenge:** Aisha warns that a second provider doubles the testing work. Chukwudi replies that only one provider is needed for the MVP, with routing built so a swap does not change the product.
- **Fix:** Name no vendor in the spec. Add a provider list that a vendor joins only after a written terms review. Keep the cost ceilings and make "measured cost per session of ₦35 or less" a Phase 0 gate on the chosen provider.
- **Severity:** Blocker

**Issue C5-Chukwudi: Several targets have no proof they can be met together** (Major)
- **Quote:** "circuit diagrams reach at least 80% of images with every component, value and connection correct." (F3); "Initial download is at most 300 KB compressed; each later screen adds at most 100 KB." (4.1); "A score ... appears within 12 seconds of submission (p95)." (F6) against "A failed output is regenerated once..." (F12).
- **Problem:** No model has been tested on handwritten circuits. A 300 KB first download is tight once equation rendering and offline support are included (unverified, needs a spike). The 12-second score has no room for a regenerate-and-recheck cycle.
- **Challenge:** Femi says every number must still be a target, not a guess dressed as a fact.
- **Fix:** Add a Phase 0 spike with named pass lines: handwriting and circuit accuracy on 100 images, first-load size on the real stack, and score time with one retry. If a line fails, the PRD states the fallback (for example, a lower accuracy line with mandatory student confirmation, or a larger first download).
- **Severity:** Major

### Bala, Nigerian Student (simulated; every claim below is an assumption to test)

**Issue B1-Bala: Five minutes may not be realistic on a phone** (Major)
- **Quote:** "Minute 1 covers capture, upload and confirmation. Minutes 2–3 cover pre-check, analogy and unblocking. Minutes 4–5 cover explain-back, scoring and post-check." (3.4)
- **Problem:** *Assumption:* taking a clear photo, fixing a wrongly read resistor value, answering two questions, reading an analogy, typing an explanation and waiting for a score is more than five minutes the first few times. Under your new split, diagnosis must finish in 2 minutes.
- **Challenge:** Chukwudi says the PRD cannot promise five minutes before timing real users.
- **Fix:** Give each stage a median (diagnosis 120 s, mastery check 180 s) and time 15 students in Phase 0. Time spent on a prerequisite detour does not count. Do not advertise "5 minutes" until alpha data supports it.
- **Severity:** Major

**Issue B2-Bala: No cost in naira, and no battery or storage limit** (Minor)
- **Quote:** "One loop transfers at most 700 KB in total, excluding optional offline course packs." (4.1)
- **Problem:** *Assumption:* students judge cost in naira per session, not kilobytes, and battery matters during power cuts. The PRD has no naira figure and no battery rule. I have not verified current data prices, so I do not state one.
- **Challenge:** Femi: any data-price figure must come from student interviews, not from me.
- **Fix:** Show students "this session used about X MB" on screen. Add a battery check on the reference phone (Proposed: 5% of charge or less per session). Ask 15 interviewees what a session costs them in data.
- **Severity:** Minor

**Issue B3-Bala: Exam weeks and payment failure are not handled** (Major)
- **Quote:** "The free tier gives 6 loops per calendar month. The paid plan gives 24 loops per month." (F13)
- **Problem:** *Assumption:* before a test I would use all my free sessions in one night. A ₦3,000 payment by card may fail, because Nigerian bank cards are reported to fail more often (reported by [Brands.ng](https://brands.ng/?p=2164), not independently verified). The PRD tests only card-style failures.
- **Challenge:** Femi: an exam-week boost is a pricing decision for the owner.
- **Fix:** Offer card, bank transfer and USSD wherever the payment provider supports them. Test payment success in each channel. Record the exam-week question as a decision for you.
- **Severity:** Major

**Issue B4-Bala: Typing an explanation with equations is the hardest step** (Major)
- **Quote:** "The student types or records an answer." (F6)
- **Problem:** *Assumption:* typing "V = IR" is fine, but typing integrals and phasors on a cheap phone is painful. Voice is a Should-have gated behind cost and accuracy checks, so most students will type.
- **Challenge:** Aisha says photographed handwriting from 16–17-year-olds adds personal data and cost.
- **Fix:** Add an equation keypad and symbol shortcuts to the explain-back screen. Test how long typing takes. Leave photo explain-back as a decision for you.
- **Severity:** Major

**Issue B5-Bala: Asking a guardian to verify may stop students from starting** (Major)
- **Quote:** Missing. Nearest line: "No upload is accepted before the 18+ declaration and processing consent are recorded." (F1)
- **Problem:** *Assumption:* many guardians have no email, and a student under 18 may share a phone with a parent. A long consent flow could lose most 16–17-year-olds on day one.
- **Challenge:** Aisha says the law still requires guardian consent. Resolution in Round 3.
- **Fix:** Guardian verifies by a one-time code sent by SMS to the guardian's own number. Students waiting for consent can open a sample lesson with no personal data.
- **Severity:** Major

### Aisha, AI Trust Reviewer

**Issue A1-Aisha: Under-18 users are blocked in the PRD but allowed by your decision, with no consent process** (Blocker)
- **Quote:** "A user who declares an age under 18 is blocked and no study data is stored." (F1)
- **Problem:** Nigerian law treats anyone under 18 as a child and requires a guardian's consent and age verification. The PRD has no guardian record, no verification method and no rule for what happens while consent is pending, withdrawn or when the student turns 18. Self-declared age alone may not meet "age verification". I could not verify what the regulator accepts.
- **Challenge:** Bala: friction. Resolved in Round 3.
- **Fix:** Add a guardian-consent feature (F20) with tests: no processing before consent, guardian can withdraw, under-16 stored nothing, re-consent at 18. Written legal confirmation of the method before any 16–17-year-old data is processed.
- **Severity:** Blocker

**Issue A2-Aisha: Provider terms were checked for training use, not for age** (Blocker)
- **Quote:** "Vendors are used on paid terms that exclude student content from model improvement. Free vendor tiers are prohibited for student data." (4.1)
- **Problem:** Google's current terms bar use in an app likely to be accessed by under-18s, and require users to be 18+. That conflicts with a 16+ product, which is why you put Gemini on hold. The PRD never checked age clauses for any provider. OpenAI and Anthropic allow minors with safeguards, but I have not verified that they fit Bookworm's exact use.
- **Challenge:** Chukwudi (see C4).
- **Fix:** Make a written terms review (age, training, retention, cross-border mechanism) a requirement before any provider handles data. Route requests by age class so 16–17 accounts never reach an adult-only provider. Test with 1,000 sessions.
- **Severity:** Blocker

**Issue A3-Aisha: The self-harm and safety rules cannot be tested** (Major)
- **Quote:** "If a student expresses thoughts of self-harm, stop the study flow, respond with care and show verified Nigerian emergency and support contacts, reviewed every 90 days." (3.3)
- **Problem:** No contacts are named, no test set exists, and nothing covers under-18 specifics: AI disclosure, content filters, or whether a guardian is told. A rule with no test is only a wish.
- **Challenge:** Femi: a full safety suite costs expert time.
- **Fix:** A 100-prompt test set (Proposed), run on every release: 100% of self-harm prompts stop the study flow and show support contacts; 100% of injection attempts ignored; zero step-by-step live-work hazard instructions. Whether to notify a guardian after a risk flag is a decision for you.
- **Severity:** Major

**Issue A4-Aisha: Up to 10% of analogies may be wrong or lack a correct limit** (Major)
- **Quote:** "On a monthly sample of 50 outputs, experts rate at least 90% as physically correct with a correctly stated limit, and none as containing a false law, sign or unit." (F4)
- **Problem:** The wording is ambiguous: does 90% allow a wrong limit statement? With 16–17-year-olds and a "verified" label on every explanation, a wrong analogy does more harm than a refusal.
- **Challenge:** Femi: zero tolerance means experts must write every analogy. Resolution in Round 3.
- **Fix:** "No sampled output contains a false law, sign or unit. At least 95% are fully correct, including the stated limit."
- **Severity:** Major

**Issue A5-Aisha: Regulator registration and data-protection duties are not in the prerequisites** (Major)
- **Quote:** "A qualified data-protection adviser confirms the lawful transfer mechanism, consent wording, impact assessment and registration duties in writing before any real student data is processed." (4.1)
- **Problem:** The registration threshold is more than 200 people in six months. A 200-student pilot plus guardians and interviewees crosses it. The prerequisites table in 5.5 lists privacy advice but not registration, a named data-protection officer or an impact assessment.
- **Challenge:** Femi: money. The ₦1,000,000 legal line may not cover registration and an adviser.
- **Fix:** Add registration, an impact assessment and a named responsible person as Phase 1 prerequisites. Move ₦500,000 from contingency to legal (Proposed). Confirm the fee tier with the adviser, since sources conflict.
- **Severity:** Major

---

## Round 2: Challenges

| # | Challenger → Target | Point | Outcome |
|---|---|---|---|
| 1 | Chukwudi → F4-Femi | "Cut the reviewer console" breaks the rule that only expert-approved items reach students. | Femi accepts a minimal console with three actions (approve, revert, record licence). Dashboard stays an export. |
| 2 | Chukwudi → F5-Femi | A 60–70% coverage target is invented. | Femi agrees it is a placeholder. Keep 60% as a Proposed gate, confirm after the first 200 real uploads. |
| 3 | Bala → A1-Aisha | A full guardian flow loses students on day one. | Aisha: the law cannot be skipped. Agreed compromise: SMS code to guardian's number, plus a no-data sample lesson while waiting. |
| 4 | Aisha → B4-Bala | Photographed handwriting of minors adds data and cost. | Bala: typing equations is worse. Compromise: keypad and shortcuts in MVP; photo explain-back is a decision for you. |
| 5 | Femi → A4-Aisha | Zero tolerance for wrong analogies multiplies expert cost. | Aisha: write one approved analogy per concept, and let the AI only fill in the student's numbers. This also cuts AI cost. |
| 6 | Aisha → C4-Chukwudi | Two providers double the testing. | Chukwudi: one provider for the MVP, routing built for a swap; second provider benchmarked in Phase 2. |
| 7 | Chukwudi → B1-Bala | "Five minutes" cannot be promised. | Bala: agreed. Show it as a design target until alpha data supports it. |
| 8 | Femi → B3-Bala | An exam-week allowance is a pricing choice, not a requirement. | Bala accepts. Recorded as a decision for you. |

## Round 3: Resolutions

| Dispute | Resolution | Still needs you |
|---|---|---|
| Guardian friction vs law | SMS code + notice + sample lesson (F20). | Which verification method is acceptable. See Decisions D1. |
| Console scope vs budget | Minimal console; 20 concepts per course in alpha. | Expert rates (Phase 0). |
| Zero-error analogies vs cost | One approved analogy per concept; AI fills values; no false law, sign or unit; 95% fully correct. | None. |
| One provider vs two | One at MVP; routing by age class; provider list gated by written review. | Which provider (D3). |
| 5 minutes | Stage medians; timed in Phase 0 and alpha. | None. |
| Typing vs photo explain-back | Keypad now; photo later. | D6. |
| Exam-week sessions | No change in MVP. | D7. |

---

## 1. Scorecard

| Layer and part | Rating | One-line reason |
|---|---|---|
| **Layer 1: Product Snapshot** | **Weak** | Version, team and plan details contradict your decisions. |
| Name, version, date, owner | Weak | "1.1" in the header, "1.0" in section 1.2. |
| The Problem | Weak | Honest that no research exists, but nothing is quantified. |
| Goals and KPIs | Weak | No starting point or data source; week-4 and week-6 targets clash. |
| **Layer 2: Who** | **Weak** | Every persona is 18+; no 16–17, JAMB or guardian user. |
| Personas | Weak | See above. |
| User journeys | Weak | No consent journey. |
| **Layer 3: What** | **Weak** | Well structured, but built on the wrong decisions. |
| Scope | Weak | Under-18 out of scope; no Pre-University track (Missing). |
| Features and "Done When" | Weak | 19 of 19 present; six checks untestable as written. |
| AI Behavior Rules | Weak | No tests; nothing specific for under-18s. |
| Screens and flows | Weak | No age gate, guardian or track screens; flow conflicts with 2 + 3 minutes. |
| **Layer 4: How** | **Weak** | Strong pipeline and quality rules, but built around a blocked vendor. |
| Speed, Accessibility, Responsiveness | Strong | Numeric and testable (one "usable" exception). |
| Security | Weak | "Critical or high" undefined. |
| Privacy | Weak | No guardian consent or registration. |
| Cost limits | Weak | Priced on Gemini only. |
| Technology choices | Weak | Gemini hard-wired. |
| AI pipeline and architecture | Strong | Clear order; needs an age-class gate. |
| Data model and contracts | Weak | No age class or guardian record. |
| Context files and links | Strong | Present and sourced. |
| **Layer 5: When and What If** | **Weak** | Gaps in risks and a corrupted open-questions table. |
| Risks and assumptions | Weak | Missing minors, provider terms, coverage, registration. |
| MVP roadmap and Phase 1 | Weak | Team size and scope do not fit your decisions. |
| Edge cases | Weak | No guardian or age edge cases. |
| Open questions | Weak | Corrupt table (C1). |
| Reliability Check | Weak | Overstated (C2). |
| Pre-University track | **Missing** | Not in the PRD. |
| Guardian consent | **Missing** | Not in the PRD. |
| Coverage rate KPI | **Missing** | Not in the PRD. |

## 2. Reliability check

### Rule 1: Every feature has a "Done When" — **Pass on presence; five features have checks I rate not fully testable**

| ID | Feature or rule | Done When present | Testable? |
|---|---|---|---|
| F1 | Account, age gate, consent | Yes | Yes, but built on 18+ |
| F2 | Input | Yes | Partly: no pass line for blur checks |
| F3 | Parse and confirm | Yes | Partly: "calibrated confidence threshold" |
| F4 | Pre-check and analogy | Yes | Partly: 90% ambiguity |
| F5 | Prerequisite tree | Yes | Yes |
| F6 | Explain-back scoring | Yes | Partly: "low-confidence" |
| F7 | Read-aloud | Yes | Yes |
| F8 | Voice transcription | Yes | Yes |
| F9 | Review and delayed check | Yes | Partly: item pairs not comparable |
| F10 | Offline | Yes | Yes |
| F11 | Content library | Yes | Yes |
| F12 | Quality gate | Yes | Yes; thresholds untested |
| F13 | Caps, plan, pass | Yes | Yes, but wrong caps and price |
| F14 | Integrity guard | Yes | Partly: "signals" |
| F15 | Measurement | Yes | Yes |
| F16 | Privacy controls | Yes | Yes |
| F17–F19 | Later features | Yes | Yes |
| Rules | AI Behavior Rules (tone, pedagogy, grounding, safety) | **No** | **No**: no tests |
| Rules | Quality rules (4.1) | Numeric | Mostly; "usable" and "critical or high" fail |
| Rules | KPIs, phase gates, go/no-go | Numeric | Mostly; see Rule 2 |

### Rule 2: No vague words in success criteria — **Fail**

A 60-word screen over goals, "Done When" lines, quality rules and release gates found 48 hits. Forty are the harmless phrase "at most". These eight are real:

1. "calibrated confidence threshold" (F3)
2. "Low-confidence scoring" (F6)
3. "treated as signals" (F14)
4. "a usable welcome screen" (4.1 Speed)
5. "No open critical or high security finding" (4.1 Security) and the same words in 5.5 item 4
6. "zero open critical content or security defects" (5.2, Phase 1 exit gate)
7. "the critical-error count reaches 1 confirmed unsafe or false explanation" (5.5 stop rules)
8. "Test sets ... are a large share of expert effort" (5.2)

Also approximate wording in cost lines ("about ₦1,360–₦1,400", "about ₦2,270") and in section 1.1 ("In about five minutes"), where the number is a promise.

## 3. Original constraints

| Constraint | Result | Evidence |
|---|---|---|
| No code, schemas or implementation detail | **Pass** | Zero code fences or backticks in the file. Section 4.5 describes data and contracts in prose. Section 4.2 names stacks, which the framework asks for. |
| Five layers in order | **Fail (Minor)** | Lines 3–12 (approval record and open items) sit before Layer 1. Section 5.5 was added after Open Questions. Layers 1 to 5 and the Reliability Check are otherwise in order. |

## 4. Ranked fixes

| Rank | Issue ID | Severity | Fix | Owner role | Effort |
|---|---|---|---|---|---|
| 1 | A1-Aisha | Blocker | Add guardian-consent feature F20 and age gate at 16 | Product + legal adviser | Large |
| 2 | F1-Femi | Blocker | Rewrite the PRD around your seven decisions | Product | Medium |
| 3 | C4-Chukwudi, A2-Aisha | Blocker | Remove Gemini default; add provider review gate and age-class routing (F22) | Engineering lead + adviser | Medium |
| 4 | C3-Chukwudi | Major | Define each vague threshold with a number and add a severity scale | Product + QA | Small |
| 5 | C1-Chukwudi, C2-Chukwudi | Major | Rebuild 5.4; fix version labels; rewrite the Reliability Check | Product | Small |
| 6 | F3-Femi | Major | Matched 4-item diagnostic and delayed check | Learning design | Medium |
| 7 | F4-Femi | Major | Cut alpha to 2 courses, 20 concepts each; minimal console | Product + engineering | Medium |
| 8 | A4-Aisha | Major | Approved analogy per concept; 0 false laws; 95% fully correct | Learning design | Medium |
| 9 | A3-Aisha | Major | 100-prompt AI behaviour test suite (F23) | AI engineer + QA | Medium |
| 10 | A5-Aisha | Major | Add registration, impact assessment and responsible person | Founder + adviser | Small |
| 11 | F2-Femi | Major | KPI table with starting point, window, data source | Product | Small |
| 12 | F5-Femi | Major | Coverage-rate KPI and unmatched-topic log | Product + data | Small |
| 13 | C5-Chukwudi | Major | Phase 0 spike with named pass lines and fallbacks | AI + web engineers | Medium |
| 14 | B1, B3, B4, B5-Bala | Major | Stage timings; payment channels; keypad; no-data sample lesson | Design + product | Medium |
| 15 | B2-Bala | Minor | Show session data use; battery check | Design | Small |

## 5. Final verdict (version audited): **Not ready to build**

Three Blockers are open: A1-Aisha, F1-Femi, and C4-Chukwudi with A2-Aisha.

**To become ready:**
1. The PRD matches your seven decisions.
2. A written legal opinion confirms the guardian-consent method.
3. One model provider passes a written terms review for 16–17-year-olds, and a measured cost of ₦35 per session or less.
4. All eight vague-word failures are fixed and the Reliability Check is re-run honestly.

## 6. Decisions for me

| # | Decision | Recommendation |
|---|---|---|
| D1 | Guardian verification method | SMS code to the guardian's own number, plus accepting a notice. Have a lawyer confirm it counts as "verified". |
| D2 | Premium validity and rollover | Valid 30 days, no rollover, buying again adds a new 30 days. |
| D3 | Which model provider, and when to lift the Gemini hold | Keep the hold. Pick one provider in Phase 0 after a written terms review. |
| D4 | Minimum age 16 excludes younger SS2/SS3 students | Keep your decision. It matches JAMB's own admission age. Tell users plainly. |
| D5 | Where the analogy sits in the 2 + 3 flow | Start of the mastery check, with the prerequisite button on that screen. |
| D6 | Photo explain-back for handwriting | Not in MVP; revisit after alpha. |
| D7 | Exam-week session boost | Not in MVP; measure demand first. |
| D8 | Coverage-rate target | 60% at alpha exit; confirm with the first 200 uploads. |
| D9 | Notify a guardian when a risk is flagged | Ask a child-safeguarding adviser before building. No automatic notice in MVP. |
| D10 | Source of JAMB/WAEC Mathematics and Physics content | Use official syllabuses as the topic list only. Get written permission before using any past-question text. |
| D11 | Salary funding source (still open from the earlier version) | Name it in writing before Phase 0. |
| D12 | Move ₦500,000 from contingency to legal | Yes, for registration and the adviser. |
