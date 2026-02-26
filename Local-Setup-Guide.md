# Local Setup Guide

## Prerequisites

- Python 3.10 or newer
- `pip`
- Git

## Setup Steps (Windows PowerShell)

```powershell
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Run the Application

```powershell
python shyne.py
```

Open `http://localhost:8000`.

## Initialize the Database

Use Flask CLI:

```powershell
$env:FLASK_APP="shyne.py"
flask init-db
```


## Verification

1. App starts with no import errors.
2. `shynebeauty.db` is created.
3. `/` route renders `templates/index.html`.
