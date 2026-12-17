# Enterprise QI data: decisions needed

From: Shaukat Hassan. Date: 15 Dec 2026.

I have built and checked a first version of the QI data on the real data: 7,606 inpatient stays (1 Jan 2025 to 15 Dec 2026), their ICD-10-CM
diagnoses, all 24 IRF-PAI GG items (admission and discharge value) and RTSS Gait documentation. Everything below is set to a default, so work can
continue. **If I do not hear otherwise by <date>, I will keep the defaults and label the output provisional.** A one-letter reply per question is enough.

## For Dr. Cotton

**1. Children.** 593 of the 7,606 stays (8%) are patients under 18. IRF-PAI is normally adult. Include them?
   (a) include, (b) exclude, (c) include but flag them. *Default: (c).*

**2. Stays not yet discharged.** 237 stays have no discharge yet (most admitted in Nov and Dec 2026). Exclude them?
   (a) exclude, (b) keep. *Default: keep, flagged.*

**3. Transfers to an acute hospital.** 1,206 stays (16%) ended with a transfer to an acute hospital. They have no planned discharge assessment
   (97% of the 550 stays with no discharge value are these). (a) exclude, (b) analyse separately, (c) keep. *Default: keep, flagged.*

**4. Diagnoses.** Each stay has about 36 final diagnoses (the full coded list). The rank 1 final diagnosis is available for 7,439 stays.
   Which diagnosis types do you want (Final, Working, Admitting, Discharge, Reason For Visit)? Is Final rank 1 your primary diagnosis?
   *Default: all types kept; primary = Final rank 1.*

**5. Who is in the census?** All inpatient stays, or only your patients? (No clinician named Cotton exists in the clinician table, so I
   cannot filter by your name; I would need a patient list or a rule.) Date range: now 1 Jan 2025 to 31 Dec 2026. Is that right?

**6. Discharge destination groups.** Current groups: Home (includes home with day rehab, home health, outpatient therapy), Skilled nursing facility,
   Acute hospital, Hospice, Expired, Against medical advice, Other facility. Assisted Living (24 stays) is in "Other facility"; CMS counts
   it as a community setting. Move it to Home?

**7. Windows.** Admission value = first result in the first 3 days; discharge value = last result in the last 3 days. Keep? Where a
   "not attempted" code (07, 09, 10, 88) and a real score (01-06) both exist in the window, prefer the real score?

**8. RTSS.** Gait only for now (data from 3 Mar 2026). ADL/IADL, Upper Extremity and Organ Function only exist from 22 Oct 2026. Include
   them? Include outpatient and day-rehab stays, or inpatient only?

**9. Extra items.** The data also has "Goal" versions of every GG item and the GG0100 prior-functioning items (not in Brian's list). Wanted?

**10. Identifiers.** The tables carry `PERSON_ID`, `ENCNTR_ID` and admit/discharge dates, and no names or MRNs. Which of these does the IRB approval allow?

## For Brian (or whoever covers while he is away)

**A. Admission value for the nine nursing items.** (Eating, Toileting Hygiene, Roll Left and Right, Sit to Lying, Lying to Sitting, Sit to Stand,
   Chair/Bed-to-Chair, Toilet Transfer, Walk 10 Feet.) The Nursing Admission Quality Indicators form and the OT/PT evaluation agree on only 40-52% of
   stays, and nursing more often records "not attempted". Which is the official admission value?
   (a) nursing, (b) OT/PT evaluation, (c) keep both and label the source. *Default: earliest result, which is usually nursing.*

**B. Official forms.** I assume these are the official GG forms: admission = Nursing Admission Quality Indicators, Inpatient OT Evaluation, Inpatient PT
   Examination (with and without UE detail); discharge = Inpatient OT Discharge Note, Inpatient PT Discharge Note. The PT forms are guesses
   from form names. Correct? What is the "Quality Indicator Audit" form (several hundred to 1,500 chosen values)? Does it override the others?

**C. Full comment text.** Free-text comments are cut at 255 characters in `CLINICAL_EVENT` (925 of 24,181 RTSS comments, 3.8%). The blob tables hold only
   pointers. Does the blob feed (Task 1) deliver the full text, and in which table?

**D. Your example.** Your Eating example showed 8,610 rows; your view returns 71,546 for all encounter types in 2025. What filter produced 8,610?

**E. Your view.** `VW_DTA_RESULTS_W_RESULT_VALUE` assumes 3 levels from item to form. Five walking and stair items sit 2 levels down and RTSS cells
   4 levels down, so it returns 0% of those items. I read `CLINICAL_EVENT` directly instead. You may want to fix the view too.

**F. Review.** The plan was that you review before anything goes to Dr. Cotton's container. The build is in `DEV_EDW.QI_SANDBOX`; the README
   (HANDOFF_README.md) lists every object and how each decision is applied.
