# Source tables used by the Enterprise QI build

Source database and schema: `sralab_db.sralab_p8810` (Cerner Millennium data in Snowflake). All access is **read-only**: the build only
selects from these tables. Everything it creates is in `DEV_EDW.QI_SANDBOX`. Column existence was confirmed on 14 Dec 2026
(`sql/3a_checks_columns_and_questions.sql`).

## 1. Tables the build reads

| Table | What it holds | Columns the build uses | Used for (build step) |
|---|---|---|---|
| `encounter` | One row per visit | `encntr_id`, `person_id`, `encntr_type_cd` (309308 = Inpatient), `inpatient_admit_dt_tm`, `reg_dt_tm`, `disch_dt_tm`, `disch_disposition_cd`, `active_ind` | Census (section 1): which stays, admit and discharge dates, length of stay, discharge destination. Also the age base date in the result extract (2b-7) |
| `person` | One row per patient | `person_id`, `abs_birth_dt_tm`, `sex_cd`, `name_full_formatted`, `active_ind` | Age at admission and sex (census). The name is used only to drop test patients (names containing ZZZ or TEST); it is not copied into any output |
| `diagnosis` | Diagnoses recorded on a stay | `diagnosis_id`, `encntr_id`, `nomenclature_id`, `diag_type_cd`, `diag_priority`, `diag_dt_tm`, `active_ind`, `end_effective_dt_tm` | `QI_DIAGNOSIS` (section 2): type (Final, Working, Admitting, Discharge, Reason For Visit) and rank |
| `nomenclature` | Dictionary of codes and terms | `nomenclature_id`, `source_identifier` (the ICD-10-CM code), `source_string` (description), `source_vocabulary_cd`, `short_string`, `active_ind`, `end_effective_dt_tm` | Section 2: turns `nomenclature_id` into an ICD-10-CM code, keeps only vocabulary "ICD-10-CM". Step 2b-6: the answer text behind coded results |
| `clinical_event` | Every charted result and its parents (the core of PowerForm data) | `event_id`, `parent_event_id`, `event_cd`, `task_assay_cd`, `view_level`, `result_status_cd`, `valid_until_dt_tm`, `event_end_dt_tm`, `performed_dt_tm`, `verified_dt_tm`, `result_val`, `event_title_text` | Section 2b: step 1 reads the GG and RTSS results (399 event codes); steps 2-3 walk up the parents (up to 5 levels) to the form root, the nearest ancestor with `view_level = 1` |
| `dcp_forms_activity_comp` | Links a saved PowerForm to the events it contains | `parent_entity_id` (the form root `event_id`), `dcp_forms_activity_id` | Step 2b-4: result to saved form |
| `dcp_forms_activity` | One row per saved PowerForm | `dcp_forms_activity_id`, `encntr_id`, `description` (form name), `form_status_cd`, `active_ind` | Step 2b-4: encounter and form name for each result. Form status 25, 34, 35 only |
| `ce_coded_result` | The selected answer of a coded result (one row per selected answer) | `event_id`, `nomenclature_id`, `descriptor`, `valid_until_dt_tm` | Step 2b-5: the answer text (for example "Independent - ... - 06"); more than one row per event means a multi-select answer |
| `alpha_responses` | Numeric value assigned to each coded answer | `nomenclature_id`, `result_value`, `reference_range_factor_id`, `active_ind`, `end_effective_dt_tm`, `active_status_dt_tm` | Step 2b-6: turns an answer into its number (06 becomes 6; 88 stays 88) |
| `reference_range_factor` | Age and sex ranges for those numeric values | `reference_range_factor_id`, `task_assay_cd`, `age_from_minutes`, `age_to_minutes`, `sex_cd`, `active_ind`, `end_effective_dt_tm`, `updt_dt_tm` | Step 2b-6: picks the right numeric row for the assay, age and sex (same logic as Brian's view) |

Filters applied on every read: only valid rows (`valid_until_dt_tm >= CURRENT_TIMESTAMP()`, `active_ind = 1`, `end_effective_dt_tm >= CURRENT_TIMESTAMP()`).
Result status in 25 (Auth/Verified), 34 (Altered), 35 (Modified).

## 2. How the tables connect

```
person ---- encounter ---- dcp_forms_activity ---- dcp_forms_activity_comp
 (age, sex)  (the stay)       (saved form,            (parent_entity_id)
                               form name)                     |
                                                               | = event_id of the form root
                                                               v
clinical_event  (result, view_level 1)  ->  parent(s), view_level 0  ->  form root, view_level 1
        |
        +-- ce_coded_result (answer text, one row per answer) -- nomenclature
        |                                       |
        |                      alpha_responses + reference_range_factor  (numeric value of the answer)

encounter ---- diagnosis ---- nomenclature  (ICD-10-CM code and description)
```

## 3. Tables read only while investigating (not used by the build)

| Table | Why it was read |
|---|---|
| `prsnl`, `encntr_prsnl_reltn` | To look for a clinician named Cotton, for a census by physician. None found, so the census rule is an open question |
| `ce_blob_result`, `ce_blob_summary`, `ce_event_note` | To find where full free-text comments are stored (comments are cut at 255 characters in `clinical_event.result_val`). They hold only pointers and metadata; the text is not in them |
| `encounter`, `diagnosis` (`DESCRIBE`) | Column checks. `encounter.disch_to_loctn_cd` was checked and found filled but blank, so it is not used |
| `information_schema.tables` and `.columns` of `sralab_db` | To list candidate long-text tables and columns |

## 4. Other objects outside `sralab_p8810`

| Object | Role |
|---|---|
| `DEV_EDW.SQL_CODE_BASE.code_value_display(code)` | Function that turns a Cerner code value into its display text (sex, disposition, diagnosis type, vocabulary, event name). It exists in several schemas; the build always calls this copy by its full name |
| `DEV_EDW.SQL_CODE_BASE.VW_DTA_RESULTS_W_RESULT_VALUE` | Brian's view. **Not used by the build.** Used only in validation to compare row counts item by item |
| Brian's workbook `Dr._Cotton_Blob__QI_Task_list.xlsx` | Source of the 24 GG event codes and the 375 RTSS event codes embedded in the build script (`QI_REF_GG_ITEMS`, `QI_REF_RTSS_EVENT_CODES`) |
| `DEV_EDW.QI_SANDBOX` | Output schema. Created by the build; can be dropped and rebuilt |

## 5. Code values the build depends on (if Cerner configuration changes, check these first)

| Value | Meaning | Where |
|---|---|---|
| `encntr_type_cd = 309308` | Inpatient | census; age rule in 2b-7 |
| `result_status_cd` and `form_status_cd` 25 / 34 / 35 | Auth (Verified) / Altered / Modified | steps 2b-1 and 2b-4 |
| `view_level` 1 / 0 | 1 = a result or a form root; 0 = a container such as a section or grid | steps 2b-1 to 2b-3 |
| Vocabulary name `ICD-10-CM` | Diagnosis code system | section 2 |
| `sex_cd = 0` | "No specific sex" in the reference ranges | step 2b-7 |
