# QI_SANDBOX implementation flow (diagrams as text)

These render as pictures in GitHub, GitLab, VS Code (Markdown preview) and Notion. Paste a block into https://mermaid.live to view it anywhere.

## 1. Overall flow

```mermaid
flowchart LR
  subgraph SRC["Cerner source (sralab_p8810, read-only)"]
    S1["encounter, person"]
    S2["diagnosis, nomenclature"]
    S3["clinical_event, forms, answers"]
  end
  subgraph BUILD["Built in DEV_EDW.QI_SANDBOX"]
    B1["1 Census<br/>QI_ENCOUNTER_CENSUS + flags"]
    B2["2 Diagnoses<br/>QI_DIAGNOSIS (ICD-10-CM)"]
    B2b["2b Result extract<br/>QI_CE_RESULTS (7 small steps)"]
    B3["3 GG items, 24 items<br/>QI_GG_RAW, QI_GG_ADMIT_DISCHARGE, QI_V_GG_WIDE"]
    B4["4 RTSS, Gait cells<br/>QI_RTSS_RESULTS + pivot views"]
    REF["Reference tables<br/>QI_REF_GG_ITEMS, QI_REF_GG_FORMS, QI_REF_RTSS_EVENT_CODES"]
  end
  subgraph VIEWS["Analysis layer (decisions D1-D4 applied here)"]
    V1["QI_V_ANALYSIS_CENSUS"]
    V2["QI_V_ANALYSIS_DIAGNOSIS<br/>QI_V_ANALYSIS_PRIMARY_DIAGNOSIS"]
    V3["QI_V_ANALYSIS_GG_WIDE<br/>QI_V_ANALYSIS_GG_LONG"]
    V4["QI_V_ANALYSIS_RTSS"]
  end
  S1 --> B1 --> V1
  S2 --> B2 --> V2
  S3 --> B2b
  B2b --> B3 --> V3
  B2b --> B4 --> V4
  REF -.-> B3
  REF -.-> B4
  V1 --> USE["Dr. Cotton's team<br/>after Brian's review"]
  V2 --> USE
  V3 --> USE
  V4 --> USE
```

## 2. The result extract (section 2b) in seven steps

```mermaid
flowchart LR
  A["1 QI_CE_SCOPE<br/>399 event codes from clinical_event"] --> B["2 QI_CE_A1 to A5<br/>walk up the parents"]
  B --> C["3 QI_CE_CHAIN<br/>find the form (nearest VIEW_LEVEL 1)"]
  C --> D["4 QI_CE_FORMS<br/>saved form, census stays only"]
  D --> E["5 QI_CE_CODED<br/>answer text"]
  E --> F["6 QI_CE_ALPHA<br/>numeric value of the answer"]
  F --> G["7 QI_CE_RESULTS<br/>one row per saved result and answer"]
```

## 3. Where each open decision is applied

```mermaid
flowchart TB
  D1["D1-D3 pediatric, in-house, acute transfer"] --> V1["QI_V_ANALYSIS_CENSUS (uncomment a line)"]
  D4["D4 diagnosis types, primary diagnosis"] --> V2["QI_V_ANALYSIS_DIAGNOSIS (uncomment a line)"]
  D5["D5, D6 admission form, official forms"] --> T1["QI_REF_GG_FORMS + SET gg_use_form_priority, gg_form_filter<br/>re-run QI_GG_ADMIT_DISCHARGE"]
  D9["D9 windows, prefer a real score"] --> T2["SET gg_admit_days, gg_disch_days, gg_prefer_scored<br/>re-run QI_GG_ADMIT_DISCHARGE"]
  D7["D7 discharge destination grouping"] --> T3["CASE in QI_ENCOUNTER_CENSUS<br/>re-run section 1"]
  D10["D10 RTSS scope"] --> T4["UPDATE QI_REF_RTSS_EVENT_CODES SET in_scope<br/>re-run 4c and 4d"]
  D8["D8 census rule, date range"] --> T5["SET qi_start, qi_end or census filter<br/>rebuild everything"]
```
