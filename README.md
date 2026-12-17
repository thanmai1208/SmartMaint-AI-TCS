# SmartMaint AI — Complete FastAPI Backend

## What is included
A separate REST API backend for the existing SmartMaint AI Streamlit prototype. It does not overwrite or modify your existing `app.py`.

## 1. Add your existing data
Copy these six CSV files from `SmartMaint_AI/data/` into this backend's `data/` folder:
- consumption.csv
- inventory.csv
- machines.csv
- spare_parts.csv
- machine_telemetry.csv
- maintenance_history.csv

## 2. Windows PowerShell
Open PowerShell inside `SmartMaint_AI_Backend`:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
# Optional: use D: for temporary files if C: is almost full
New-Item -ItemType Directory -Force D:\Temp | Out-Null
New-Item -ItemType Directory -Force D:\PipCache | Out-Null
$env:TEMP='D:\Temp'; $env:TMP='D:\Temp'; $env:PIP_CACHE_DIR='D:\PipCache'
python -m pip install --upgrade pip
pip install -r requirements.txt
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

Open http://127.0.0.1:8000/docs and test the APIs.

## 3. Endpoints
- GET `/` — API status
- GET `/health` — health check
- GET `/machines` — machine master data
- GET `/spare-parts` — part-to-machine mapping
- GET `/forecast?horizon=7` — 7, 14 or 30-day forecasts
- GET `/forecast/daily?horizon=7` — individual daily forecast values
- GET `/maintenance` — anomaly-based machine risk indicators
- GET `/inventory` — inventory optimization
- GET `/correlation` — connected maintenance/inventory priorities
- POST `/simulate` — scenario simulation
- GET `/dashboard/summary` — dashboard KPIs

Example POST body for `/simulate`:
```json
{"delay_days":5,"demand_increase":0.2}
```
Here `0.2` means a 20% demand increase.

## Important
- This is a CSV-backed backend, not PostgreSQL yet.
- Keep your current Streamlit app unchanged; this API runs separately on port 8000.
- Forecasting and anomaly analysis run when endpoints are requested.
- Isolation Forest output is an anomaly-based risk indicator, not a verified failure probability.
- The scenario simulator is deterministic what-if analysis, not a validated forecast of real factory outcomes.
- The dataset is synthetic demonstration data. Validate with plant-approved records before operational use.
- CORS is open for local development; restrict it before deployment.
