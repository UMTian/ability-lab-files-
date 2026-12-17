# Enterprise QI data build - handoff (15 Dec 2026)

Owner: Shaukat Hassan. Requestor: Dr. James Cotton (Research + Quality Improvement). Review and sign-off: Brian Naoe (on leave on 15 Dec 2026).
Data: Cerner tables in `sralab_db.sralab_p8810`. Output: schema `DEV_EDW.QI_SANDBOX`.

## 1. Where things stand

A baseline of Task 2 "QI Data" is **built and validated** on the real data. It is not final: twelve decisions (D1-D12 below) are still open
and need Brian or Dr. Cotton. Each decision is a flag, a `SET` variable, a reference-table row, or a commented line in section 4e of the build
script, so an answer changes a few lines, not the design. Until they answer, treat every output as **provisional**.

What exists (all in `DEV_EDW.QI_SANDBOX`):

| Deliverable | Objects | State on 15 Dec 2026 |
|---|---|---|
| Admission census, discharge census, discharge destination | `QI_ENCOUNTER_CENSUS` (table), `QI_V_ADMISSION_CENSUS`, `QI_V_DISCHARGE_CENSUS`, `QI_V_DISCHARGE_DESTINATION` | 7,606 inpatient stays, admitted 1 Jan 2025 to 15 Dec 2026, one row per stay |
| ICD-10-CM diagnoses | `QI_DIAGNOSIS`, `QI_V_ANALYSIS_DIAGNOSIS`, `QI_V_ANALYSIS_PRIMARY_DIAGNOSIS` | 99.9% of stays have a code; primary diagnosis (Final, rank 1) for 7,439 stays |
| IRF-PAI GG items (24), admission and discharge value | `QI_GG_RAW`, `QI_GG_ADMIT_DISCHARGE`, `QI_V_GG_WIDE`, `QI_V_ANALYSIS_GG_WIDE`, `QI_V_ANALYSIS_GG_LONG` | all 24 items present; about 1.19 million documented results |
| RTSS documentation (Gait in scope) | `QI_RTSS_RESULTS`, `QI_V_RTSS_*_BY_TARGET`, `QI_V_ANALYSIS_RTSS` | Gait only; 2,643 stays, about 240,000 documented cells |

Researchers should query the `QI_V_ANALYSIS_*` views. Those are where decisions D1-D4 are applied.

## 2. How to run it

1. Open `sql/1_QI_data_build.sql` in a Snowsight worksheet. Run **one statement at a time**, top to bottom. The `SET` lines at the top
   are session variables: they must be run in the same worksheet session as the statements that use them (run them again after reconnecting).
2. Section 2b (result extract, steps 2b-1 to 2b-7) is the heavy part. Use a **Medium or larger warehouse**. If a statement times out, run
   `ALTER SESSION SET STATEMENT_TIMEOUT_IN_SECONDS = 7200;` first. At the first attempt a single statement ran for more than 7 minutes and
   failed, which is why 2b is split into small tables.
3. After each section run the matching part of `sql/2_QI_validation_checks.sql`. Every query there says what a good result looks like.
4. Sanity numbers from 15 Dec 2026 (they grow as new stays arrive): census 7,606; wide GG view 7,606; `QI_DIAGNOSIS` about 329,000 rows;
   `QI_GG_RAW` about 1.19 million rows; RTSS cells about 240,000.

## 3. What was found (the reasons behind the design)

- **Brian's view `VW_DTA_RESULTS_W_RESULT_VALUE` misses data.** It assumes every result sits 3 levels below the form (item, grid, section, form).
  Five walking and stair items sit 2 levels down (0% returned), Walk 10 Feet is mostly lost (13.5% for inpatients), and RTSS cells sit
  4 levels down (about 0% returned). The other 18 GG items match a direct read at 99.4-99.8%. The build therefore reads `CLINICAL_EVENT`
  directly (section 2b) and finds the form as the nearest ancestor with `VIEW_LEVEL = 1`. Brian's view is used only as a cross-check.
- **GG codes 7, 9, 10 and 88** (refused, not applicable, not attempted for environmental or medical reasons) are stored as numbers.
  Only **1-6 are scores** (`is_scored`).
- **The same GG item is documented many times per stay** (about 7.6 Eating results per stay): Team Conference Note, OT / PT Progress Notes,
  Nursing Admission Quality Indicators, OT Evaluation, OT / PT Discharge Note, and others. Admission and discharge values are chosen by a window
  rule (default: earliest result in the first 3 days, latest result in the last 3 days).
- **Nursing and therapy disagree at admission.** For the nine items on the Nursing Admission Quality Indicators form, nursing and the
  OT/PT evaluation agree on only 40-52% of stays. Which form is official is decision D5.
- **Missing discharge values are expected.** 550 discharged stays have no discharge value; 535 of them (97%) were transferred to an acute hospital.
- **RTSS cells can hold several answers** (31% hold more than one, up to 14). One row per answer in `QI_RTSS_RESULTS`; the pivot views join the answers with ` | `.
- **RTSS dates:** Gait from 3 Mar 2026; ADL/IADL, Upper Extremity and Organ Function from 22 Oct 2026. The source form is "Inpatient PT Daily Documentation"
  (also Progress and Discharge Notes). 78% of stays overlapping the Gait start have Gait documentation.
- **Free-text comments are cut at 255 characters** in `CLINICAL_EVENT` (925 of 24,181 comments, 3.8%). `CE_BLOB_RESULT` and `CE_BLOB_SUMMARY` hold only
  pointers and metadata; `CE_EVENT_NOTE` has a row for 805 of the 925 but only metadata. The full text is probably what Brian's Task 1 (blob feeds) delivers.
- **Duplicates:** the joins repeated about 0.07% of GG rows. Fixed by keeping one row per saved result and answer. 20 results linked to two saves of
  the same form keep the latest save. 805 duplicate diagnosis rows were removed the same way.
- **Census facts:** 593 stays are under 18 (483 patients); 237 stays have no discharge yet; 32 stays exceed 90 days (longest 321);
  916 of 6,484 patients have more than one stay; 1,206 stays (16%) were discharged to an acute hospital.
- **Mistakes already made and fixed (do not repeat):** `CODE_VALUE_DISPLAY` exists in several schemas and must be called as
  `DEV_EDW.SQL_CODE_BASE.code_value_display(...)`; `DISCH_TO_LOCTN_CD` is filled but blank, so destination comes from `DISCH_DISPOSITION_CD`;
  status 34 is "Altered" and 35 is "Modified" (all of 25, 34, 35 are kept).

## 4. Open decisions and how to apply each answer

Send `DECISIONS_FOR_BRIAN_AND_DR_COTTON.md` to whoever can answer. After an answer comes back, find the row, make the change, re-run only what is listed.
Session variables (`SET ...`) must be run in the same worksheet as the statement you re-run.

| # | Decision | Who | Default now | To apply the answer | Re-run |
|---|---|---|---|---|---|
| D1 | Include the 593 stays of patients under 18? | Cotton | included | In `QI_V_ANALYSIS_CENSUS` remove `--` from `AND NOT is_pediatric` | only that view |
| D2 | Exclude the 237 stays with no discharge yet? | Cotton | included | Remove `--` from `AND NOT is_in_house` | only that view |
| D3 | Exclude or separate the 1,206 discharges to an acute hospital? | Cotton | included | Remove `--` from `AND NOT is_acute_transfer` (or filter on the flag in analysis) | only that view |
| D4 | Which diagnosis types? Is Final rank 1 the primary diagnosis? | Cotton | all types kept; primary view uses Final rank 1 | Remove `--` and set the list in `QI_V_ANALYSIS_DIAGNOSIS` | only that view |
| D5 | Admission value: nursing form or OT/PT evaluation? | Brian | earliest result in the window (usually nursing) | `SET gg_use_form_priority = 1;` then `UPDATE QI_REF_GG_FORMS SET priority = 3 WHERE powerform_name = 'Nursing Admission Quality Indicators';` (to prefer therapy) | statement `QI_GG_ADMIT_DISCHARGE` only |
| D6 | Official GG forms (allow-list)? Role of the "Quality Indicator Audit" form? PT forms in the list are guesses | Brian | any form | Edit rows in `QI_REF_GG_FORMS`, `SET gg_form_filter = 1;` | `QI_GG_ADMIT_DISCHARGE` only |
| D7 | Discharge destination grouping (Assisted Living counted as "other facility"; "Home" includes home with day rehab, home health, outpatient therapy) | Cotton | as in the `CASE` in `QI_ENCOUNTER_CENSUS` | Edit the `CASE`, re-run section 1 (census table and the 3 views); nothing else depends on the group | section 1 |
| D8 | Census rule: all inpatients, or only Dr. Cotton's patients? Date range? (No clinician named "Cotton" exists in `PRSNL`.) | Cotton | all inpatients, 1 Jan 2025 to 31 Dec 2026 | Change `SET qi_start` / `qi_end`, or add the patient filter marked `[CONFIRM]` in the census CTE | **rebuild everything** from section 1 |
| D9 | Windows: admission = first 3 days, discharge = last 3 days; prefer a real score over "not attempted"? | Cotton / Brian | 3 and 3; no preference | `SET gg_admit_days`, `gg_disch_days`, `gg_prefer_scored` | `QI_GG_ADMIT_DISCHARGE` only |
| D10 | RTSS scope: other sections (ADL/IADL, Upper Extremity, Organ Function)? Outpatient and day rehab too? | Cotton | Gait only; inpatient stays only | `UPDATE QI_REF_RTSS_EVENT_CODES SET in_scope = TRUE WHERE rtss_section = '<name>';` (all 375 codes are already extracted) | `QI_RTSS_RESULTS` and the RTSS views |
| D11 | "Goal" versions of the GG items and GG0100 prior-functioning items wanted? | Cotton, then Brian for the event codes | not included | Needs the event codes from Brian: add them to `QI_REF_GG_ITEMS` and to the code list in step 2b-1; use `QI_V_ANALYSIS_GG_LONG` for the new items (the wide view has fixed columns) | 2b from step 1 (slow), then section 3 |
| D12 | Full text of long comments; which identifiers and dates the IRB allows (`PERSON_ID`, `ENCNTR_ID`, dates) | Brian (blob feed), Cotton / IRB | comments cut at 255 characters; identifiers included | none yet; if identifiers are not allowed, remove them in a de-identified view | views only |

The question sheet numbers things differently (Dr. Cotton 1-10, Brian A-F). Mapping: D1 = Cotton 1; D2 = Cotton 2; D3 = Cotton 3; D4 = Cotton 4;
D5 = Brian A; D6 = Brian B; D7 = Cotton 6; D8 = Cotton 5; D9 = Cotton 7; D10 = Cotton 8; D11 = Cotton 9; D12 = Brian C and Cotton 10.
Brian D, E and F are extra questions (his example, his view, the review).

Also ask Brian: what filter produced the 8,610-row Eating example on his screenshot (his view returns 71,546 for all encounter types in 2025).

## 5. Files

| File | Purpose |
|---|---|
| `CONTEXT_FOR_NEW_AI_SESSION.md` | Upload this to a new chat to resume: situation, verified facts, mistakes to avoid, pending actions, and a starter message. |
| `PROJECT_BACKGROUND_AND_STATUS.md` | Who is who, what the meeting agreed, how the work went, what is untested, and a paragraph for your manager. |
| `TABLES_USED_sralab_p8810.md` | Which Cerner tables and columns the build reads, what each is for, how they join, and the code values it depends on. |
| `QI_SANDBOX_flow_diagrams.md` | Three flow diagrams as text (overall flow, the 7-step result extract, where each decision is applied). Renders in GitHub, VS Code and Notion. |
| `sql/1_QI_data_build.sql` | The build. Self-contained: no other file is needed to run it. |
| `sql/2_QI_validation_checks.sql` | Checks after each section, with what a good result looks like. |
| `sql/3a` to `3e` | The investigation queries that produced the findings above (column checks, follow-ups 1-4). Not needed to run the build. |
| `generator_not_needed_to_run/` | Python and template that generated the build script from Brian's workbook (24 GG codes and 375 RTSS codes). Only needed to add GG or RTSS codes in bulk. |
| `BRIEFING_FOR_BRIAN.md` | Five-minute briefing for Brian: what was built, what was found in his view, the data findings, and his six questions. |
| `DECISIONS_FOR_BRIAN_AND_DR_COTTON.md` | One page to send. Reply format: a letter per question. |

## 6. Promotion and sharing

The meeting agreed that Brian reviews the work before it is treated as a standard, and that Dr. Cotton gets a view-only sandbox. Do not grant
Dr. Cotton's role access (`GRANT SELECT` at the end of the build, left commented) until Brian has reviewed. The scripts contain no names or MRNs;
`PERSON_ID` and `ENCNTR_ID` are included and need IRB confirmation (D12).

## 7. If something breaks

- `SQL compilation error ... invalid identifier`: a table was not built yet or was dropped. Re-run the section that creates it.
- A statement runs for more than 5 minutes in section 2b: check the warehouse size; send the query profile to whoever supports the build.
- Counts differ a lot from section 3: new stays arrive daily, so counts grow; a drop is not normal. Re-run validation query for the section.
- To start over: `DROP SCHEMA IF EXISTS DEV_EDW.QI_SANDBOX CASCADE;` (only if the schema holds only `QI_*` objects; check with `SHOW OBJECTS IN SCHEMA DEV_EDW.QI_SANDBOX;`), then run the build again.
