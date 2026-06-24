# Example 1: Simple unemployment rate

**File:** [../data/01_simple_unemployment.csv](../data/01_simple_unemployment.csv)  
**Size:** 6 columns, 12 rows

## Purpose

Build a minimal indicator DSD from a CSV file with automatic column mapping and one geography codelist created from CSV data. This is the starting point before adding dimensions or optional metadata columns.

## Data preview

| INDICATOR | INDICATOR_NAME | REF_AREA | REF_AREA_NAME | TIME_PERIOD | OBS_VALUE |
|-----------|----------------|----------|---------------|-------------|-----------|
| DEMO_UNEMP_RATE | Unemployment rate (%) | RWA | Rwanda | 2023-Q1 | 14.2 |
| DEMO_UNEMP_RATE | Unemployment rate (%) | KEN | Kenya | 2023-Q1 | 5.8 |
| DEMO_UNEMP_RATE | Unemployment rate (%) | UGA | Uganda | 2023-Q4 | 2.6 |

One indicator (`DEMO_UNEMP_RATE`), three countries, four quarters each.

## Column reference

| CSV column | Role | Auto-mapped | Codelist | Label column |
|------------|------|-------------|----------|--------------|
| `INDICATOR` | Indicator ID | Yes | None | — |
| `INDICATOR_NAME` | Indicator Name | Yes | None | Label-only (paired with `INDICATOR`) |
| `REF_AREA` | Geography | Yes | Create from CSV | `REF_AREA_NAME` |
| `REF_AREA_NAME` | — | Label-only | — | — |
| `TIME_PERIOD` | Time Period | Yes | None | — |
| `OBS_VALUE` | Observation Value | Yes | None | — |

## Steps

1. Go to **Data structures** and click **New data structure**.
2. Enter a name (e.g. *Demo unemployment DSD*), agency, and version, then click **Create**.
3. Under **Components**, click **Import components from CSV**.
4. **Select file:** upload `01_simple_unemployment.csv`. Leave delimiter as **Comma (,)**. Continue to **Map columns**.
5. **Map columns:** confirm the mappings below. All required roles should be filled with no validation errors.
   - `INDICATOR` → Indicator ID
   - `INDICATOR_NAME` → not imported (label-only)
   - `REF_AREA` → Geography, codelist **Create from CSV**, label field `REF_AREA_NAME`
   - `REF_AREA_NAME` → not imported (label-only)
   - `TIME_PERIOD` → Time Period
   - `OBS_VALUE` → Observation Value
6. **Review:** check the summary shows 4 components and 1 codelist from CSV (`CL_REF_AREA` with 3 codes).
7. Click **Apply import**.

## Expected result

### DSD components

| Component name | Role | Linked codelist |
|----------------|------|---------------|
| `INDICATOR` | Indicator ID | — |
| `REF_AREA` | Geography | `CL_REF_AREA` |
| `TIME_PERIOD` | Time Period | — |
| `OBS_VALUE` | Observation Value | — |

`INDICATOR_NAME` is not a component; it is used only as a label field if you later extend the structure.

### Codelist `CL_REF_AREA`

| Code | Label |
|------|-------|
| RWA | Rwanda |
| KEN | Kenya |
| UGA | Uganda |

### After import

Open **Codelists** in the registry and search for `CL_REF_AREA` to confirm the three entries. On the data structure edit page, the **Components** list should show four rows.

## Importing observation data

After attaching this DSD to an indicator project:

1. Open **Data** in the project sidebar.
2. Upload the same `01_simple_unemployment.csv` file.
3. Select indicator ID `DEMO_UNEMP_RATE`.
4. Import — you should get 12 observations (3 countries × 4 quarters).

## Notes

- Column roles and the geography codelist are detected automatically; no manual mapping changes are needed for this file.
- `TIME_PERIOD` uses quarterly notation (`2023-Q1`). Keep one consistent format per file.
- See the [main README](../README.md) for shared conventions and troubleshooting.
