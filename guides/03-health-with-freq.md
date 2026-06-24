# Example 3: Health indicator with periodicity

**File:** [../data/03_health_with_freq.csv](../data/03_health_with_freq.csv)  
**Size:** 10 columns, 8 rows

## Purpose

Show **Periodicity** (`FREQ`) mapped and imported with a codelist from CSV, while **attribute** columns (`UNIT_MEASURE`) remain optional and excluded by default.

## Data preview

| INDICATOR | REF_AREA | FREQ | FREQ_LABEL | UNIT_MEASURE | UNIT_MEASURE_LABEL | TIME_PERIOD | OBS_VALUE |
|-----------|----------|------|------------|--------------|-------------------|-------------|-----------|
| DEMO_IMMUN_PCT | RWA | Q | Quarterly | PT | Percent | 2023-Q1 | 95.2 |
| DEMO_IMMUN_PCT | KEN | Q | Quarterly | PT | Percent | 2023-Q4 | 89.4 |

Two countries, quarterly frequency, constant unit metadata on every row.

## Column reference

| CSV column | Role | Auto-mapped | Codelist | Label column |
|------------|------|-------------|----------|--------------|
| `INDICATOR` | Indicator ID | Yes | None | — |
| `INDICATOR_NAME` | Indicator Name | Yes | None | Label-only |
| `REF_AREA` | Geography | Yes | Create from CSV | `REF_AREA_NAME` |
| `REF_AREA_NAME` | — | Label-only | — | — |
| `FREQ` | Periodicity | Yes | Create from CSV | `FREQ_LABEL` |
| `FREQ_LABEL` | — | Label-only | — | — |
| `UNIT_MEASURE` | Attribute | No (not selected) | — | `UNIT_MEASURE_LABEL` |
| `UNIT_MEASURE_LABEL` | — | Not selected | — | — |
| `TIME_PERIOD` | Time Period | Yes | None | — |
| `OBS_VALUE` | Observation Value | Yes | None | — |

## Steps

1. Create a new global data structure and open **Import components from CSV**.
2. Upload `03_health_with_freq.csv`.
3. **Map columns:**
   - Include: `INDICATOR`, `REF_AREA`, `FREQ`, `TIME_PERIOD`, `OBS_VALUE`.
   - Confirm `REF_AREA` → Geography, **Create from CSV**, label `REF_AREA_NAME`.
   - Confirm `FREQ` → Periodicity, **Create from CSV**, label `FREQ_LABEL`.
   - Leave `UNIT_MEASURE` and `UNIT_MEASURE_LABEL` **unchecked** (default) for the minimal structure.
4. **Review:** expect 5 components and 2 codelists from CSV (`CL_REF_AREA`, `CL_FREQ`).
5. Click **Apply import**.

### Optional: include unit of measure

To store the unit as an attribute with its own codelist:

1. Check **`UNIT_MEASURE`** for import.
2. Set role to **Attribute**.
3. Set codelist to **Create from CSV** and label field to **`UNIT_MEASURE_LABEL`**.
4. Ensure **`UNIT_MEASURE_LABEL`** stays unchecked (label-only).

Re-run review; you should see 6 components and 3 codelists (`CL_UNIT_MEASURE` with code `PT` / label `Percent`).

## Expected result (minimal import)

### DSD components

| Component name | Role | Linked codelist |
|----------------|------|---------------|
| `INDICATOR` | Indicator ID | — |
| `REF_AREA` | Geography | `CL_REF_AREA` |
| `FREQ` | Periodicity | `CL_FREQ` |
| `TIME_PERIOD` | Time Period | — |
| `OBS_VALUE` | Observation Value | — |

### Codelist `CL_FREQ`

| Code | Label |
|------|-------|
| Q | Quarterly |

### Codelist `CL_REF_AREA`

| Code | Label |
|------|-------|
| RWA | Rwanda |
| KEN | Kenya |

## Importing observation data

Upload the same CSV after binding the DSD. Select `DEMO_IMMUN_PCT`. Expected row count: **8** (2 countries × 4 quarters).

If the project requires an implied frequency and `FREQ` is on the DSD, the binding should pick up `Q` from the data.

## Notes

- **Attribute** columns are not auto-selected for import. This keeps the first pass focused on core structure plus periodicity.
- `FREQ` and `TIME_PERIOD` serve different roles: `FREQ` describes the series frequency; `TIME_PERIOD` holds each observation date.
- See the [main README](../README.md) for the full workflow and troubleshooting.
