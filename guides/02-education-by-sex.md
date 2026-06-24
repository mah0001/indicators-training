# Example 2: Education enrolment by sex

**File:** [../data/02_education_by_sex.csv](../data/02_education_by_sex.csv)  
**Size:** 8 columns, 12 rows

## Purpose

Extend the basic pattern with a **custom dimension** (`SEX`) and a second codelist built from CSV. Geography still auto-maps; the sex dimension requires one manual step in the mapping wizard.

## Data preview

| INDICATOR | REF_AREA | SEX | SEX_LABEL | TIME_PERIOD | OBS_VALUE |
|-----------|----------|-----|-----------|-------------|-----------|
| DEMO_ENROL_RATE | RWA | M | Male | 2022 | 92.1 |
| DEMO_ENROL_RATE | RWA | F | Female | 2022 | 93.4 |
| DEMO_ENROL_RATE | RWA | _T | Total | 2023 | 93.1 |
| DEMO_ENROL_RATE | KEN | _T | Total | 2023 | 85.2 |

Two countries, three sex breakdowns (`M`, `F`, `_T`), two years.

## Column reference

| CSV column | Role | Auto-mapped | Codelist | Label column |
|------------|------|-------------|----------|--------------|
| `INDICATOR` | Indicator ID | Yes | None | — |
| `INDICATOR_NAME` | Indicator Name | Yes | None | Label-only |
| `REF_AREA` | Geography | Yes | Create from CSV | `REF_AREA_NAME` |
| `REF_AREA_NAME` | — | Label-only | — | — |
| `SEX` | Dimension | **No** (defaults to Attribute) | Create from CSV | `SEX_LABEL` |
| `SEX_LABEL` | — | Label-only | — | — |
| `TIME_PERIOD` | Time Period | Yes | None | — |
| `OBS_VALUE` | Observation Value | Yes | None | — |

## Steps

1. Create a new global data structure (or use an empty one) and open **Import components from CSV**.
2. Upload `02_education_by_sex.csv`.
3. **Map columns:**
   - Confirm auto-mapped columns match the table above.
   - For **`SEX`**, change the role from **Attribute** to **Dimension**.
   - Set codelist to **Create from CSV** and label field to **`SEX_LABEL`**.
   - Ensure **`SEX_LABEL`** and **`REF_AREA_NAME`** are **not** checked for import (label-only).
4. Resolve any validation errors before continuing.
5. **Review:** expect 5 components and 2 codelists from CSV (`CL_REF_AREA`, `CL_SEX`).
6. Click **Apply import**.

## Expected result

### DSD components

| Component name | Role | Linked codelist |
|----------------|------|---------------|
| `INDICATOR` | Indicator ID | — |
| `REF_AREA` | Geography | `CL_REF_AREA` |
| `SEX` | Dimension | `CL_SEX` |
| `TIME_PERIOD` | Time Period | — |
| `OBS_VALUE` | Observation Value | — |

### Codelist `CL_SEX`

| Code | Label |
|------|-------|
| M | Male |
| F | Female |
| _T | Total |

### Codelist `CL_REF_AREA`

| Code | Label |
|------|-------|
| RWA | Rwanda |
| KEN | Kenya |

## Importing observation data

Upload the same CSV after binding the DSD. Select `DEMO_ENROL_RATE` as the indicator ID. Expected row count: **12** (2 countries × 3 sex codes × 2 years).

## Notes

- Columns that are not recognized as indicator, time, value, geography, or periodicity default to **Attribute** and are **not** selected for import. You must enable and re-role `SEX` manually.
- `_T` is a common SDMX code for “Total”; include it when your source data publishes both breakdowns and totals.
- See the [main README](../README.md) for label-column rules and common issues.
