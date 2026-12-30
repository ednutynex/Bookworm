> **SUPERSEDED (29 December 2026):** Historical debate log only. For age-gate, level-scope, and DOB storage rules, [`docs/bookworm_prd_v1_4.md`](../bookworm_prd_v1_4.md) (100L–500L included; adult DOB discarded after check → `age_verified_18_plus: true` + timestamp) is the single source of truth.

## three Fixes from the debate that I accepted
1. Guardian consent and age gate at 16 (A1-Aisha): added as F1 and F20.
    accepeted AI's decision to include guardian consent due to Nigerian NDPA law in respect of minors' data privacy handling. but this was later dropped to allow only adults to signup.
2. One expert-approved analogy per concept (A4-Aisha): the AI only fills in the student's values, with no false law, sign or unit in the monthly sample.**
    Acceopted to avoid the AI from hallucinating facts and generate ambiguous distracters, extra safeguards ensures only expert-approved items reach students.
3. Coverage rate measure (F5-Femi): tracks how many submissions match an approved concept, and logs the unmatched topics. The 60% target itself is still open (Q8).


## One suggestion I rejected
1. to allow under 18 sign-in with parental guardian consent.: 
 I replaced it with a signup page that confirms age: exclude 100 level students and add an 18 or older tick at signup


## One assumption AI made that i replaced##
1. The AI had assumed that in a student's birthday month, the younger age applies until the month ends because only month and year were stored but I decided to store the full date of birth, so age class changes on the actual dates.