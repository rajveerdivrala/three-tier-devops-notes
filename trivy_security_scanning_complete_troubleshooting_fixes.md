# Trivy Security Scanning — Complete Troubleshooting & Fixes

This document compiles all **Trivy** security scanning steps, vulnerability findings, root causes, exact CVEs, and remediations performed across the **3-Tier DevOps Hands-On Lab** (**Nginx Frontend + FastAPI Backend + PostgreSQL**).

---

## 1. Installing Trivy on the Ubuntu EC2 VM

### Issue
Running `sudo apt install trivy` failed because `trivy` is not available in Ubuntu's default `apt` repositories:

```text
E: Unable to locate package trivy
```

### Fix / Installation Command
Used the official Aqua Security installation script to place the binary directly in `/usr/local/bin`:

```bash
curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sudo sh -s -- -b /usr/local/bin
trivy --version
```

---

## 2. Frontend Image (`three-tier-frontend:local` / `nginx:alpine`) Scan & Remediation

### Findings
When scanning the frontend image with Trivy, the following fixable vulnerabilities were reported:

| Package | CVE | Severity | Installed Version | Fixed Version |
| :--- | :--- | :--- | :--- | :--- |
| `busybox` (`busybox`, `busybox-binsh`, `ssl_client`) | `CVE-2026-140044` | **HIGH** | `1.37.0-r31` | `1.37.0-r32` |
| `zlib` | `CVE-2026-4738` | **MEDIUM** | `1.3.2-r1` | `1.4-r0` |

### Root Cause
`busybox` and `zlib` are **Alpine Linux base OS packages** (not part of Nginx itself). Building on top of an older cached `nginx:alpine` image without upgrading OS packages leaves known vulnerabilities in place.

### Fix Applied
1. Pulled the latest base image on the VM:
   ```bash
   docker pull nginx:alpine
   ```
2. Updated `frontend/Dockerfile` to run `apk update && apk upgrade --no-cache` during build so Alpine packages (`busybox`, `zlib`, etc.) are upgraded to their latest patched versions:
   ```dockerfile
   FROM nginx:alpine

   RUN apk update && apk upgrade --no-cache \
       && rm -rf /usr/share/nginx/html/* /etc/nginx/conf.d/default.conf

   COPY index.html /usr/share/nginx/html/index.html
   COPY nginx.conf /etc/nginx/conf.d/default.conf

   EXPOSE 80

   CMD ["nginx", "-g", "daemon off;"]
   ```
3. Rebuilt and restarted the stack to apply the patched image:
   ```bash
   docker compose down --remove-orphans
   docker compose up -d --build
   ```

---

## 3. Backend Image (`three-tier-backend:local` / `python:3.12-slim`) Scan & Remediation

### Initial Scan Findings
Scanning `three-tier-backend:local` (based on `python:3.12-slim` / Debian 13.8) reported:

```text
# OS Packages (Debian)
(UNKNOWN: 49, LOW: 669, MEDIUM: 171, HIGH: 54, CRITICAL: 0)

# Python (python-pkg)
Total: 10 (UNKNOWN: 0, LOW: 2, MEDIUM: 4, HIGH: 4, CRITICAL: 0)
```

### Fast Triage Command
To isolate only actionable **HIGH** severity vulnerabilities that have a fixed version available:

```bash
trivy image --severity HIGH --ignore-unfixed three-tier-backend:local
```

### A. Debian OS `HIGH` CVEs & Fix
Key Debian `HIGH` vulnerabilities reported in the base image:
* `libc-bin` / `libc6` — `CVE-2026-136270`
* `libzstd1` — `CVE-2026-124851`
* `login.defs` / `passwd` — `CVE-2026-150246`

**Fix:** Added `apt-get update && apt-get upgrade -y` (while keeping `gcc` and `libpq-dev` for `psycopg2-binary` / build dependencies) in `backend/Dockerfile`.

### B. Python (`python-pkg`) `HIGH` CVEs & Fix
Originally, `backend/requirements.txt` only listed:
* `fastapi==0.115.0`
* `uvicorn==0.30.6`
* `psycopg2-binary==2.9.9`

Trivy flagged transitive/environment Python packages starting with `s`:

| Package | CVE(s) | Severity | Installed Version | Fixed Version |
| :--- | :--- | :--- | :--- | :--- |
| `starlette` | `CVE-2024-47874`, `CVE-2026-48818`, `CVE-2026-54283` | **HIGH** | `0.38.6` | `>= 1.3.1` |
| `setuptools` | `CVE-2025-47273` | **HIGH** | `70.3.0` | `>= 78.1.1` |

**Fix 1 — Updated `backend/requirements.txt`:**
```text
fastapi>=0.115.0
uvicorn==0.30.6
psycopg2-binary==2.9.9
starlette>=1.3.1
setuptools>=78.1.1
```

**Fix 2 — Updated `backend/Dockerfile` to upgrade OS packages, `pip`, requirements, and `setuptools`:**
```dockerfile
RUN apt-get update && apt-get upgrade -y \
    && apt-get install -y --no-install-recommends gcc libpq-dev \
    && rm -rf /var/lib/apt/lists/*

RUN pip install --no-cache-dir --upgrade pip \
    && pip install --no-cache-dir --upgrade -r requirements.txt \
    && pip install --no-cache-dir --upgrade "setuptools>=78.1.1"
```

### C. Rebuild & Verification
Rebuilt the backend image without cache and restarted the stack:

```bash
docker compose down --remove-orphans
docker compose build --no-cache
docker compose up -d
```

Verified the upgraded `setuptools` version inside the running container:

```bash
docker compose exec backend python3 -c "import setuptools; print(setuptools.__version__, setuptools.__file__)"
# Output:
# 84.2.1 /usr/local/lib/python3.12/site-packages/setuptools/__init__.py
```

---

## 4. CI Pipeline Integration (`Jenkinsfile`)

Trivy image scanning was integrated directly into the Jenkins CI pipeline before pushing images to Docker Hub:

```groovy
stage('Trivy Security Scan') {
    steps {
        sh """
            trivy image --exit-code 0 --severity HIGH,CRITICAL ${BACKEND_IMAGE}:${IMAGE_TAG}
            trivy image --exit-code 0 --severity HIGH,CRITICAL ${FRONTEND_IMAGE}:${IMAGE_TAG}
        """
    }
}
```

### Why `--exit-code 0` Was Used Initially
* Running with `--exit-code 0` enables **reporting/visibility mode**—it prints `HIGH` and `CRITICAL` findings in the Jenkins console output without blocking the build and push during initial lab setup.

---

## 5. Planned Next Steps (Hardening Trivy)

1. **Add `--ignore-unfixed`** to the CI Trivy command so unpatchable upstream CVEs do not create false-positive blocks.
2. **Switch `--exit-code 0` → `--exit-code 1`** once fixable `HIGH`/`CRITICAL` issues in both `backend` and `frontend` images are resolved, turning Trivy into a strict CI security gate.