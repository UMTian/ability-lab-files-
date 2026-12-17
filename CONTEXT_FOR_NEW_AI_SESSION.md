# Context file: Enterprise QI data build (to resume in a new chat)

Upload this file together with the rest of the zip (at least `sql/1_QI_data_build.sql` and `HANDOFF_README.md`), then paste the starter message in section 9.
Written 15 Dec 2026 at the end of the first working session. Everything below was verified in the session unless it says "assumed" or "not run".

## 1. The person and the situation

- The user is **Shaukat Hassan ("Shauk")**, a data engineer at a rehab hospital. Cerner Millennium data is in Snowflake. He runs every query himself and pastes the results back;
  the assistant has **no Snowflake access**, so nothing it writes is run until he runs it.
- He prefers: plain English, a clear "what is clear and what is still open" answer, step-by-step guides, copy-ready SQL, and ready-to-send messages. He asks the assistant to say
  directly if something is not confirmed.
- **Task 2, "QI Data", for Dr. James Cotton** (Research and Quality Improvement), assigned by **Brian Naoe**, who wrote the view `DEV_EDW.SQL_CODE_BASE.VW_DTA_RESULTS_W_RESULT_VALUE`,
  hosts the meeting, owns Task 1 (blob feeds) and is the **only route to Dr. Cotton**. Brian was **on leave on 15 Dec 2026** and had not answered a message sent on 14 Dec.
  Kavita owns the separate Sonoma project.
- Privacy handling: no names or MRNs in any script or message. `PERSON_ID` and `ENCNTR_ID` are kept and flagged for IRB confirmation. The meeting agreed that Brian reviews before
  anything is given to Dr. Cotton's container; nothing has been granted.

## 2. Deliverables (Brian's workbook `Dr._Cotton_Blob__QI_Task_list.xlsx`)

1. Admission census, discharge census, discharge destination. 2. ICD-10-CM diagnoses for the census. 3. IRF-PAI GG items (24 codes; admission and discharge value).
4. RTSS documentation (Gait first; ADL/IADL, Upper Extremity, Organ Function optional; 375 event codes).

## 3. State of the work

- Built in `DEV_EDW.QI_SANDBOX` and **run and validated on 15 Dec 2026** by the user (before the v1.0 additions): census, diagnoses, GG items, RTSS Gait.
- **v1.0 additions never run:** census flags (`is_pediatric`, `is_in_house`, `is_acute_transfer`), `QI_REF_GG_FORMS.priority` with `SET gg_use_form_priority`, and the `QI_V_ANALYSIS_*`
  views (section 4e). They parse in sqlglot's Snowflake dialect only. The user must re-run from section 1 and then section 5 of `sql/2_QI_validation_checks.sql`.
- Design: read `clinical_event` directly (section 2b, seven small tables because a single statement timed out at 7+ and 11+ minutes), find the form as the nearest ancestor with
  `VIEW_LEVEL = 1`, then build the census, diagnoses, GG and RTSS tables from `QI_CE_RESULTS`. Details: `HANDOFF_README.md`, `TABLES_USED_sralab_p8810.md`, `QI_SANDBOX_flow_diagrams.md`.
- The build script is **generated** from `generator_not_needed_to_run/template_build.sql` + `build_sql.py` (the generator reads Brian's workbook; its paths are the original sandbox paths).
  For small edits, edit `sql/1_QI_data_build.sql` directly.

## 4. Key verified facts (15 Dec 2026)

- Census: 7,606 inpatient stays (`ENCNTR_TYPE_CD = 309308`), admitted 1 Jan 2025 to 15 Dec 2026; 7,369 discharged, 237 not yet; 593 under 18 (483 patients); 32 stays over 90 days (max 321);
  916 of 6,484 patients have more than one stay; average stay about 21 days. 1,206 stays (16%) discharged to an acute hospital.
- Disposition grouping (`discharge_destination_group`): Home 5,279; Acute hospital 1,206; Skilled nursing facility 673; Other facility 190; Against medical advice 9; Expired 6; Hospice 6.
- Diagnoses: 99.9% of stays have an ICD-10-CM code; types Final, Working, Admitting, Discharge, Reason For Visit; Final has about 36 rows per stay and rank (`diag_priority`) 1..112,
  so Final rank 1 = primary diagnosis (7,439 stays; 166 stays have no Final diagnosis, 144 of them not yet discharged). 805 duplicate rows were removed.
- Brian's view vs a direct read (2025, census inpatients): 18 GG items match at 99.4-99.8%; 1 Step, 4 Steps, 12 Steps, Walk 150 Feet, Walk 50 Feet with Two Turns return **0%** (they sit two levels
  below the form, not three); Walk 10 Feet 13.5%; RTSS cells (four levels deep) about 0%.
- GG scale: 1-6 are scores; 7 refused, 9 not applicable, 10 and 88 not attempted are stored as numbers but are not scores.
- GG documented about 7.6 times per stay across many forms. Admission values come mostly from Nursing Admission Quality Indicators (9 items) and Inpatient OT Evaluation /
  PT Examination forms; discharge values from Inpatient PT and OT Discharge Notes. **Nursing and OT/PT evaluation agree on only 40-52% of stays** for the nine nursing items.
- 550 discharged stays have no discharge value; 535 of them went to an acute hospital (expected).
- RTSS: Gait from 3 Mar 2026, the other three sections from 22 Oct 2026. Source forms: Inpatient PT Daily Documentation (233,643 cells, 2,642 stays), PT Progress and Discharge Notes.
  31% of cells hold more than one answer (up to 14). 78% of stays overlapping the Gait start have Gait data.
- Free-text comments are cut at 255 characters (925 of 24,181, 3.8%); `ce_blob_result`, `ce_blob_summary` and `ce_event_note` hold only pointers or metadata. Full text location unknown (probably Task 1).
- Duplicates: 0.07% of GG rows were repeated by joins; fixed by keeping one row per saved result and answer (latest form save).

## 5. Mistakes already made (do not repeat)

- `code_value_display` must be called as `DEV_EDW.SQL_CODE_BASE.code_value_display(...)`. Unqualified fails inside `QI_SANDBOX`.
- `DISCH_TO_LOCTN_CD` is filled but blank; use `DISCH_DISPOSITION_CD`.
- Status 34 is Altered and 35 is Modified (the build keeps 25, 34 and 35).
- A single statement over all of `clinical_event` times out; keep the staged design.
- Session variables (`SET ...`) only live in the worksheet session; rerun them after reconnecting.
- `qi_end` default is 2027-01-01 so 2026 RTSS data is included.
- A semicolon inside a string literal breaks simple splitters; none are left in the scripts.

## 6. Open decisions (D1-D12)

Full table with how to apply each answer is in `HANDOFF_README.md` section 4; the questions to send are in `DECISIONS_FOR_BRIAN_AND_DR_COTTON.md`. In short: under-18 stays, in-house stays, acute transfers,
diagnosis types and primary, official admission form (nursing or OT/PT), official forms list (PT forms are guesses; what is the "Quality Indicator Audit" form), discharge grouping (Assisted Living),
census rule and date range (no clinician named Cotton exists in `PRSNL`), windows (3 days) and "prefer a real score", RTSS scope, "Goal" and GG0100 items, identifiers allowed by the IRB, full comment text.

## 7. Pending actions

1. User re-runs the build from section 1 and the new section 5 validation; reports any error text.
2. Get answers through Brian (or a cover) and Dr. Cotton; apply each as listed in the README.
3. Brian reviews; then and only then grant access to Dr. Cotton's role (`GRANT` is commented in the build).
4. Optional improvements: fix Brian's view for the two- and four-level shapes; add "Goal" and GG0100 items once Brian supplies the event codes.

## 8. Things the assistant must not assume

- That anything in section 3 marked "never run" works. That the user's Snowflake objects match this file if he has changed the scripts since. That Brian's answers match the defaults.
  That the PT form names in `QI_REF_GG_FORMS` are the official ones (they are guesses).

## 9. Starter message for a new chat

"I am continuing the Enterprise QI data build for Dr. Cotton. I have attached the project folder (README, build script, validation script and this context file). Please read
`CONTEXT_FOR_NEW_AI_SESSION.md` and `HANDOFF_README.md` first. The current step is: I re-ran the build from section 1 [and section 5 of the validation script] and the result is: <paste results or errors>.
Please tell me what is clear, what is still open, and what to do next."
