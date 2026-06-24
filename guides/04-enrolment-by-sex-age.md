# Example 4: Enrolment by sex and age group

**File:** [../data/04_enrolment_by_sex_age.csv](../data/04_enrolment_by_sex_age.csv)  
**Size:** 10 columns, 48 rows

## Purpose

Build a DSD with **multiple custom dimensions** (`SEX` and `AGE_GROUP`) in addition to geography. This extends [example 2](02-education-by-sex.md) (one dimension) and prepares you for [example 5](05-rwanda-learners-by-school-type.md) and the [advanced CPI example](advanced-rwanda-cpi.md).

## Data preview

| INDICATOR | REF_AREA | SEX | SEX_LABEL | AGE_GROUP | AGE_GROUP_LABEL | TIME_PERIOD | OBS_VALUE |
|-----------|----------|-----|-----------|-----------|-----------------|-------------|-----------|
| DEMO_ENROL_SEX_AGE | RWA | M | Male | Y6T11 | Primary (6-11) | 2018 | 88.0 |
| DEMO_ENROL_SEX_AGE | RWA | M | Male | Y12T17 | Secondary (12-17) | 2023 | 79.1 |
| DEMO_ENROL_SEX_AGE | KEN | F | Female | Y12T17 | Secondary (12-17) | 2018 | 56.5 |

Two countries, two sex codes, two age groups, six years (2018–2023). Primary enrolment rises gradually; secondary enrolment rises more steeply, so lines separate clearly in charts.

## Column reference

| CSV column | Role | Auto-mapped | Codelist | Label column |
|------------|------|-------------|----------|--------------|
| `INDICATOR` | Indicator ID | Yes | None | — |
| `INDICATOR_NAME` | Indicator Name | Yes | None | Label-only |
| `REF_AREA` | Geography | Yes | Create from CSV | `REF_AREA_NAME` |
| `REF_AREA_NAME` | — | Label-only | — | — |
| `SEX` | Dimension | **No** (defaults to Attribute) | Create from CSV | `SEX_LABEL` |
| `SEX_LABEL` | — | Label-only | — | — |
| `AGE_GROUP` | Dimension | **No** (defaults to Attribute) | Create from CSV | `AGE_GROUP_LABEL` |
| `AGE_GROUP_LABEL` | — | Label-only | — | — |
| `TIME_PERIOD` | Time Period | Yes | None | — |
| `OBS_VALUE` | Observation Value | Yes | None | — |

## Steps

1. Create a new global data structure and open **Import components from CSV**.
2. Upload `04_enrolment_by_sex_age.csv`.
3. **Map columns:**
   - Confirm auto-mapped columns: `INDICATOR`, `REF_AREA`, `TIME_PERIOD`, `OBS_VALUE`.
   - For **`SEX`**: check for import, set role to **Dimension**, codelist **Create from CSV**, label field **`SEX_LABEL`**.
   - For **`AGE_GROUP`**: check for import, set role to **Dimension**, codelist **Create from CSV**, label field **`AGE_GROUP_LABEL`**.
   - Ensure all label columns (`INDICATOR_NAME`, `REF_AREA_NAME`, `SEX_LABEL`, `AGE_GROUP_LABEL`) are **unchecked** (label-only).
4. Resolve any validation errors before continuing.
5. **Review:** expect 6 components and 3 codelists from CSV (`CL_REF_AREA`, `CL_SEX`, `CL_AGE_GROUP`).
6. Click **Apply import**.

## Expected result

### DSD components

| Component name | Role | Linked codelist |
|----------------|------|---------------|
| `INDICATOR` | Indicator ID | — |
| `REF_AREA` | Geography | `CL_REF_AREA` |
| `SEX` | Dimension | `CL_SEX` |
| `AGE_GROUP` | Dimension | `CL_AGE_GROUP` |
| `TIME_PERIOD` | Time Period | — |
| `OBS_VALUE` | Observation Value | — |

### Codelist `CL_SEX`

| Code | Label |
|------|-------|
| M | Male |
| F | Female |

### Codelist `CL_AGE_GROUP`

| Code | Label |
|------|-------|
| Y6T11 | Primary (6-11) |
| Y12T17 | Secondary (12-17) |

### Codelist `CL_REF_AREA`

| Code | Label |
|------|-------|
| RWA | Rwanda |
| KEN | Kenya |

## Importing observation data

Upload the same CSV after binding the DSD. Select `DEMO_ENROL_SEX_AGE` as the indicator ID. Expected row count: **48** (2 countries × 2 sex codes × 2 age groups × 6 years).

Each row is uniquely identified by the combination of geography, dimensions, and time period.

## Charts

After importing observation data, open the project **Chart** view. Use filters to narrow series (for example one country, one age group, or one sex) so lines remain readable.

This file is shaped for readable line charts:

| Design choice | Why it helps |
|---------------|--------------|
| **Six years** (2018–2023) | More than two time points so trends are visible, not flat segments |
| **Wider value spread** | Primary ~80–96%, secondary ~55–81% — series sit on different levels |
| **Steeper secondary trend** | Secondary rises ~17 points over six years; primary ~7 points — different slopes |
| **Small sex gap** | Female ~1 point above male — visible but not overlapping lines |

If charts still look crowded, filter by **Geography** and one **Dimension** (e.g. Rwanda + Primary only) to compare Male vs Female over time.

## Notes

- Both **`SEX`** and **`AGE_GROUP`** default to **Attribute** and are not selected for import until you enable them and set the role to **Dimension**. The same steps apply to each custom dimension column.
- **`AGE_GROUP_LABEL`** is detected as label-only because the header ends with `_LABEL` and pairs with `AGE_GROUP`.
- This example deliberately omits total codes (`_T`) so every row is a full cross of dimensions; production files often add totals as separate rows.
- See [example 2](02-education-by-sex.md) for a single-dimension walkthrough, and the [main README](../README.md) for shared conventions.
