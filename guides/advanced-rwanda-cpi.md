# Advanced example: Rwanda CPI (imported goods index)

**File:** [../advanced/RWA_NISR_IND_PRC_CPI_IMP_M.csv](../advanced/RWA_NISR_IND_PRC_CPI_IMP_M.csv)  
**Size:** 25 columns, 823 rows

## Purpose

Work through a **production-style** indicator CSV: many columns, multiple dimensions, label pairs, periodicity, and optional metadata attributes. Use this after completing examples 1–5 (especially [example 5](05-rwanda-learners-by-school-type.md) for real NISR-style naming and mixed units).

The file contains monthly CPI index values for Rwanda’s imported goods price index, broken down by CPI item categories.

## Data preview

| INDICATOR | INDICATOR_NAME | REF_AREA | REF_AREA_NAME | CPI_ITEM | CPI_ITEM_LABEL | FREQ | TIME_PERIOD | OBS_VALUE |
|-----------|----------------|----------|---------------|----------|----------------|------|-------------|-----------|
| RWA_NISR_IND_PRC_CPI_IMP_M | Imported Goods Price Index, Monthly | 0 | Rwanda | 0 | Imported Goods Index | M | 2009-02 | 85.84 |
| RWA_NISR_IND_PRC_CPI_IMP_M | Imported Goods Price Index, Monthly | 0 | Rwanda | 1 | Food and non-alcoholic beverages | M | 2009-02 | 83.26 |

Single indicator, national geography, several CPI item codes, monthly periods from 2009 onward.

## All CSV columns

| CSV column | Suggested role | Auto-mapped | Codelist | Label column |
|------------|----------------|-------------|----------|--------------|
| `INDICATOR` | Indicator ID | Yes | None | — |
| `INDICATOR_NAME` | Indicator Name | Yes | None | Label-only |
| `REF_AREA` | Geography | Yes | Create from CSV | `REF_AREA_NAME` |
| `REF_AREA_NAME` | — | Label-only | — | — |
| `URBANIZATION` | Dimension | No | Create from CSV | `URBANIZATION_LABEL` |
| `URBANIZATION_LABEL` | — | Label-only | — | — |
| `GEO_LEVEL` | Dimension | No | Create from CSV | `GEO_LEVEL_LABEL` |
| `GEO_LEVEL_LABEL` | — | Label-only | — | — |
| `CPI_ITEM` | Dimension | No | Create from CSV | `CPI_ITEM_LABEL` |
| `CPI_ITEM_LABEL` | — | Label-only | — | — |
| `FREQ` | Periodicity | Yes | Create from CSV | `FREQ_LABEL` |
| `FREQ_LABEL` | — | Label-only | — | — |
| `TIME_PERIOD` | Time Period | Yes | None | — |
| `OBS_VALUE` | Observation Value | Yes | None | — |
| `UNIT_MEASURE` | Attribute (optional) | No | Create from CSV | `UNIT_MEASURE_LABEL` |
| `UNIT_MEASURE_LABEL` | — | Label-only | — | — |
| `TIME_PERIOD_FORMAT` | Attribute (optional) | No | Create from CSV | `TIME_PERIOD_FORMAT_LABEL` |
| `TIME_PERIOD_FORMAT_LABEL` | — | Label-only | — | — |
| `BASE_PER` | Attribute (optional) | No | None | — |
| `CPI_WEIGHT` | Attribute (optional) | No | None | — |
| `COUNTRY_ISO` | Attribute (optional) | No | None | — |
| `DATASET` | Attribute (optional) | No | None | — |
| `DATASET_NAME` | — | Label-only | — | — |
| `DATA_DOMAIN` | Attribute (optional) | No | None | — |
| `DATA_DOMAIN_LABEL` | — | Label-only | — | — |

## Recommended minimal DSD

For a usable CPI structure, import at least:

| Component | Role | Codelist |
|-----------|------|----------|
| `INDICATOR` | Indicator ID | — |
| `REF_AREA` | Geography | `CL_REF_AREA` |
| `URBANIZATION` | Dimension | `CL_URBANIZATION` |
| `GEO_LEVEL` | Dimension | `CL_GEO_LEVEL` |
| `CPI_ITEM` | Dimension | `CL_CPI_ITEM` |
| `FREQ` | Periodicity | `CL_FREQ` |
| `TIME_PERIOD` | Time Period | — |
| `OBS_VALUE` | Observation Value | — |

Leave dataset metadata columns (`COUNTRY_ISO`, `DATASET`, `DATA_DOMAIN`, etc.) unchecked unless your publishing workflow needs them as attributes.

## Steps

1. Create a global data structure (e.g. *Rwanda CPI demo*) and open **Import components from CSV**.
2. Upload `RWA_NISR_IND_PRC_CPI_IMP_M.csv`. Parsing may take slightly longer due to file size; mapping still uses a header sample.
3. **Map columns:**
   - Confirm auto-mapped core columns: `INDICATOR`, `REF_AREA`, `FREQ`, `TIME_PERIOD`, `OBS_VALUE`.
   - Enable and set role **Dimension** with **Create from CSV** for:
     - `URBANIZATION` → label `URBANIZATION_LABEL`
     - `GEO_LEVEL` → label `GEO_LEVEL_LABEL`
     - `CPI_ITEM` → label `CPI_ITEM_LABEL`
   - Verify label-only columns are unchecked: all `*_LABEL`, `*_NAME` pairs, including `INDICATOR_NAME`.
   - Optionally enable attribute columns (`UNIT_MEASURE`, `BASE_PER`, `CPI_WEIGHT`, …) as needed.
4. **Review:** check component count and codelist list. Expect multiple codelists from CSV (geography, dimensions, frequency, and any optional attributes you included).
5. Click **Apply import**.
6. Open created codelists (e.g. `CL_CPI_ITEM`) and confirm codes such as `0`, `1`, `10`, `12` with their labels.

## Expected result (minimal mapping)

### Core components

Eight components as listed in [Recommended minimal DSD](#recommended-minimal-dsd).

### Example codelists

| Codelist | Example codes |
|----------|---------------|
| `CL_REF_AREA` | `0` → Rwanda |
| `CL_URBANIZATION` | `_T` → Total |
| `CL_GEO_LEVEL` | `NAT` → National |
| `CL_CPI_ITEM` | `0`, `1`, `10`, `12`, … (item breakdown) |
| `CL_FREQ` | `M` → Monthly |

Exact code counts reflect distinct values across all 823 rows.

## Importing observation data

After binding this DSD to an indicator project:

1. Open **Data** and upload the same CSV file.
2. Select indicator ID **`RWA_NISR_IND_PRC_CPI_IMP_M`**.
3. If prompted for implied frequency, choose **`M`** (monthly) to match `FREQ`.
4. Import — expect **823** observation rows.

Headers in the upload must match the bound DSD column names (case-insensitive).

## Notes

- **`REF_AREA` uses code `0`** with label “Rwanda” in `REF_AREA_NAME`. This is valid; codes need not be ISO alpha-3.
- **`_T`** (Total) and **`NAT`** (National) are common statistical codes; they appear in dimension codelists.
- **`TIME_PERIOD`** uses `YYYY-MM` (e.g. `2009-02`), consistent with `TIME_PERIOD_FORMAT` value `P1M` / `YYYY-MM` if you import that attribute.
- **`CPI_WEIGHT`** is numeric metadata per row; include as **Attribute** without a codelist if weights should be stored with each observation.
- This file is **not** fictional — use a separate registry namespace or test agency so it does not collide with production structures.
- See the [main README](../README.md) for conventions, workflow, and troubleshooting.
