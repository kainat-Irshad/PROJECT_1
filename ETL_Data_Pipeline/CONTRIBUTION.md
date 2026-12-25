# Air Quality Monitoring of Five Pakistani Cities

## Contribution package: Kainat

**Assigned responsibility:** Data acquisition and ETL pipeline

Owns Open-Meteo extraction for the five cities, data cleaning, validation, loading/upserting into SQLite, current-data refresh logic, and the supplied raw/processed datasets.

## Included files
- `backend/app/__init__.py`
- `backend/app/config.py`
- `backend/app/database.py`
- `backend/app/models.py`
- `backend/app/schemas.py`
- `backend/app/etl.py`
- `backend/app/current_etl.py`
- `backend/data/raw/.gitkeep`
- `backend/data/raw/islamabad_raw.csv`
- `backend/data/raw/karachi_raw.csv`
- `backend/data/raw/lahore_raw.csv`
- `backend/data/raw/rawalpindi_raw.csv`
- `backend/data/raw/sialkot_raw.csv`
- `backend/data/processed/.gitkeep`
- `backend/data/processed/air_quality_cleaned.csv`

## GitHub upload instructions
1. Extract this ZIP.
2. Open the extracted folder and review the included files.
3. Upload the contents to the agreed project repository, preserving the folder paths.
4. Commit with a message describing this contribution.

**Important:** Some shared support modules (such as `config.py`, `database.py`, and `models.py`) are included where needed so this contribution can be understood alongside the project. They are shared integration files, not separate ownership claims. Merge these packages into one project repository; do not run each package as a separate complete application.
