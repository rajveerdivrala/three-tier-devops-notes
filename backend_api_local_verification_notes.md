# Backend API Local/VM Verification Notes

Before containerizing the application or wiring the Nginx reverse proxy, run the FastAPI backend directly in a Python virtual environment to confirm that `/health` and `/items` respond as expected.

## 1. Setup & Start FastAPI Server

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app:app --reload --host 0.0.0.0 --port 8000
```

### What Each Command Does
- `cd backend` — Navigate into the backend source directory.
- `python3 -m venv .venv` — Create an isolated Python virtual environment.
- `source .venv/bin/activate` — Activate the virtual environment so packages stay isolated from system Python.
- `pip install -r requirements.txt` — Install FastAPI, Uvicorn, and other backend dependencies.
- `uvicorn app:app --reload --host 0.0.0.0 --port 8000` — Start the FastAPI server on port `8000` listening on all interfaces (`0.0.0.0`).

## 2. Verify API Endpoints

Open a second terminal (or use your browser/Postman) to test the endpoints:

```bash
curl http://127.0.0.1:8000/health
curl http://127.0.0.1:8000/items
```

*(If testing from outside an EC2 VM, ensure port `8000` is temporarily allowed in the Security Group and replace `127.0.0.1` with `<VM-PUBLIC-IP>`.)*

## 3. Deactivate Environment (After Testing)

```bash
deactivate
```