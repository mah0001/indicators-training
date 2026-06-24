# Example 5: Rwanda learners by school type and sex

**File:** [../data/rwanda_learners_long_format.csv](../data/rwanda_learners_long_format.csv)  
**Size:** 12 columns, 97 rows

## Purpose

Import a **real NISR-style** education indicator in long format: one indicator, national geography, two breakdown dimensions (`SCHOOL_TYPE`, `SEX`), and a **unit dimension** (`UNIT_MEASURE`) because the file mixes headcounts (`PERSON`) and sex shares (`PT`) for the national total.

Use this after [example 4](04-enrolment-by-sex-age.md) and before the [advanced CPI example](advanced-rwanda-cpi.md). It also shows `_CODE` / `_LABEL` column naming and `INDICATOR_LABEL` / `REF_AREA_LABEL` pairs.

## Data preview

| INDICATOR | REF_AREA | SCHOOL_TYPE_CODE | SCHOOL_TYPE_LABEL | SEX_CODE | SEX_LABEL | TIME_PERIOD | UNIT_MEASURE | OBS_VALUE |
|-----------|----------|------------------|-------------------|----------|-----------|-------------|--------------|-----------|
| NISR_EDU_LEARNERS_001 | RWA | _T | All schools | _T | Total | 2017 | PERSON | 3614004 |
| NISR_EDU_LEARNERS_001 | RWA | _T | All schools | M | Male | 2017 | PT | 49.3 |
| NISR_EDU_LEARNERS_001 | RWA | PUB | Public schools | F | Female | 2023 | PERSON | 942439 |

Single indicator, Rwanda only, school-type and sex breakdowns, annual periods 2017–2023. Percent rows appear only for **All schools** (`_T`) with Male/Female sex codes; school-type breakdowns use **Persons** only.

## Column reference

| CSV column | Role | Auto-mapped | Codelist | Label column |
|------------|------|-------------|----------|--------------|
| `INDICATOR` | Indicator ID | Yes | None | — |
| `INDICATOR_LABEL` | Indicator Name | Yes | None | Label-only |
| `REF_AREA` | Geography | Yes | Create from CSV | `REF_AREA_LABEL` |
| `REF_AREA_LABEL` | — | Label-only | — | — |
| `SCHOOL_TYPE_CODE` | Dimension | **No** (defaults to Attribute) | Create from CSV | `SCHOOL_TYPE_LABEL` |
| `SCHOOL_TYPE_LABEL` | — | Label-only | — | — |
| `SEX_CODE` | Dimension | **No** (defaults to Attribute) | Create from CSV | `SEX_LABEL` |
| `SEX_LABEL` | — | Label-only | — | — |
| `TIME_PERIOD` | Time Period | Yes | None | — |
| `UNIT_MEASURE` | Dimension | **No** (defaults to Attribute) | Create from CSV | `UNIT_MEASURE_LABEL` |
| `UNIT_MEASURE_LABEL` | — | Label-only | — | — |
| `OBS_VALUE` | Observation Value | Yes | None | — |

## Why `UNIT_MEASURE` is a dimension

For **All schools**, the same school type, sex, and year can appear twice — once as a headcount and once as a percentage. Example for 2017 Male at national total:

| SCHOOL_TYPE_CODE | SEX_CODE | TIME_PERIOD | UNIT_MEASURE | OBS_VALUE |
|------------------|----------|-------------|--------------|-----------|
| _T | M | 2017 | PERSON | 1783151 |
| _T | M | 2017 | PT | 49.3 |

If `UNIT_MEASURE` were only an attribute, those rows would share the same series key. Map it as a **Dimension** so counts and shares stay distinct.

## Steps

1. Create a global data structure (use a test agency or namespace — this file uses production-style codes) and open **Import components from CSV**.
2. Upload `rwanda_learners_long_format.csv`.
3. **Map columns:**
   - Confirm auto-mapped columns: `INDICATOR`, `REF_AREA`, `TIME_PERIOD`, `OBS_VALUE`.
   - For **`SCHOOL_TYPE_CODE`**: check for import, role **Dimension**, codelist **Create from CSV**, label field **`SCHOOL_TYPE_LABEL`**.
   - For **`SEX_CODE`**: check for import, role **Dimension**, codelist **Create from CSV**, label field **`SEX_LABEL`**.
   - For **`UNIT_MEASURE`**: check for import, role **Dimension**, codelist **Create from CSV**, label field **`UNIT_MEASURE_LABEL`**.
   - Ensure label-only columns are unchecked: `INDICATOR_LABEL`, `REF_AREA_LABEL`, `SCHOOL_TYPE_LABEL`, `SEX_LABEL`, `UNIT_MEASURE_LABEL`.
   - Optionally rename components in the wizard (e.g. `SCHOOL_TYPE_CODE` → `SCHOOL_TYPE`, `SEX_CODE` → `SEX`) to match your publishing convention.
4. Resolve any validation errors before continuing.
5. **Review:** expect 7 components and 4 codelists from CSV (`CL_REF_AREA`, `CL_SCHOOL_TYPE_CODE`, `CL_SEX_CODE`, `CL_UNIT_MEASURE`) — or the renamed equivalents.
6. Click **Apply import**.

## Expected result

### DSD components

| Component name | Role | Linked codelist |
|----------------|------|---------------|
| `INDICATOR` | Indicator ID | — |
| `REF_AREA` | Geography | `CL_REF_AREA` |
| `SCHOOL_TYPE_CODE` | Dimension | `CL_SCHOOL_TYPE_CODE` |
| `SEX_CODE` | Dimension | `CL_SEX_CODE` |
| `UNIT_MEASURE` | Dimension | `CL_UNIT_MEASURE` |
| `TIME_PERIOD` | Time Period | — |
| `OBS_VALUE` | Observation Value | — |

### Codelist `CL_SCHOOL_TYPE_CODE`

| Code | Label |
|------|-------|
| _T | All schools |
| PUB | Public schools |
| GOV_SUB | Government subsidized schools |
| PRI | Private schools |

### Codelist `CL_SEX_CODE`

| Code | Label |
|------|-------|
| _T | Total |
| M | Male |
| F | Female |

### Codelist `CL_UNIT_MEASURE`

| Code | Label |
|------|-------|
| PERSON | Persons |
| PT | Percent |

### Codelist `CL_REF_AREA`

| Code | Label |
|------|-------|
| RWA | Rwanda |

## Importing observation data

After binding this DSD to an indicator project:

1. Open **Data** and upload the same CSV file.
2. Select indicator ID **`NISR_EDU_LEARNERS_001`**.
3. Import — expect **97** observation rows.

When exploring or charting, filter by **`UNIT_MEASURE`** so headcounts and percentages are not mixed on the same axis. For example, chart `PERSON` rows with `SCHOOL_TYPE_CODE = PUB` and compare Male vs Female over time.

## Notes

- This file uses **`INDICATOR_LABEL`** and **`REF_AREA_LABEL`** instead of `INDICATOR_NAME` / `REF_AREA_NAME`. The editor treats them as label-only pairs when the base name matches.
- Dimension columns use a **`_CODE` suffix** (`SEX_CODE`, `SCHOOL_TYPE_CODE`). Component names follow the CSV headers unless you rename them in the mapping step.
- **`_T`** (Total) appears in both school type and sex codelists — filter carefully when you want disaggregated series only.
- Percent rows exist only under **All schools**; other school types publish headcounts only.
- This is **not** fictional data — use a separate test agency in the registry so structures do not collide with production.
- See the [main README](../README.md) for shared conventions and troubleshooting.
