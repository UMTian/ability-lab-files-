# Enterprise QI data (Task 2) - briefing for Brian

From: Shaukat Hassan. Date: 15 Dec 2026. Reading time: about 5 minutes. No action is needed before you are back; the build uses defaults and
is labelled provisional.

## In one paragraph

I built a first version of the QI data for Dr. Cotton in `DEV_EDW.QI_SANDBOX` and ran it on the real data: 7,606 inpatient stays (1 Jan 2025 to
15 Dec 2026), their ICD-10-CM diagnoses, all 24 IRF-PAI GG items with an admission and a discharge value, and RTSS Gait documentation. It reads
`sralab_p8810` directly (read-only). I used your workbook for the 24 GG codes and 375 RTSS codes. Nothing has been given to Dr. Cotton's role;
that waits for your review. I need your answers to six questions (section 4), mainly which form is the official admission value.

## 1. What I found in your view `VW_DTA_RESULTS_W_RESULT_VALUE`

The view is right for most items but assumes every result sits three levels below the form (item, grid, section, form). Some do not:

| Shape | Example | Path from the result up to the form | What your view returns |
|---|---|---|---|
| 3 levels | Eating | item, grid, section, form | 99.4-99.8% of a direct read (18 items) |
| 2 levels | Walk 50 Feet, Walk 150 Feet, 1 Step, 4 Steps, 12 Steps | item, "Mobility" section, form (in the PT forms) | 0% |
| mixed | Walk 10 Feet | 2 levels in the PT forms, 3 in the nursing form | 13.5% |
| 4 levels | RTSS cells | cell, "Target 1" row, UltraGrid, section ("Gait Training"), form | about 0% (the code I probed: 21,023 rows against 0) |

Cross-check, 2025, census inpatients only (rows of `QI_CE_RESULTS` against your view): 1 Step 24,648 against 0; 12 Steps 11,347 against 0;
4 Steps 12,106 against 0; Walk 150 Feet 15,946 against 0; Walk 50 Feet with Two Turns 15,951 against 0; Walk 10 Feet 28,477 against 3,844.
Your view also uses an inner join to `ce_coded_result`, so free-text and numeric answers drop out.

What I did instead: read `clinical_event` directly and find the form as the nearest ancestor with `VIEW_LEVEL = 1`, whatever the depth.
The age and numeric-value logic is yours (`alpha_responses` and `reference_range_factor`). Your view stays as my cross-check only.
You may want to apply the same fix to the view itself.

## 2. What was built

Run order and objects are in `HANDOFF_README.md`; the flow is in `QI_SANDBOX_flow_diagrams.md`; the Cerner tables used are in `TABLES_USED_sralab_p8810.md`.

- **Census:** `QI_ENCOUNTER_CENSUS` with flags (under 18, not yet discharged, discharged to an acute hospital) and three views (admission, discharge, destination).
- **Diagnoses:** `QI_DIAGNOSIS` (ICD-10-CM only) and a primary-diagnosis view (Final diagnosis, rank 1: 7,439 stays).
- **GG:** `QI_GG_RAW` (all documented results, 1.19 million), `QI_GG_ADMIT_DISCHARGE` (one value per stay, item and period) and a wide view of 48 columns.
- **RTSS:** `QI_RTSS_RESULTS` and one pivot view per section. Gait only is in scope; the other three sections only have data from 22 Oct 2026.
- **Analysis layer:** `QI_V_ANALYSIS_*` views, where the open decisions are applied by uncommenting a line.

## 3. Findings that matter to you

- **The same GG item is documented many times per stay** (about 7.6 Eating results): Team Conference Note, OT and PT Progress Notes, Nursing Admission Quality
  Indicators, OT Evaluation, OT and PT Discharge Notes. I choose one value per period with a window rule (earliest in the first 3 days; latest in the last 3 days).
- **Nursing and therapy disagree at admission.** The Nursing Admission Quality Indicators form holds 9 items (Eating, Toileting Hygiene, Roll Left and Right,
  Sit to Lying, Lying to Sitting, Sit to Stand, Chair/Bed-to-Chair, Toilet Transfer, Walk 10 Feet). On stays that have both forms, nursing and the OT/PT
  evaluation give the same value on only 40-52% of stays (about 7,100-7,300 stays per item):

  | Item | Same value | Nursing not scored, therapist scored |
  |---|---|---|
  | Toileting Hygiene | 40.1% | 164 |
  | Eating | 43.2% | 49 |
  | Lying to Sitting | 43.7% | 409 |
  | Sit to Lying | 44.6% | 186 |
  | Roll Left and Right | 44.8% | 24 |
  | Chair/Bed-to-Chair | 46.1% | 808 |
  | Sit to Stand | 48.1% | 630 |
  | Toilet Transfer | 49.8% | 1,268 |
  | Walk 10 Feet | 51.6% | 1,628 |

  "Scored" means 1-6; 7, 9, 10 and 88 are stored as numbers but are not scores. The default rule (earliest result) usually picks nursing.
- **Forms that supply the chosen values.** Admission: Nursing Admission Quality Indicators (7,163 stays), Inpatient OT Evaluation (7,074), PT Examination with UE detail
  (4,618), PT Examination (2,403), then small ones (Team Conference Note 424 stays, Quality Indicator Audit 95, PT Quality Indicators Addendum 192, pediatric forms).
  Discharge: PT Discharge Note (6,079 stays), OT Discharge Note (5,812), then Team Conference Note (466), PT Progress Note (178), Quality Indicator Audit (138) and others.
- **Missing discharge values are explained.** 550 discharged stays have no discharge-window value; 535 were discharged to an acute hospital (unplanned transfer).
- **RTSS:** Gait cells come from "Inpatient PT Daily Documentation" (233,643 cells, 2,642 stays), plus Progress and Discharge Notes. 31% of cells hold more than one answer
  (up to 14), so there is one row per answer. 78% of stays overlapping the Gait start (3 Mar 2026) have Gait documentation.
- **Comments are cut at 255 characters** in `clinical_event.result_val` (925 of 24,181 comments, 3.8%). `ce_blob_result` and `ce_blob_summary` hold only pointers and metadata
  (no row for these events); `ce_event_note` has a row for 805 of the 925 but only metadata. I assume the full text is what your Task 1 blob feed brings.
- **Census facts:** 593 stays are under 18, 237 have no discharge yet, 1,206 (16%) went to an acute hospital, 32 stays are over 90 days (longest 321), and 916 of 6,484 patients have
  more than one stay.
- **Data quality:** the joins repeated about 0.07% of GG rows (fixed by keeping one row per saved result and answer); 805 duplicate diagnosis rows were removed.

## 4. Questions for you

**A. Admission value for the nine nursing items.** Which form is official: Nursing Admission Quality Indicators or the OT/PT evaluation? Or keep both with the source labelled?
   Switching is one `SET` line and one `UPDATE` (README, decision D5).

**B. Official forms.** I assumed: admission = Nursing Admission Quality Indicators, Inpatient OT Evaluation, Inpatient PT Examination (with and without UE detail);
   discharge = Inpatient OT Discharge Note, Inpatient PT Discharge Note. The PT forms are guesses from form names. Correct? What is the "Quality Indicator Audit" form
   (it supplies 513 admission and 1,545 discharge values)? Does it override the others?

**C. Full comment text.** Where is the full text of the 255-character comments, and does your blob feed deliver it? What about the 120 truncated comments with no event note row?

**D. Your example.** Your Eating screenshot showed 8,610 rows; your view gives 71,546 for all encounter types in 2025 (28,322 for census inpatients). Which filter produced 8,610?

**E. Your view.** Do you want to fix the three-level assumption in the view itself? The logic I used is in section 2b of the build (steps 2b-1 to 2b-7).

**F. Review.** Please review before anything is granted to Dr. Cotton's role. The questions for Dr. Cotton (children, in-house stays, acute transfers, diagnosis types, census rule,
   grouping, windows, RTSS scope, extra items, identifiers) are in `DECISIONS_FOR_BRIAN_AND_DR_COTTON.md`. You are my route to him.

## 5. How to review in 30 minutes

1. Read `HANDOFF_README.md` sections 1-3.
2. Run `sql/2_QI_validation_checks.sql` against the existing `QI_SANDBOX` objects, section by section. Every query says what a good result looks like.
3. Compare any item with your view yourself: `QI_CE_RESULTS` against `VW_DTA_RESULTS_W_RESULT_VALUE` (the first GG query in the validation file).
4. Open `sql/1_QI_data_build.sql` at section 2b and 3 (steps 2b-1 to 2b-7 and `QI_GG_ADMIT_DISCHARGE`).

Nothing in `sralab_p8810` was changed. To remove everything the build created: `DROP SCHEMA IF EXISTS DEV_EDW.QI_SANDBOX CASCADE;` (check first that the schema holds only `QI_*` objects).
