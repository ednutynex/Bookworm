1 Quote one line from your PRD that, if deleted, would force the agent to guess. What would it guess?:

| \`RETRY\_MAX\_ATTEMPTS=2\` means 2 attempts in total: the first try plus one retry. | 4.2, 4.4 | Retry meaning |

**without the line in quotes above, the agent would write the loop as first try + 2 retries = 3,**

**it will guess additional 2 retries . this will break \*Failure handling — Timeout and retry (TEST LINE)-4.4 which expects only 2 attempts in total**

2 Quote your user journey and your user flow. Explain the difference using your own app.:

**The user journey is a person's experience over time. For example, the path ‘chidinma’ goes through to achieve her goal from signing up to seeing her scores is her journey.**

**While,**

**The user flow ensures the user is taken through the right path as they progress. For example, the screen that appears next after opening the link will be age consent tick, and if the function is not satisfied, the code rejects any other path?**

            **\### 2.2 USER JOURNEY**: quoting 1 out of 6 user journeys

\*\*Journey A: First session, adult (Chidinma)\*\*

1\. Opens the web link, enters her date of birth, sees she is 18 or older, then signs in with an email code, reads the data notice and consents. Her date of birth is discarded; only an 18+ flag and a timestamp are kept.

2\. Selects track, level and course.

3\. Photographs a handwritten AC circuit.

4\. Checks the parsed circuit and equations; corrects one resistor value.

5\. Answers two diagnostic items and sees the missing idea. (Diagnosis ends.)

6\. Reads or listens to the three-sentence analogy.

7\. Taps "I don't get the math/terms", opens the Phasors node and completes it.

8\. Returns and explains the concept in her own words, using the equation keypad.

9\. Sees her score, ideas covered, ideas missed and any misconception.

10\. Answers a two-item post-check; a delayed check is scheduled for day 7.

**\### 3.4 Screens and Flows**

Screens 3, 4 and 5 are inactive in Build v1. Screen 1 enforces the 18+ gate before any email entry.

| Screen | Purpose |

|---|---|

| 1. Welcome and age check | Explain the session; enter date of birth before any email |

| 2. Sign-in and consent | Sign in with an email code; record consent choices |

| 3. Waiting for guardian (inactive in Build v1) | Show status; open the sample lesson |

| 4. Sample lesson (inactive in Build v1) | Pre-made content, no personal data stored |

| 5. Guardian consent page (inactive in Build v1) | Guardian enters SMS code, reads notice, consents, withdraws, deletes or requests export |

| 6. Track and course setup | Choose track, level, course |

| 7. Home | Start a session; due reviews; remaining sessions |

| 8. Capture | Take, choose or paste study material |

| 9. Parse confirmation | Check and correct what was read; confirm topic |

| 10. Diagnostic | Two items and "which part confuses you" |

| 11. Diagnosis result | Show the gap and the next step |

| 12. Analogy | Show analogy, citation, read-aloud, unblock button |

| 13. Prerequisite tree | Locate and repair the missing concept |

| 14. Explain back | Type with keypad or (adults, when released) record |

| 15. Transcript review | Correct a voice transcript |

| 16. Score and feedback | Score, ideas, misconceptions, retry, dispute |

| 17. Post-check and summary | Confirm learning; show data used; schedule review |

| 18. Review queue | Complete due review sets |

| 19. Progress | Mastery status by concept and course |

| 20. Saved and queued | Offline lessons; pending submissions |

| 21. Premium | Compare plans; pay; view status |

| 22. Settings and privacy | Account, consent, export, deletion, reminders |

| 23. Report a problem | Content, score or integrity reports |

| 24. Reviewer queue and editor | Triage, approve, revert, record licence (minimal) |

| 25. Daily KPI export | Download KPI, coverage and cost figures |

**\*\*Core flow:\*\*** Home → Capture → Parse confirmation → Diagnostic → Diagnosis result → Analogy → (Prerequisite tree on request) → Explain back → (Transcript review for voice) → Score → Post-check → Review queue.

**\*\*Stage budget (design allowance, including waiting):\*\*** Diagnosis (screens 8–11): capture and upload 30 s, confirmation 40 s, two diagnostic items 40 s, result 10 s. Mastery check (screens 12, 14, 16, 17): analogy 20 s, explain-back 90 s, score and feedback 40 s, post-check 30 s. A student may exceed the budget; no screen times out or deducts marks. Bookworm does not advertise "5 minutes" until alpha timing meets section 1.4 (Proposed).”

3 Pick one must have feature. Quote it’s done when condition. How would you check it is truly done?

**A ticked box is not enough to show its truly done. It is truly done if evidence uploaded verifies age.**

**\#### F1. Account, 18+ age gate and consent** (**MUST HAVE**)

**“\*\*Done when:\*\***

\- A new adult reaches the capture screen in at most 5 screens, with a median of at most 90 seconds across 10 test users.

\- No upload, recording or AI request is accepted before age eligibility and consent are recorded.

\- Any user under 18 (including ages 15, 16 and 17) is blocked before email entry or account creation, creates 0 accounts and 0 underage consent records, and emits only a redacted non-PII audit event (\`bucket: "UNDER\_18"\`), in 20 of 20 tests. The cooldown record below is the only other server state.

\- For an adult, the stored record holds \`age\_verified\_18\_plus: true\` and a timestamp and has no date-of-birth field, in 10 of 10 tests (Proposed).

\- After a rejected age check, an immediate retry is refused for the cooldown period using server-side state alone, in 10 of 10 tests (Proposed). The cooldown record holds no account, no consent record and no raw identifier (a hashed identifier only), is never written to logs, and expires on its own. Cooldown length and identifier: Q21.

\- Age policy is controlled via configuration flags so future policy updates do not require invasive code changes.

\- Declining optional improvement consent removes no learning feature.”

4 Name two things you kept out of your PRD on purpose. Where does each one live instead, and why?

**I kept under aged signup and usage of copywrite materials out on purpose because of their legal implications and minors’ data handling which requires strict procedures.**

5 Quote your migration rule and your Git rule from agent.md. What could go wrong for your users   without each one?

            **\### Ask Permission First**

\- Stop and ask the user before deleting files/directories, running DB schema changes/migrations on shared/production environments, altering locked PRD decisions (\`docs/bookworm\_prd\_v1\_4.md\` §1.2), or editing \`.env\`/deploy config.

**\### Never Push Secret Keys**

\- Check staged changes (\`git diff --cached\`) before any commit or push; abort immediately if secrets, keys, tokens, or \`.env\` files are present.

6 Name one conflict your conflict audit found. Which file owns that topic now, and why that file?

**Environment variable names were repeated in \`AGENTS.md\` Layer 3 instead of pointing to \`bookworm\_prd\_v1\_3.md\` §4.2.**

            **The PRD still retains the file. AGENTS.md must point to the PRD, never copy from it**

7 Pick one skill. Explain its load when and skip when lines. What happens to your tokens if those lines are removed?

            **Bookworm-ai-calls:**

**“Load When: a feature needs the model to parse, generate or score, or a task changes how calls fail, retry or return errors.” The Model is called when its needed to break down concepts, analyse and score.**

**“Skip When: the task never calls the model, or only uses a result that is already validated.” Model is skipped when its not needed**

8 Describe the non-happy path your sensitive skill handles. Walk through what the user sees.

9 Why is agent.md in the root folder and not in docs?

**AGENT.md is in the root folder because coding agents scan the root folder first. Putting it there ensures its loaded first and its rules obeyed before any other instruction is processed**

10 Use the tailor shop analogy. In your project, what is the customer's order, what are the shop rules, and what is one sewing recipe?

            Customer’s order: bookworm\_prd\_v1\_4.md

            Shop rule: AGENTS.md

            Sewing recipe: All the skills in skill folder

11 Name one decision where you chose differently from what the AI suggested. Why did you choose that?

12 Compare your idea note from Step 1 with your final PRD. Name two things that changed and why.