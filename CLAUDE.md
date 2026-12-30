# Medellín Rental Intelligence

Portfolio data engineering project: a Databricks Medallion pipeline (Bronze, Silver, Gold) over rental **asking prices** in Medellín, ending in an AI/BI (Lakeview) dashboard.

Full context, decisions and roadmap: `Medellin_Rental_Intelligence_Project_Context.md` (Spanish, long). Read the relevant section when a task needs it, not the whole file. If it disagrees with the code, trust the code and say so.

## Working agreement

- Claude writes code and analyzes decisions in this repo. The user runs notebooks in Databricks and shares the results. Claude cannot see the tables.
- Explain in Spanish, in a teaching tone. Everything inside the repo is in English, except the context document.
- For each notebook: agree on goal, columns and rules; write the code; the user runs it; validate the results; document the decision.
- Never report a table or notebook as working until the user has confirmed its Databricks run.

## Conventions

- Notebooks are `.ipynb` in Databricks format. Keep the `application/vnd.databricks.v1` metadata.
- Code, comments, Markdown, logs, tables and derived columns in English. Source attributes keep their original names in Bronze.
- `01_bronze_ingestion/00_Bronze_Setup.ipynb` creates the catalog, schema, Volume and audit table. Do not repeat that DDL in other notebooks.
- Shared helpers live in `06_utilities/Utilities.ipynb`; ArcGIS helpers in `06_utilities/GeoMedellin_Utilities.ipynb`. Load them with a path relative to the notebook, without extension: `%run ../../06_utilities/Utilities`.
- Unity Catalog: `medellin_rental.{bronze,silver,gold}`. Raw JSON: `/Volumes/medellin_rental/bronze/raw/<source>/<entity>/`.

## Bronze rules

- Tables are insert-only: `MERGE` on `(_run_id, _source_record_id)` without an update clause.
- Load strategy depends on whether a repeated row adds information:
  - Full snapshot per run (listings): a repeated listing proves the offer was still published.
  - Full snapshot only if changed (GeoMedellín): the whole set is compared with the latest stored run, so removed features are detected. Silver uses the latest `_run_id`.
  - Incremental (Aptologia neighborhoods): insert only records that differ from their latest stored version by `_payload_hash`. Zero records written is a valid `SUCCESS`.
- Save the raw JSON before transforming. Use explicit schemas, UTC timestamps and SHA-256 payload hashes.
- Register both `SUCCESS` and `FAILED` runs in `bronze.ingestion_runs`, using `audited_stage` and `register_run` from Utilities.
- Do not fix data problems in Bronze; they belong to Silver.
- Reference implementation: `01_bronze_ingestion/01_aptologia/02_Aptologia_Neighborhoods_Ingestion.ipynb`.

## Data rules

- Prices are asking prices, not closed transactions. Do not generalize samples to the whole market.
- Every figure derived from Aptologia needs a visible "Datos: Aptologia" link, or "Cálculos propios con datos de Aptologia" when transformed. Not applicable to GeoMedellín-only results.
- Join neighborhoods to communes on `limitecomunacorregimientoid = codigo`, never on `objectid`.
- Codes are strings: they have leading zeros and values such as `Inst_15`.
- Classify special records (`Inst_*`, `AE4`, `SN01`, `SN02`); do not delete them.
- Listing changes are detected in Silver (SCD Type 2) with a hash of business attributes. Do not use `_payload_hash`: it includes `ultima_revision`.
- A listing missing from a run is not necessarily inactive: each run is a partial sample.
- Do not invent business rules or impute missing values without evidence.

## Git workflow

- Work on a feature branch and merge to `main` after the Databricks run is validated.
- Pull before editing. Never edit the same notebook locally and in Databricks at the same time.
- Commits and pull requests are authored by the user only: no `Co-Authored-By` or other Claude attribution lines.

## Status (2026-12-30)

- Done, according to the user's runs: Aptologia listings (3,547 listings with 50 pages per type), Aptologia neighborhood statistics (568 rows, 246 distinct neighborhoods, snapshot 2026-11-07; incremental load confirmed), GeoMedellín neighborhoods (271) and communes (23).
- Bronze review done and validated in Databricks, including `00_Bronze_Setup` and the redesigned GeoMedellín notebooks.
- Then: unify folder names in a separate commit.
- Next: `silver.neighborhoods` and `silver.communes`.

## Known issues

- Aptologia `/avisos` returns up to 24 records per page even when `limit=50`, only pages 0 to 200 are valid (later pages silently return page 0), and `hay_mas` is unreliable.
- Aptologia listings have many missing neighborhoods (71 of 216 in a local test on 2026-12-30), broken casing (`BeléN`) and places outside Medellín (`Rionegro`). Handle in Silver.
- Aptologia `/barrios` still returned snapshot 2026-11-07 on 2026-12-30, although its website says data updates nightly. Clarify before scheduling.
- Aptologia license: the website states CC BY 4.0, the API returns `© Aptologia`. Confirm with them before publishing the dashboard.
- Folder names mix styles, and the README is empty.
