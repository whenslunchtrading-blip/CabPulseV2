# Cab Radar MVP

A simple driver-facing London black cab intelligence app.

## What it does
- Scores 10 London zones
- Lets drivers tap:
  - Picked up fare
  - No fares here
  - Rank full
  - Rank empty
- Updates zone scores live
- Shows the best next area
- Stores recent activity

## Run locally

1. Open a terminal in this folder
2. Create a virtual environment
3. Install requirements
4. Start the app

### macOS / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload
```

### Windows PowerShell

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn main:app --reload
```

Then open:

```text
http://127.0.0.1:8000
```

## Deploy to Render

Create a new Web Service and use:

Build command:

```bash
pip install -r requirements.txt
```

Start command:

```bash
uvicorn main:app --host 0.0.0.0 --port $PORT
```

## Notes
- This MVP uses SQLite for simplicity.
- The scoring model is rule-based, not machine learned.
- Drivers must allow location access for signal buttons to work.
