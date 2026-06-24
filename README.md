# Indicator CSV examples — user guide

Sample CSV files for building a **data structure definition (DSD)** and **global codelists** in the Metadata Editor. Each example walks through the **Import components from CSV** wizard on a global data structure in the registry.

These files use fictional indicator codes (`DEMO_*`) so they are easy to distinguish from production data.

## How to use these guides

1. Read the shared conventions below (or refer back to them from any guide).
2. Open the guide for the example you want to follow.
3. Create or open a global data structure in **Data structures** (main navigation).
4. Follow the guide to import components and codelists from the sample CSV.
5. Optionally attach the DSD to an indicator project and import observation data using the same CSV — see [Importing observation data](#importing-observation-data).

## Example index

| # | CSV file | Guide | Topic |
|---|----------|-------|-------|
| 1 | [data/01_simple_unemployment.csv](data/01_simple_unemployment.csv) | [guides/01-simple-unemployment.md](guides/01-simple-unemployment.md) | Minimal DSD: indicator, geography, time, value |
| 2 | [data/02_education_by_sex.csv](data/02_education_by_sex.csv) | [guides/02-education-by-sex.md](guides/02-education-by-sex.md) | Adding a dimension with a codelist from CSV |
| 3 | [data/03_health_with_freq.csv](data/03_health_with_freq.csv) | [guides/03-health-with-freq.md](guides/03-health-with-freq.md) | Periodicity and optional attribute columns |
| 4 | [data/04_enrolment_by_sex_age.csv](data/04_enrolment_by_sex_age.csv) | [guides/04-enrolment-by-sex-age.md](guides/04-enrolment-by-sex-age.md) | Multiple dimensions (`SEX`, `AGE_GROUP`) |
| 5 | [data/rwanda_learners_long_format.csv](data/rwanda_learners_long_format.csv) | [guides/05-rwanda-learners-by-school-type.md](guides/05-rwanda-learners-by-school-type.md) | NISR learners by school type, sex, and unit (97 rows) |
| Advanced | [advanced/RWA_NISR_IND_PRC_CPI_IMP_M.csv](advanced/RWA_NISR_IND_PRC_CPI_IMP_M.csv) | [guides/advanced-rwanda-cpi.md](guides/advanced-rwanda-cpi.md) | Multi-dimensional CPI-style structure (823 rows, 25 columns) |

## CSV column naming conventions

Use header names the editor can recognize automatically. Matching is case-insensitive; non-alphanumeric characters are treated like underscores.

| Concept | Recognized headers | Label column (optional) |
|---------|-------------------|---------------------------|
| Indicator ID | `INDICATOR`, `INDICATOR_ID`, `SERIES_ID` | — |
| Indicator name | `INDICATOR_NAME`, `SERIES_NAME` | Label-only if paired with `INDICATOR` |
| Geography | `REF_AREA`, `COUNTRY`, `GEOGRAPHY`, `LOCATION`, `AREA` | `REF_AREA_NAME`, `REF_AREA_LABEL`, etc. |
| Time period | `TIME_PERIOD`, `TIME`, `YEAR`, `DATE`, `PERIOD` | — |
| Observation value | `OBS_VALUE`, `OBSERVATION_VALUE`, `VALUE`, `OBS` | — |
| Periodicity | `FREQ`, `FREQUENCY` | `FREQ_LABEL`, `FREQ_NAME` |
| Custom dimension | Any other code column (e.g. `SEX`, `CPI_ITEM`) | Matching `_LABEL`, `_NAME`, or `_TITLE` suffix |

### Code and label pairs

When a column holds **codes** and another holds **human-readable labels**:

- Name the label column with suffix `_LABEL`, `_NAME`, or `_TITLE`.
- The base name must match the code column exactly (e.g. `REF_AREA` + `REF_AREA_NAME`).
- The editor marks the label column as **label-only** — it is not imported as a DSD component.
- On the code column, set codelist mode to **Create from CSV** and choose the label column as **Label field**.

Distinct code/label pairs are read from the **full CSV file** when you apply the import.

## Required and recommended DSD roles

| Role | Required | Max columns | Codelist from CSV |
|------|----------|-------------|-------------------|
| Indicator ID | Yes | 1 | No |
| Time Period | Yes | 1 | No |
| Observation Value | Yes | 1 | No |
| Geography | Recommended | 1 | Yes (default when auto-mapped) |
| Periodicity | Optional | 1 | Yes (default when auto-mapped) |
| Indicator Name | Optional | 1 | No |
| Dimension | Optional | Many | Yes (when configured) |
| Attribute | Optional | Many | Optional |

Component names must follow SDMX ID rules: letters, digits, underscore; max 100 characters; must not start with `_`.

Global codelists created from CSV use the naming pattern `CL_{COMPONENT_NAME}` (e.g. `CL_REF_AREA`, `CL_SEX`).

## Full workflow overview

### 1. Define structure from CSV (these guides)

1. Go to **Data structures** in the main navigation.
2. Click **New data structure**, fill in the header (agency, name, version), and click **Create**.
3. On the data structure edit page, under **Components**, click **Import components from CSV**.
4. Complete the wizard: **Select file** → **Map columns** → **Review** → **Apply import**.
5. Open the created codelists in the registry to verify codes and labels.

### 2. Attach DSD to an indicator project

1. Open an indicator project in the metadata editor.
2. Go to **Data structure** in the project sidebar.
3. Click **Attach data structure** and select the global structure you created.

### 3. Importing observation data

After the DSD is attached and validates successfully:

1. Open **Data** in the project sidebar.
2. Upload the **same CSV file** (headers must match the bound DSD columns).
3. Select the indicator ID value to import (from distinct values in the `INDICATOR` column).
4. Run the import.

See the individual guides for file-specific notes. Example 1 uses a single indicator, so the picker shows one value (`DEMO_UNEMP_RATE`).

## Common issues

| Issue | Cause | What to do |
|-------|-------|------------|
| Required role missing | No column mapped as Indicator ID, Time Period, or Observation Value | Map columns using the role dropdown; see naming conventions above |
| Label field must not be imported as a component | Label column (e.g. `REF_AREA_NAME`) is checked for import | Uncheck the label column; it should appear as label-only |
| Duplicate component name | Two columns normalize to the same SDMX name | Edit **Component name** in the mapping table |
| Codelist has wrong labels | Same code appears with different labels in the CSV | Use one label per code in the source file |
| Headers not auto-mapped | Non-standard column names | Map roles manually in step 2 |
| Structure valid but import blocked | Missing geography or other validation warnings | Resolve issues shown on the data structure validation panel |

## UI terminology

| UI label | Meaning |
|----------|---------|
| Import components from CSV | Wizard to add DSD components and codelists from a sample CSV |
| Create from CSV | Build a global codelist from distinct values in a CSV column |
| Link global codelist | Attach an existing registry codelist to a component |
| Label field | CSV column supplying labels for codelist codes |
| Attach data structure | Bind a global DSD to an indicator project |
