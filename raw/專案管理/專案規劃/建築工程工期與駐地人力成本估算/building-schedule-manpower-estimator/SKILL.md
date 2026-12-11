---
type: Skill
name: building-schedule-manpower-estimator
description: "This skill should be used when estimating Taiwan public works building construction duration, project/PCM service duration, contract duration, seismic supervision duration, and resident manpower costs (man-months and fees) based on building scale (above-ground/underground floors, conventional vs. top-down method, RC vs. SRC structure, Taipei City location adjustment) and resident staffing levels (PCM, supervision, seismic supervision)."
user-invocable: true
license: CC-BY-SA-4.0
compatibility: claude-code,opencode,agent-skills
metadata:
  class: C
  audience: architects
  region: taiwan
  version: "1.1.0"
  updated: "2026-12-11"
---

# Building Schedule & Resident Manpower Cost Estimator (建築工程工期與駐地人力成本估算)

This skill standardizes the estimation of **construction duration (施工工期)**, **project / PCM service duration (專案時間 / 專管作業期間)**, **contract duration (契約工期)**, **seismic supervision duration (耐震監督期間)**, and **resident man-months and manpower costs (專管、監造、耐震監督總人月與人力成本)** for public works building projects in Taiwan (such as social housing and public buildings under Design-Build / 新建統包 projects).

For the full Traditional Chinese specification (v1.1.0, updated 2026-12-11), see [references/建築工程工期與駐地人力成本估算.md](references/建築工程工期與駐地人力成本估算.md).

---

## Section 1: Duration Formulas (Unit: Months)

### 1.1 Construction Duration (施工工期 — Baseline for Supervision Resident Period)

First compute the base construction duration and **round up (ceiling, $\lceil \cdot \rceil$)** to an integer number of months:

$$\text{Base Construction Duration} = \lceil (\text{Above-Ground Floors} \times 1.5) + \text{Basement Duration} + (\text{Penthouse Floors} \times 1.5) + \text{Ground-Floor Complexity Allowance} \rceil$$

- **Above-ground floor factor**: `1.5` months / floor
- **Basement duration**:
  - **Conventional bottom-up method (一般順打工法)**: $\text{Underground Floors} \times 3.0$ months
  - **Top-down method (逆打工法)** *(revised 2026-12-11)*: Ignore underground floor count; use a flat **`2.0` months**
- **Penthouse / roof protrusion (屋頂突出物)**: Default `3` floors (`3 × 1.5 = 4.5` months)
- **Ground-floor complexity allowance (地面一層複雜度加計)**: Default `+1.0` month

#### Special Condition Adjustments *(revised 2026-12-11; applied AFTER ceiling)*

$$\text{Final Construction Duration} = \text{Base Construction Duration} + \text{SRC Addition} - \text{City Deduction}$$

- **SRC structure addition (SRC 結構加計)**: Add `15` days per `3`-floor lifting tier, converted to months (`÷ 30`), **rounded down (floor, $\lfloor \cdot \rfloor$)** to an integer:
  $$\text{SRC Addition (months)} = \lfloor (\text{Above-Ground Floors} \div 3) \times 15 \div 30 \rfloor$$
- **Taipei City adjustment (台北市案件調整)**: Deduct **`3` months** from construction duration for all projects in Taipei City (this cascades directly into PCM service duration and contract duration).

---

### 1.2 Project / PCM Service Duration & Contract Duration

- **Project Duration / PCM Service Duration (專案時間 / 專管作業期間)**:
  $$\text{PCM Duration} = \text{Final Construction Duration} + 26\text{ months}$$
  - **Five-stage lifecycle breakdown** (`+26` months total outside construction; override with user-specified stage durations when provided):
    1. Pre-design / Procurement (先期：專管得標 → 統包決標): **`10` months**
    2. Design (設計：統包決標 → 開工): **`9` months**
    3. Construction (施工：最終施工工期): **Final Construction Duration**
    4. Acceptance (驗收：工程報竣 → 移交完成): **`5` months**
    5. Warranty & Handover / Settlement (保固點交：移交完成 → 結算): **`2` months**

- **Contract Duration (契約工期)**:
  $$\text{Contract Duration (months)} = 9 + \text{Final Construction Duration} + 2.5$$
  $$\text{Contract Duration (days)} = \text{Contract Duration (months)} \times 30$$
  - Components: DB Award → Commencement (`9` months) + Final Construction Duration + Post-Usage-Permit Utility Connection (`2.5` months).
  - Retain 1 decimal place for months (e.g., `51.5`) and always report calendar days (`months × 30`).

---

### 1.3 Seismic Supervision Duration (耐震監督期間)

- **When seismic supervision is assigned** (based on structural construction duration):
  $$\text{Seismic Supervision Duration} = \lceil (\text{Above-Ground Floors} \times 1.0) + \text{Basement Duration} + (\text{Penthouse Floors} \times 1.5) + \text{Ground-Floor Complexity Allowance} \rceil + \text{SRC Addition}$$
  - **Basement duration**: $\text{Underground Floors} \times 3.0$ months for conventional bottom-up; **`2.0` months for top-down construction**.
  - **SRC structure**: Also add the floored `SRC Addition` (months) calculated above.
  - Note: The Taipei City `-3` month deduction does **not** apply to seismic supervision duration.
- **When seismic supervision is NOT assigned**: `0` months.

---

## Section 2: Unit Prices & Five-Stage Effort Factors

### 2.1 Standard Unit Prices (10k NTD / Man-Month)

| Role | Unit Price (10k NTD / Man-Month) | Notes |
| :--- | :---: | :--- |
| **PCM Resident (專管駐地)** | 16 | Weighted by 5-stage effort factors |
| **Supervision Resident (監造駐地)** | 15 | Weighted by 5-stage effort factors |
| **Seismic Supervision (耐震監督)** | 21 | Constant effort factor `1.0` across full seismic duration |

- If the user specifies custom unit prices, stage durations, or effort factors, always prioritize the user-specified values.

### 2.2 Five-Stage Effort Factors & Effective Man-Months

| Stage | Months | PCM Effort Factor | Supervision Effort Factor |
| :--- | :---: | :---: | :---: |
| 1. Pre-design (先期：專管得標 → 統包決標) | 10 | 2.0 | 0 |
| 2. Design (設計：統包決標 → 開工) | 9 | 1.0 | 0 |
| 3. Construction (施工：最終施工工期) | Final Construction Duration | 1.0 | 1.0 |
| 4. Acceptance (驗收：工程報竣 → 移交完成) | 5 | 0.5 | 0.5 |
| 5. Settlement (保固點交：移交完成 → 結算) | 2 | 0 | 0.5 |

With the standard 5-stage durations (`10 / 9 / Final Construction / 5 / 2`), effective man-months simplify to:

- **PCM (專管)** — effort factors `2.0 / 1.0 / 1.0 / 0.5 / 0`:
  $$\text{PCM Man-Months} = \text{PCM Headcount} \times (\text{Final Construction Duration} + 31.5)$$
- **Supervision (監造)** — effort factors `0 / 0 / 1.0 / 0.5 / 0.5`:
  $$\text{Supervision Man-Months} = \text{Supervision Headcount} \times (\text{Final Construction Duration} + 3.5)$$
- **Seismic Supervision (耐震監督)** — constant effort factor `1.0`:
  $$\text{Seismic Man-Months} = \text{Seismic Headcount} \times \text{Seismic Supervision Duration}$$

*(If custom stage durations or effort factors are given, fall back to $\text{Headcount} \times \sum(\text{Stage Months} \times \text{Stage Effort Factor})$.)*

### 2.3 Total Manpower Cost (10k NTD)

$$\text{Total Cost (10k NTD)} = (\text{PCM Man-Months} \times 16) + (\text{Supervision Man-Months} \times 15) + (\text{Seismic Man-Months} \times 21)$$

---

## Section 3: Special Scenario Rules & Interaction Constraints

### 3.1 Special Scenario Rules *(added 2026-12-11)*

1. **Multi-Building Sites or Floor Ranges (多棟建築或樓層區間)**: When a single site contains multiple buildings of different heights (e.g., 18F and 20F), use the **tallest building (critical path / 要徑)** as the calculation basis.
2. **Fuzzy Floor Descriptions (模糊樓層描述)**: When described as "11F or above (11 層以上)" or "13F or above (13 層以上)", substitute the stated **baseline floor count** (`11`, `13`).
3. **Demolition Phase Manpower (拆除工程人力)**: Resident manpower during existing-building demolition is **excluded** from the standard new-construction formula; if required, ask the user for separate demolition duration and unit price to compute an add-on.

### 3.2 Interaction & Calculation Rules

1. **NEVER Assume Resident Headcount (Safeguard Rule)**:
   - When the user provides **only building scale/conditions** (floors, method, structure, city) without staffing headcounts, **never invent default headcounts** to estimate costs.
   - Output **Duration & Resident Period Check only**, then ask the user for PCM headcount, supervision headcount, whether seismic supervision is assigned (and headcount), and unit price confirmation.
2. **Calculation Precision**:
   - Use Python (or a programmatic calculator) for multiplications, ceiling/floor rounding, and cost-share percentages to prevent arithmetic errors.
   - Report monetary amounts in **10k NTD (萬元)** (optionally noting **100M NTD / 億元** in parentheses for the total), effective man-months to 1 decimal place, and cost share percentages to 1 decimal place.

---

## Section 4: Standard Output Checklist & Examples

Every estimation output must include:
- Project name & adopted floor count (explicitly noting whether **top-down method**, **SRC addition**, and **Taipei City deduction** apply)
- Construction duration (months)
- Project / PCM service duration (months)
- Contract duration (months / calendar days)
- Itemized man-months and cost breakdown (PCM, Supervision, Seismic Supervision)
- Total manpower cost (10k NTD)

### Scenario A: Scale Only (22F Above Ground, B3 Underground; Conventional, RC, Non-Taipei)

- Base / Final Construction Duration: $\lceil 22 \times 1.5 + 3 \times 3.0 + 3 \times 1.5 + 1.0 \rceil = \lceil 47.5 \rceil =$ **48 months**
- Project / PCM Service Duration: $48 + 26 =$ **74 months**
- Contract Duration: $9 + 48 + 2.5 =$ **59.5 months (1,785 days)**
- Seismic Supervision Duration (if assigned): $\lceil 22 \times 1.0 + 3 \times 3.0 + 3 \times 1.5 + 1.0 \rceil = \lceil 36.5 \rceil =$ **37 months** (or **0 months** if not assigned)
- Follow-up: Ask for PCM headcount, supervision headcount, seismic supervision requirement/headcount, and unit price confirmation.

### Scenario B: Complete Inputs (19F Above Ground, B2 Underground; Conventional, RC, Non-Taipei; PCM 1, Supervision 7, No Seismic)

- Final Construction Duration: $\lceil 19 \times 1.5 + 2 \times 3.0 + 3 \times 1.5 + 1.0 \rceil = \lceil 40.0 \rceil =$ **40 months**
- Project / PCM Service Duration: $40 + 26 =$ **66 months**
- Contract Duration: $9 + 40 + 2.5 =$ **51.5 months (1,545 days)**
- Seismic Supervision Duration: **0 months**

| Unit | Headcount | Period (Months) | Effective Man-Months | Unit Price (10k NTD) | Cost (10k NTD) | Share |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **PCM Resident** | 1 | 66 | 71.5 | 16 | 1,144 | 20.0% |
| **Supervision Resident** | 7 | 66 | 304.5 | 15 | 4,567.5 | 80.0% |
| **Seismic Supervision** | 0 | 0 | 0 | — | 0 | 0.0% |
| **Total** | **8** | **—** | **376** | **—** | **5,711.5** | **100.0%** |

### Scenario C: Special Adjustments (24F Above Ground, B4 Underground; Top-Down, SRC, Taipei City; PCM 1, Supervision 6, Seismic 1)

- Base Construction Duration (Top-Down basement = `2.0` mo): $\lceil 24 \times 1.5 + 2.0 + 3 \times 1.5 + 1.0 \rceil = \lceil 43.5 \rceil =$ **44 months**
- SRC Addition: $\lfloor (24 \div 3) \times 15 \div 30 \rfloor = \lfloor 4.0 \rfloor =$ **+4 months**
- Taipei City Deduction: **-3 months**
- Final Construction Duration: $44 + 4 - 3 =$ **45 months**
- Project / PCM Service Duration: $45 + 26 =$ **71 months**
- Contract Duration: $9 + 45 + 2.5 =$ **56.5 months (1,695 days)**
- Seismic Supervision Duration: $\lceil 24 \times 1.0 + 2.0 + 3 \times 1.5 + 1.0 \rceil + 4 = \lceil 31.5 \rceil + 4 = 32 + 4 =$ **36 months**

| Unit | Headcount | Period (Months) | Effective Man-Months | Unit Price (10k NTD) | Cost (10k NTD) | Share |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **PCM Resident** | 1 | 71 | 76.5 | 16 | 1,224 | 19.3% |
| **Supervision Resident** | 6 | 71 | 291.0 | 15 | 4,365 | 68.8% |
| **Seismic Supervision** | 1 | 36 | 36.0 | 21 | 756 | 11.9% |
| **Total** | **8** | **—** | **403.5** | **—** | **6,345** | **100.0%** |
