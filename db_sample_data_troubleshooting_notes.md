# Troubleshooting: App Running but Sample Data Missing (PostgreSQL / 3-Tier Setup)

**Problem Statement:**  
App process (`uvicorn`) is running and reachable on port `8000`, but the sample data line is not showing up in the UI/API response.

---

## Step 1: Verify Containers & Docker Network (`three-tier-net`)

Check that all three containers (`frontend`, `backend`, `db`) are running and attached to the same `three-tier-net` bridge network:

```bash
docker ps -a --format "table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}"
docker network inspect three-tier-net --format '{{range .Containers}}{{.Name}} {{end}}'
```

### Observed Output
```text
NAMES      IMAGE                                       STATUS         PORTS
frontend   rajveerdivrala/three-tier-frontend:latest   Up 6 minutes   0.0.0.0:80->80/tcp, [::]:80->80/tcp
backend    rajveerdivrala/three-tier-backend:latest    Up 6 minutes   0.0.0.0:8000->8000/tcp, [::]:8000->8000/tcp
db         postgres:16-alpine                          Up 6 minutes   5432/tcp
backend db frontend
```
* **Result:** All three containers (`frontend`, `backend`, `db`) are `Up` and connected to `three-tier-net`.

---

## Step 2: Check Backend Logs for DB Errors & API Routes

Search backend logs for database/connection errors:

```bash
docker logs backend --tail 50 | grep -iE "postgres|database|db|error|refused|items|connect|traceback" || docker logs backend --tail 50
```

Full recent logs check:
```bash
docker logs backend --tail 50
```

### Observed Output
```text
INFO:     Started server process [1]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
INFO:     172.18.0.4:60496 - "GET /health HTTP/1.1" 200 OK
INFO:     172.18.0.4:60512 - "GET /items HTTP/1.1" 200 OK
INFO:     172.18.0.4:60520 - "GET /health HTTP/1.1" 200 OK
INFO:     172.18.0.4:60528 - "GET /items HTTP/1.1" 200 OK
INFO:     172.18.0.1:44662 - "GET /api/health HTTP/1.1" 404 Not Found
```

### Key Findings
* Backend routes are exposed at **`/health`** and **`/items`** (NOT `/api/health` or `/api/items`).
* `frontend` (`172.18.0.4`) is already getting **`200 OK`** on both `/health` and `/items`.
* The `404 Not Found` from `172.18.0.1` (Docker bridge gateway) was due to hitting `/api/health` instead of `/health`.

Verify the actual endpoints directly:
```bash
curl -i --max-time 5 http://127.0.0.1:8000/health
curl -i --max-time 5 http://127.0.0.1:8000/items
```

*(Note: If a backend starts before Postgres is ready, restarting containers can help re-establish the connection:)*
```bash
docker restart db backend
curl -i --max-time 5 http://127.0.0.1:8000/items
```

---

## Step 3: Check Schema & Rows Inside the DB Container

First attempt using the default `postgres` user:

```bash
docker exec -it db psql -U postgres -c "\dt"
docker exec -it db psql -U postgres -c "SELECT count(*) FROM items;" || true
docker exec -it db psql -U postgres -c "SELECT * FROM items;"
```

### Observed Error
```text
psql: error: connection to server on socket "/run/postgresql/.s.PGSQL.5432" failed: FATAL:  role "postgres" does not exist
```
* **Root Cause:** The `db` container was started with a custom `POSTGRES_USER` and `POSTGRES_DB`, not the default `postgres` superuser.

---

## Step 4: Find the Actual DB User & Database Name

Check the Postgres environment variables inside the running `db` container:

```bash
docker exec db env | grep -E '^POSTGRES_'
```

### Observed Output
```text
POSTGRES_DB=appdb
POSTGRES_USER=appuser
```

---

## Step 5: Check `items` Table & Rows Using Actual Credentials (`appuser` / `appdb`)

```bash
docker exec -it db psql -U appuser -d appdb -c "\dt"
docker exec -it db psql -U appuser -d appdb -c "SELECT * FROM items;"
curl -s http://127.0.0.1:8000/items
```

### Observed Error
```text
Did not find any relations.
ERROR:  relation "items" does not exist
LINE 1: SELECT * FROM items;
                      ^
```
* **Root Cause:** The database (`appdb`) on the fresh migrated VM is completely empty—the `items` table was never created/seeded.

---

## Step 6: Locate & Apply `init.sql` (Seed the Database)

Find `init.sql` in the repository directory:
```bash
find . -maxdepth 3 -name "init.sql"
```

Run `init.sql` inside the `db` container *(replace path if different)*:
```bash
docker exec -i db psql -U appuser -d appdb < init.sql
```

*(Tip: Keep `CREATE TABLE IF NOT EXISTS` and `INSERT ... ON CONFLICT DO NOTHING` inside `init.sql` so it is safe to re-run.)*

---

## Step 7: Verify Table, Rows & API Response

Confirm the `items` table exists, has rows, and the backend API returns the sample data:

```bash
docker exec -i db psql -U appuser -d appdb -c "\dt" -c "SELECT * FROM items;"
curl -s http://127.0.0.1:8000/items
```

* **Outcome:** Sample data appeared in the DB, API, and frontend UI.

---

## Permanent Fix for `Jenkinsfile.cd`

To prevent `relation "items" does not exist` on future fresh EC2 migrations, add an idempotent DB initialization step in `Jenkinsfile.cd` right after the `db` container starts:

```bash
docker exec -i db psql -U appuser -d appdb < init.sql
```