# Alinma Oasis

An Arabic, right-to-left Flutter personal-finance prototype with a FastAPI backend and MySQL persistence.

## Product overview

- **Flutter client:** Arabic RTL screens for the financial overview, savings goals, bills, customer services, and administration.
- **Finance flows:** demo transactions, balances, bills, rewards, savings pots, group-saving records, and beneficiary flows.
- **Backend:** FastAPI endpoints backed by MySQL, with bcrypt password hashing and signed sessions.
- **Visual system:** an oasis-themed interface with bundled artwork and progress visuals.

This is a portfolio prototype. It is not connected to Alinma Bank production services and is not an official bank product. Sample identities and financial values in this repository are synthetic.

## Requirements

- Flutter and Dart compatible with Dart SDK 3.2.6 or later
- Python 3.9 or later
- A local MySQL database configured for the backend

## Run the Flutter client

```powershell
flutter pub get
flutter run --dart-define=OASIS_API_URL=http://127.0.0.1:8000
```

For an Android emulator, use `http://10.0.2.2:8000` as `OASIS_API_URL`.

## Run the API

```powershell
cd backend
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
$env:OASIS_DB_HOST = "127.0.0.1"
$env:OASIS_DB_PORT = "3306"
$env:OASIS_DB_USER = "your-local-user"
$env:OASIS_DB_PASSWORD = "your-local-password"
$env:OASIS_DB_NAME = "oasis_demo"
$env:OASIS_JWT_SECRET = "set-a-unique-random-value-locally"
$env:OASIS_DEMO_PASSWORD = "set-a-local-demo-password"
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

The API reads its database and signing configuration from environment variables. Keep real credentials in your local environment; do not commit them. Bind local development to loopback and review access controls before exposing any instance to a network.

## Release notes

This repository contains source files and synthetic sample data. Local databases, real contact details, compiled APKs, build output, and developer-specific configuration are excluded. No production integration, deployment, or test result is claimed. No license file is supplied.

## Source archive

Download the complete sanitized Flutter and API source package: [enmaapp.zip](./enmaapp.zip).
