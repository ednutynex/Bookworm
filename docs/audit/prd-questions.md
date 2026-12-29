QUESTIONS

I'll check the current COREN and CCMAS context first, so my questions target real gaps.

I haven't drafted the PRD yet. As your rules require, these gaps need your answers first. Each has a suggested option, which I'll use only if you accept it.

## Check these first

- **COREN exam scope:** An official COREN page describes a written examination comprising two sections (Engineer in the Society and your area of specialization). A third-party prep site describes a 2-hour CBT of 100 MCQs covering the COREN Act, ethics, contract administration, safety, environmental rules and project management. I haven't confirmed the current format.
- **Quality gate:** Cosine similarity of 0.80 or higher measures closeness in meaning, not correctness. A wrong sign, unit or "not" can still pass. I suggest keeping it as a first filter, then adding numeric and symbolic checks and a claim-support check.
- **Offline-first:** Cloud vision and scoring models need a connection. On-device models would be much weaker and exclude many low-end phones.
- **Five-minute loop:** "Minute 1" needs limits on upload and processing time over a poor network.

## Layer 1: Product snapshot

1. What are the **product name, owners** (names or roles) and **PRD version**? *Suggested: working title, v0.1, dated today.*
2. What are your **team size, budget and target launch date**?
3. Which **primary KPI** and target matter most at 6 months: weekly active learners, loop completion, mastery gain, paid conversion or self-reported course pass rate?

## Layer 2: Users

4. Who is the **launch persona**: 200L–300L students, 400L–500L students or COREN candidates? Do you have any user research?
5. Which **universities** will pilot it? Are polytechnic (HND) students and COREN Technologist candidates excluded?

## Layer 3: Features

6. Where will **past questions** come from (student uploads, lecturer partnerships, licensed banks or original items), and who holds the rights?
7. What is the **COREN module's** scope: regulatory and professional-practice content, EE/ME technical content, or both? Do you have the official syllabus?
8. What **reference material** grounds answers and scoring (CCMAS documents, open textbooks, lecturer notes), and who writes and approves the concept matrices? *Suggested: paid subject experts, starting with 4 courses.*
9. For **audio**, should the app read explanations aloud, transcribe student voice notes, or both? Must it handle Nigerian-accented English or Pidgin?
10. What **mastery score** counts as a pass, and may students retry? *Suggested: 70 out of 100, with 2 retries.*

## Layer 4: Platform, cost and privacy

11. Which **platform** comes first: Android, installable web app, iOS or WhatsApp? What is the lowest-spec phone to support? *Suggested: Android-first with a web app, 3 GB RAM.*
12. What is the **monetization model** (freemium, per-semester pass, data or airtime billing, institutional license), at what naira price?
13. What is the **maximum AI cost** per monthly active user?
14. What must work **offline**? *Suggested: saved lessons, cached analogies and queued submissions; new AI analysis needs a connection.*
15. Do you have **AI vendor** preferences or limits (commercial APIs or self-hosted open models)?

## Layer 5: Scope and risk

16. What goes in the **MVP**? *Suggested: the 5-minute loop for Circuit Theory and Thermodynamics, with the Past-Question Engine and COREN module later.*
17. How should the app handle **suspected live exam or assignment questions**? *Suggested: teach the concept and withhold the final graded answer.*

You can reply by number, such as "1: …, 8: accept". "Undecided" is also fine, and I'll list it under Open Questions. Once you answer, I'll write the full PRD.








1. product name is Bookworm, owners: Sherif, PRD version 1.0, dated today
2. team size: 4–5 Core Builders Now, 6 at Pilot/Scale, budget: ₦10,000,000. No launch date yet
3. the primary KPI that matters most is weekly active learners with durable study engagement as moral compass & retention metric, paired with mastery gain as core learning-value guardrail and paid conversion as commercial sustainability check
4. the primary persona are 200L–300L students, with 400L–500L students as a secondary persona and COREN candidates deferred. no research data yet.
5. no specific pilot universities have been locked in yet. HND and COREN technologists are not part of the current MVP scope.
6. Take Student uploads as Primary source, Original items written by Bookworm's engineering reviewers, Reviewed library Textbooks & course materials. no raw exam dumps. no lecturer partnership.
7. Keep COREN out of the MVP for now. focus on 18+ university students (100L–500L) in Electrical and Mechanical Engineering on core coursework (MTH 101, PHY 101, and up to 8 courses.
8.  treat NUC CCMAS documents as Curriculum & Topic Skeleton, open textbooks as Primary Grounding & Citation Source for Explanations and Scoring, and lecturer notes as contextual and private. paid subject experts writes and approves, starting with 4 courses.
9. Audio should support both reading explanations aloud as primary MVP and transcribing student voice notes. voice-note transcription should be placed behind cost/accuracy checks. it must handle Nigerian-accented English, no pidgin.
10. as suggested
11. web App first Mobile app later(3GB RAM)
12. Freemium (session/monthly cap) as primary launch model. per semester pass as secondary option
13. ₦200–₦300 per monthly active users for free users, ₦900–₦1,100 for paid users
14. as suggested
15. commercial APIs (with strict cost caps, routing/model selection, and data-privacy controls)
16. as suggested
17. as suggested