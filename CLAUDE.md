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
- Shared helpers live in `06_utilities/Utilities.ipynb`. Load them with a path relative to the notebook, without extension: `%run ../../06_utilities/Utilities`.
- Unity Catalog: `medellin_rental.{bronze,silver,gold}`. Raw JSON: `/Volumes/medellin_rental/bronze/raw/<source>/<entity>/`.

## Bronze rules

- Snapshots are immutable: insert-only `MERGE` on `(_run_id, _source_record_id)`.
- Save the raw JSON before transforming. Use explicit schemas, UTC timestamps and SHA-256 payload hashes.
- Register both `SUCCESS` and `FAILED` runs in `bronze.ingestion_runs`.
- Do not fix data problems in Bronze; they belong to Silver.
- Reference implementation: `01_bronze_ingestion/01_aptologia/02_Aptologia_Neighborhoods_Ingestion.ipynb`.

## Data rules

- Prices are asking prices, not closed transactions. Do not generalize samples to the whole market.
- Every figure derived from Aptologia needs a visible "Datos: Aptologia" link, or "Cálculos propios con datos de Aptologia" when transformed. Not applicable to GeoMedellín-only results.
- Join neighborhoods to communes on `limitecomunacorregimientoid = codigo`, never on `objectid`.
- Codes are strings: they have leading zeros and values such as `Inst_15`.
- Classify special records (`Inst_*`, `AE4`, `SN01`, `SN02`); do not delete them.
- Do not invent business rules or impute missing values without evidence.

## Git workflow

- Work on a feature branch and merge to `main` after the Databricks run is validated.
- Pull before editing. Never edit the same notebook locally and in Databricks at the same time.
- Commits and pull requests are authored by the user only: no `Co-Authored-By` or other Claude attribution lines.

## Status (2026-12-30)

- Done, according to the user's runs: Aptologia listings sample (112 rows), Aptologia neighborhood statistics (568 rows, 246 distinct neighborhoods, snapshot 2026-11-07), GeoMedellín neighborhoods (271) and communes (23).
- Next: `silver.neighborhoods` and `silver.communes`.

## Known issues

- Listings notebook: `MERGE` updates matched rows, and its `%run` path is probably wrong.
- Listings API returns 24 records per page even when `limit=50`.
- GeoMedellín notebooks do not register failed runs.
- Aptologia `/barrios` still returned snapshot 2026-11-07 on 2026-12-30, although its website says data updates nightly. Clarify before scheduling.
- Aptologia license: the website states CC BY 4.0, the API returns `© Aptologia`. Confirm with them before publishing the dashboard.
- Folder names mix styles, and the README is empty.
