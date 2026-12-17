# Enterprise QI data - background, history and status update

Written 15 Dec 2026 so the work can be picked up by anyone without the chat that produced it.

## 1. Background

- **Who:** Shaukat Hassan (data engineer, builds this). Brian Naoe (author of the view `VW_DTA_RESULTS_W_RESULT_VALUE`; host of the planning meeting; owns Task 1, the blob feeds;
  the only route to Dr. Cotton; on leave on 15 Dec 2026). Dr. James Cotton (Research and Quality Improvement; the requestor). Kavita owns the separate Sonoma project.
- **The task:** Task 2, "QI Data", for Dr. Cotton, from Brian's workbook `Dr._Cotton_Blob__QI_Task_list.xlsx`: (1) admission census, discharge census, discharge destination;
  (2) ICD-10-CM diagnoses; (3) IRF-PAI GG items (24 items, admission and discharge performance); (4) RTSS documentation (Gait first; ADL/IADL, Upper Extremity, Organ Function optional).
- **What the meeting agreed:** the data is already in Snowflake, so this is queries, not ETL. Build a shared base with per-project views and a sandbox for Dr. Cotton's
  container, and have Brian review before anything is treated as a standard.
- **Source data:** Cerner Millennium tables in `sralab_db.sralab_p8810`, queried read-only. Output schema: `DEV_EDW.QI_SANDBOX`.
- **Not in the package, because they are your own files:** Brian's workbook, the meeting transcript, and Brian's view definition. The generator in
  `generator_not_needed_to_run/` needs the workbook only to regenerate the build script, which you do not need to do.

## 2. How the work went (so the reasoning is traceable)

1. Read the meeting transcript, Brian's workbook, his view definition and his Teams message (GG items are a main QI deliverable).
2. Wrote the first build and validation scripts, then queries to confirm every assumed column and to answer open questions from the data (14 Dec).
   Result: every table and column exists; `DISCH_TO_LOCTN_CD` is filled but blank, so destination comes from `DISCH_DISPOSITION_CD`; the vocabulary name is exactly `ICD-10-CM`.
3. Follow-up checks (14-15 Dec) found why Brian's view loses data: its fixed three-level path (see `BRIEFING_FOR_BRIAN.md`). Rebuilt the extract to read `clinical_event` directly.
4. First run of the new extract timed out after more than 7 minutes as one view; it then ran for 11 minutes as one table. Split into 7 small tables; it now runs.
5. Validated on the real data (15 Dec): census 7,606; all 24 GG items present; RTSS multi-select confirmed; found duplicates (0.07%), the nursing-versus-therapy disagreement,
   the explained discharge gaps, the truncated comments. Fixed the duplicates.
6. Version 1.0: added flags and an analysis layer so each open decision is a one-line change.

Files `sql/3a` to `3e` are the queries behind steps 2-5.

## 3. Status on 15 Dec 2026

Built and validated: census, diagnoses, GG items, RTSS Gait. **Not yet run:** the version 1.0 additions (census flags, `QI_REF_GG_FORMS.priority`, `gg_use_form_priority`
and the `QI_V_ANALYSIS_*` views). They parse as valid Snowflake SQL, but the first run on the real data is still to come: re-run from section 1, then section 5 of
`sql/2_QI_validation_checks.sql`. Every other result in the README comes from the run before those additions.

Waiting on: the twelve decisions D1-D12 (README section 4), through Brian.

## 4. Update you can give your manager

"The QI data build is working end to end on the real data: 7,606 inpatient stays from January 2025, their diagnoses, all 24 GG functional items with an admission and discharge
value, and the new RTSS gait documentation. The existing view misses six of the 24 GG items and nearly all RTSS data because of how it reads the form structure, so I read the
source tables directly and cross-checked against the view (99%+ agreement where the view works). I found that nursing and therapy admission scores agree on only about 40-52% of stays, so
which form is the official admission value is a clinical decision for Brian and Dr. Cotton, not a technical one. Brian is on leave, so I have documented everything, set safe defaults, and
labelled the output provisional; I need either a cover for Brian or a direct line to Dr. Cotton for ten questions (children, in-house stays, acute transfers, diagnosis types, census
rule and others). Nothing has been given to Dr. Cotton's team yet; it waits for Brian's review."

## 5. If you hand this to someone else

Start with `HANDOFF_README.md`. Then `BRIEFING_FOR_BRIAN.md` for the technical findings and `DECISIONS_FOR_BRIAN_AND_DR_COTTON.md` for the questions that block the final version.
