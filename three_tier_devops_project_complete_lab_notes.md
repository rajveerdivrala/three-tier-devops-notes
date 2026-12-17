# Three-Tier DevOps Project — Complete Lab Notes

## 1. Project Overview & Architecture

This is a **Three-Tier Web Application** containerized and deployed using Docker and Docker Compose:

1. **Frontend Tier (`nginx:alpine`):** A lightweight web server for serving static HTML/UI and reverse-proxying `/api/` requests to the Backend (Port `80`).
2. **Backend Tier (`python:3.12-slim` + Uvicorn):** REST API and business logic service (Port `8000`).
3. **Database Tier (`postgres:16-alpine`):** Relational database for persistent data storage (Port `5432`).

### Project Directory Structure

```text
three-tier-devops/
├── backend/
│   ├── Dockerfile
│   ├── app.py
│   └── requirements.txt
├── frontend/
│   ├── Dockerfile
│   ├── index.html
│   └── nginx.conf
├── database/
│   └── init.sql
└── docker-compose.yml
```

## 2. Dockerfiles & Nginx Configuration

### 2.1 Backend `Dockerfile` (`backend/Dockerfile`)

Built using the `python:3.12-slim` base image, installing dependencies, and configuring the Uvicorn server:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

### 2.2 Frontend Nginx Configuration (`frontend/nginx.conf`)

Configured Nginx as a reverse proxy so that incoming `/api/` requests are forwarded to `backend:8000`:

```nginx
server {
    listen 80;
    server_name _;

    # Frontend static files (index.html)
    location / {
        root /usr/share/nginx/html;
        index index.html;
        try_files $uri $uri/ /index.html;
    }

    # Reverse proxy /api/* requests to FastAPI backend container on port 8000
    location /api/ {
        proxy_pass http://backend:8000/;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

#### Key Configuration Highlights

* **`listen 80;`:** Configures Nginx to listen for browser requests on port 80.
* **`location /`:** Serves `index.html` from `/usr/share/nginx/html` for standard requests.
* **`location /api/` and `proxy_pass http://backend:8000/;`:** Forwards all `/api/...` calls to the `backend` container on port `8000` within the Docker network (the trailing `/` maps `/api/health` → `http://backend:8000/health` and `/api/items` → `http://backend:8000/items`).
* **`proxy_set_header ...`:** Passes original client and host headers through to the backend.

### 2.3 Frontend `Dockerfile` (`frontend/Dockerfile`)

Updated `Dockerfile` after Trivy security scanning to upgrade Alpine packages (`apk update && apk upgrade --no-cache`), remove default files, and copy custom `index.html` and `nginx.conf`:

```dockerfile
FROM nginx:alpine

RUN apk update && apk upgrade --no-cache \
    && rm -rf /usr/share/nginx/html/* /etc/nginx/conf.d/default.conf

COPY index.html /usr/share/nginx/html/index.html
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

## 3. Architectural Q&A & Key Concepts

### 3.1 Why We Don't Create a Separate `Dockerfile` for the Database

* **Pre-built Official Images:** Official images like PostgreSQL (`postgres:16-alpine`) are already optimized, secure, and production-ready.
* **No Custom Application Code:** There is no custom application code to compile for the database; we only need to pass environment variables (`POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`).
* **Data Persistence via Volumes:** Containers are stateless, so **Docker Volumes** (`pgdata`) are used to persist data instead of building a custom image.
* **When Needed:** A custom `Dockerfile` is only required if you need to permanently bake custom plugins or pre-loaded configurations into the image.

### 3.2 Why Separate `Dockerfile`s for Backend & Frontend (And No Single Combined Image)

* Official Python and Nginx images only provide the bare runtime/server without our source code (`app.py`, `index.html`). Therefore, each service gets its own `Dockerfile` to package its code.
* We **do not combine the entire app into a single `Dockerfile` or image**. Each service builds into its own independent image and is pushed separately to the registry (Docker Hub).
* `docker-compose.yml` is used to orchestrate and connect all three containers together.

### 3.3 3-Tier Architecture: Nginx Reverse Proxy, `/api/health` and `/api/items` Flow

#### 1. How Does the Request Flow Work?

1. The user opens `http://<VM_PUBLIC_IP>` (Port `80`) in the browser, loading `index.html` from Nginx.
2. JavaScript inside `index.html` sequentially sends two API calls:
   * **First call (`/api/health`):** Checks whether the Backend service is healthy and running.
   * **Second call (`/api/items`):** Fetches the list of `items` from PostgreSQL via the Backend.

#### 2. Why Was the `"Backend unreachable"` Error Occurring?

* The browser cannot resolve `backend:8000` directly, so it sends requests to `/api/health` on the same domain/IP.
* Without a `proxy_pass` rule, Nginx looks for `/api/health` in its local static folder (`/usr/share/nginx/html/api/health`) and returns **`404 Not Found`**.
* As soon as the first call (`/api/health`) fails, the JavaScript `catch` block executes, `/api/items` never runs, and the UI displays **`Backend unreachable`**.

#### 3. Why Test Each Tier Independently First? (Best Practice)

* **Independent Verification:** All three tiers were first run and tested independently to confirm each container works on its own:
  * `curl http://localhost:8000/health` and `curl http://localhost:8000/items` → Verified Backend and PostgreSQL connectivity (`status: ok`).
  * `curl http://localhost` → Verified Nginx serves `index.html`.
* **Integration via Reverse Proxy:** Once both tiers passed independently, they were integrated using `proxy_pass` in `nginx.conf` so the browser can access the full 3-tier application through a single entry point (Port `80`).

#### 4. Solution: Reverse Proxy Setup in `nginx.conf`

Create `frontend/nginx.conf` to forward `/api/` traffic to `backend:8000`:

```nginx
server {
    listen 80;
    server_name _;

    # Frontend static files (index.html)
    location / {
        root /usr/share/nginx/html;
        index index.html;
        try_files $uri $uri/ /index.html;
    }

    # Reverse proxy /api/* requests to FastAPI backend container on port 8000
    location /api/ {
        proxy_pass http://backend:8000/;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

#### Key Configuration Highlights

* **`listen 80;`:** Configures Nginx to listen for browser requests on port 80.
* **`location /`:** Serves `index.html` from `/usr/share/nginx/html` for standard requests.
* **`location /api/` and `proxy_pass http://backend:8000/;`:** Forwards all `/api/...` calls to the `backend` container on port `8000` within the Docker network (the trailing `/` maps `/api/health` → `http://backend:8000/health` and `/api/items` → `http://backend:8000/items`).
* **`proxy_set_header ...`:** Passes original client and host headers through to the backend.

## 4. Building & Verifying Docker Images

### 4.1 Build Commands

Built images from inside their respective directories (or by passing `-f` and the build context path):

```bash
# Backend Image Build
cd ~/three-tier-devops/backend
docker build -t my-backend:1.0 .

# Frontend Image Build
cd ~/three-tier-devops/frontend
docker build -t my-frontend:1.0 .
```

* **`-t <name>:<tag>`:** Sets the image name and version tag.
* **`.` (Dot):** Sets the current directory as the **build context** and picks up the `Dockerfile` located there.

### 4.2 Verification Commands & Output Understanding

```bash
docker images
docker image inspect my-backend:1.0
docker history my-backend:1.0
```

* Running `docker images` shows `python:3.12-slim` and `nginx:alpine` alongside `my-backend:1.0` and `my-frontend:1.0` because Docker pulls base images into the local cache first and builds custom layers on top of them.
* The `Running pip as the 'root' user` warning (`WARNING`) during `pip install` is normal inside a container and does not affect the build.

## 5. Orchestrating Three-Tier Application (`docker-compose.yml`)

Created `docker-compose.yml` in the project root to connect all three services (`db`, `backend`, and `frontend`) on a shared bridge network (`app-net`), persist data with a named volume (`pgdata`), and enforce startup health checks:

```yaml
services:
  db:
    image: postgres:16-alpine
    container_name: three-tier-db
    restart: unless-stopped
    environment:
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: apppassword
      POSTGRES_DB: appdb
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./database/init.sql:/docker-entrypoint-initdb.d/init.sql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U appuser -d appdb"]
      interval: 5s
      timeout: 5s
      retries: 5
    networks:
      - app-net

  backend:
    image: three-tier-backend:local
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: three-tier-backend
    restart: unless-stopped
    depends_on:
      db:
        condition: service_healthy
    environment:
      DATABASE_URL: postgresql://appuser:apppassword@db:5432/appdb
    ports:
      - "8000:8000"
    networks:
      - app-net

  frontend:
    image: three-tier-frontend:local
    build:
      context: ./frontend
      dockerfile: Dockerfile
    container_name: three-tier-frontend
    restart: unless-stopped
    depends_on:
      - backend
    ports:
      - "80:80"
    networks:
      - app-net

volumes:
  pgdata:

networks:
  app-net:
    driver: bridge
```

### Key Compose Commands

```bash
cd ~/three-tier-devops
docker compose up -d --build
docker compose ps
```

* **`-d` (Detached Mode):** Runs containers in the background so the terminal remains free.
* **`--build`:** Rebuilds images from Dockerfiles before starting so any latest changes are applied.

## 6. Issues & Troubleshooting Log

### Issue 1: `E212: Can't open file for writing` in Vi/Vim

* **Cause:** The `backend/` directory did not exist yet, or there was a file path/permission issue.
* **Fix:** Created the directory first with `mkdir -p backend` and then saved the file in `vi backend/Dockerfile`.

### Issue 2: `permission denied` on `/var/run/docker.sock` During `docker build`

* **Error Message:**

  ```text
  time="2026-12-16T14:45:15Z" level=error msg="Can't add file /home/ubuntu/three-tier-devops/backend/Dockerfile to tar: io: read/write on closed pipe"
  permission denied while trying to connect to the docker API at unix:///var/run/docker.sock
  ```

* **Root Cause:** After adding the user to the `docker` group (`usermod`), the existing SSH session had not picked up the new group membership (and `newgrp docker` prompted for a password because Ubuntu EC2 instances have no default password).
* **Resolution:**

  ```bash
  sudo usermod -aG docker $USER
  sudo su - $USER
  groups
  ```

  *`sudo su - $USER` starts a fresh login session without requiring a password, immediately activating `docker` group permissions.*

### Issue 3: `unknown shorthand flag: 'd' in -d` / `docker-compose: command not found`

* **Cause:** The Docker Compose plugin was not installed on the system.
* **Resolution:**

  ```bash
  sudo apt-get update
  sudo apt-get install -y docker-compose-plugin
  docker compose version
  ```

### Issue 4: UI Showing `3-Tier DevOps Hands-On Application — Backend unreachable`

* **Symptom & Root Cause:**
  Opening the VM Public IP (`http://<VM_PUBLIC_IP>`) in the browser loaded the Frontend (`index.html`) from port 80, but its JavaScript made requests to `http://<VM_PUBLIC_IP>/api/health`. Nginx did not know how to forward `/api/` requests to the `backend:8000` container, so the call never reached the backend and the page showed `"Backend unreachable"`.

* **Resolution (Added `/api/` Reverse Proxy in Nginx):**

  1. **Created `frontend/nginx.conf`:**

     ```nginx
     server {
         listen 80;
         server_name _;

         # Frontend static files (index.html)
         location / {
             root /usr/share/nginx/html;
             index index.html;
             try_files $uri $uri/ /index.html;
         }

         # Reverse proxy /api/* requests to FastAPI backend container on port 8000
         location /api/ {
             proxy_pass http://backend:8000/;
             proxy_http_version 1.1;
             proxy_set_header Host $host;
             proxy_set_header X-Real-IP $remote_addr;
             proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
             proxy_set_header X-Forwarded-Proto $scheme;
         }
     }
     ```

     *(Note: The trailing `/` in `proxy_pass http://backend:8000/;` routes `/api/health` to `backend:8000/health`.)*

  2. **Updated `frontend/Dockerfile` to use `nginx.conf`:**

     ```dockerfile
     FROM nginx:alpine

     # Remove default static assets and default config
     RUN rm -rf /usr/share/nginx/html/* /etc/nginx/conf.d/default.conf

     # Copy frontend files and custom Nginx reverse-proxy configuration
     COPY index.html /usr/share/nginx/html/index.html
     COPY nginx.conf /etc/nginx/conf.d/default.conf

     EXPOSE 80

     CMD ["nginx", "-g", "daemon off;"]
     ```

  3. **Rebuilt and restarted containers:**

     ```bash
     docker compose up -d --build
     ```

### Issue 5: `KeyError: 'ContainerConfig'` & `E: Unable to locate package docker-compose-plugin`

* **Symptom & Error Messages:**

  1. Running `docker-compose` again produced:

     ```text
     KeyError: 'ContainerConfig'
     ```

  2. Attempting to install the plugin failed with:

     ```bash
     sudo apt-get update
     sudo apt-get install -y docker-compose-plugin
     # Output:
     # E: Unable to locate package docker-compose-plugin
     ```

* **Root Cause:**

  1. The system was running legacy **v1 (`1.29.2`)** at `/usr/bin/docker-compose`, which throws `KeyError: 'ContainerConfig'` with newer Docker Engine versions.
  2. Without the official Docker APT repository configured, `docker-compose-plugin` is unavailable in Ubuntu's default `apt` repos (which only had legacy `docker-compose` v1).

* **Resolution (Added Official Docker APT Repository & Installed `docker-compose-plugin`):**

  ```bash
  sudo apt-get update
  sudo apt-get install -y ca-certificates curl gnupg
  sudo install -m 0755 -d /etc/apt/keyrings
  curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
  sudo chmod a+r /etc/apt/keyrings/docker.gpg

  echo \
    "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
    $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
    sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

  sudo apt-get update
  sudo apt-get install -y docker-compose-plugin
  ```

* **Verification:**

  ```bash
  docker compose version
  # Output:
  # Docker Compose version v5.8.1
  ```

## 7. Security Scanning with Trivy

### 7.1 Installing Trivy on VM

Because `trivy` was not available in Ubuntu's default `apt` repositories, the binary was installed directly to `/usr/local/bin` using the official Aqua Security install script:

```bash
curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sudo sh -s -- -b /usr/local/bin
trivy --version
```

### 7.2 Frontend Image Trivy Scan & Vulnerability Remediation

* **Findings:**
  Scanning the frontend image with Trivy revealed:
  1. **`busybox`:** **HIGH severity** vulnerability (fixed version available).
  2. **`zlib`:** **MEDIUM severity** vulnerability (fixed version available).

* **Root Cause & Fix:**
  Because `nginx`, `busybox`, and `zlib` are all part of the `nginx:alpine` base image:
  1. First, pulled the latest `nginx:alpine` image using `docker pull nginx:alpine`.
  2. Updated `frontend/Dockerfile` to run `apk update && apk upgrade --no-cache` during build so packages like `busybox` and `zlib` are upgraded to their latest patched versions:

```dockerfile
FROM nginx:alpine

RUN apk update && apk upgrade --no-cache \
    && rm -rf /usr/share/nginx/html/* /etc/nginx/conf.d/default.conf

COPY index.html /usr/share/nginx/html/index.html
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

* **Rebuilding Stack & Verification:**
  * Removed old containers (`docker compose down --remove-orphans`) and rebuilt with `docker compose up -d --build` to apply the patched frontend image.

### 7.3 Backend Image Trivy Scan & Filtering Fixable High Vulnerabilities

* **Initial Scan Findings (`three-tier-backend:local`):**
  Scanning `three-tier-backend:local` with Trivy reported the following OS and Python package issues:

  ```text
  # OS Packages (Debian)
  (UNKNOWN: 49, LOW: 669, MEDIUM: 171, HIGH: 54, CRITICAL: 0)

  # Python (python-pkg)
  Total: 10 (UNKNOWN: 0, LOW: 2, MEDIUM: 4, HIGH: 4, CRITICAL: 0)
  ```

* **Fast Triage Approach (Filtering Only Fixable `HIGH` Vulnerabilities):**
  To triage the large volume of findings quickly, the scan was filtered to show only **HIGH severity** vulnerabilities with a **fixed version** available:

  ```bash
  trivy image --severity HIGH --ignore-unfixed three-tier-backend:local
  ```