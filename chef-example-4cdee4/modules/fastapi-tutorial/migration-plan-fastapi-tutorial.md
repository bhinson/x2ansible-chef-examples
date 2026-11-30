---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys a FastAPI Python web application with PostgreSQL database backend. It installs a single FastAPI tutorial application instance listening on port 8000, cloned from GitHub, running in a Python virtual environment, with PostgreSQL database connection. The service runs as a systemd unit with automatic restart capability.

## Service Type and Instances

**Service Type**: Application Server (Python FastAPI Web Application)

**Configured Instances**:

- **fastapi-tutorial**: Single FastAPI application service
  - Location/Path: /opt/fastapi-tutorial
  - Port: 8000 (HTTP, bound to 0.0.0.0)
  - Repository: https://github.com/dibanez/fastapi_tutorial.git (branch: main)
  - Runtime: Python 3 with uvicorn ASGI server
  - Database: PostgreSQL (fastapi_db database, fastapi user)
  - Service Type: systemd unit (fastapi-tutorial.service)
  - Working Directory: /opt/fastapi-tutorial
  - Virtual Environment: /opt/fastapi-tutorial/venv
  - Configuration: .env file with DATABASE_URL, PROJECT_NAME, API_VERSION

## File Structure

**Recipes:**
```
recipes/default.rb
```

**Providers:**
```
(none - no custom resources used)
```

**Templates:**
```
(none - all configuration files created with inline content)
```

**Attributes:**
```
attributes/default.rb
```

**Files:**
```
(none - no static files deployed)
```

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   
   - **Platform-specific package installation** (conditional on platform family):
     - If RHEL/Fedora family:
       - Installs packages: python3, python3-pip, git, postgresql-server, postgresql-contrib, libpq-devel
       - Initializes PostgreSQL database cluster via `postgresql-setup --initdb`
         - Creates /var/lib/pgsql/data/PG_VERSION (idempotent check)
     - If Debian/Ubuntu family:
       - Installs packages: python3, python3-pip, python3-venv, git, postgresql, postgresql-contrib, libpq-dev
   
   - Creates application directory /opt/fastapi-tutorial
     - Owner: root, Group: root, Mode: 0755, Recursive: true
   
   - Clones Git repository from https://github.com/dibanez/fastapi_tutorial.git
     - Branch: main
     - Destination: /opt/fastapi-tutorial
     - Action: sync (updates on each run)
   
   - Creates Python virtual environment
     - Command: `python3 -m venv /opt/fastapi-tutorial/venv`
     - Creates: /opt/fastapi-tutorial/venv (idempotent check)
   
   - Installs Python dependencies from requirements.txt
     - Command: `/opt/fastapi-tutorial/venv/bin/pip install -r /opt/fastapi-tutorial/requirements.txt`
     - Working directory: /opt/fastapi-tutorial
     - Action: runs on every Chef execution
   
   - Configures PostgreSQL service
     - Enables and starts postgresql service
   
   - Creates PostgreSQL database and user
     - Commands executed via sudo -u postgres psql:
       - CREATE USER fastapi WITH PASSWORD 'fastapi_password';
       - CREATE DATABASE fastapi_db OWNER fastapi;
       - GRANT ALL PRIVILEGES ON DATABASE fastapi_db TO fastapi;
     - Uses `|| true` for idempotency (ignores errors if already exists)
   
   - Deploys .env configuration file
     - Path: /opt/fastapi-tutorial/.env
     - Content: PROJECT_NAME="FastAPI Tutorial", API_VERSION=1.0.0, DATABASE_URL=postgresql://fastapi:fastapi_password@localhost/fastapi_db
     - Mode: 0644, Owner: root, Group: root
   
   - Deploys systemd service unit file
     - Path: /etc/systemd/system/fastapi-tutorial.service
     - Service configuration:
       - Description: FastAPI Tutorial Service
       - After: network.target, postgresql.service
       - Type: simple
       - User: root
       - WorkingDirectory: /opt/fastapi-tutorial
       - Environment: PATH=/opt/fastapi-tutorial/venv/bin
       - ExecStart: `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000`
       - Restart: always
       - WantedBy: multi-user.target
     - Mode: 0644, Owner: root, Group: root
     - Notifies: systemctl daemon-reload (immediately)
   
   - Reloads systemd daemon
     - Command: `systemctl daemon-reload`
     - Action: nothing (only triggered by notification)
   
   - Enables and starts fastapi-tutorial service
     - Service: fastapi-tutorial
     - Actions: enable, start

   **Resources**: package (2 conditional), execute (4), directory (1), git (1), service (2), file (2)

## Dependencies

**External cookbook dependencies**: None

**System package dependencies**: 
- RHEL/Fedora: python3, python3-pip, git, postgresql-server, postgresql-contrib, libpq-devel
- Debian/Ubuntu: python3, python3-pip, python3-venv, git, postgresql, postgresql-contrib, libpq-dev

**Service dependencies**: 
- postgresql (systemd service)
- fastapi-tutorial (systemd service)

## Credentials

**Detection Summary**: 1 credential detected across 1 file

**Source**:
  - **Provider**: Hardcoded
  - **URL**: N/A
  - **Path**: N/A

### Database Password

- **Variable(s)**: `'fastapi_password'`
- **Source file(s)**: 
  - `recipes/default.rb` (CREATE USER command)
  - `recipes/default.rb` (DATABASE_URL in .env file)
- **Current storage**: Hardcoded string in recipe code
- **Usage context**: PostgreSQL database authentication for user 'fastapi', embedded in DATABASE_URL connection string (postgresql://fastapi:fastapi_password@localhost/fastapi_db), used by FastAPI application to connect to PostgreSQL database

**Security Note**: The password 'fastapi_password' is hardcoded in plain text in the recipe. This should be replaced with a vault-managed credential in the Ansible migration. The Solutions Architect should configure this in AAP using either ansible-vault for encrypted variables, AAP Custom Credentials for external secret management, or HashiCorp Vault integration if available.

## Checks for the Migration

**Files to verify**:
- /opt/fastapi-tutorial/ (application directory, Git repository clone)
- /opt/fastapi-tutorial/venv/ (Python virtual environment)
- /opt/fastapi-tutorial/requirements.txt (Python dependencies file from repository)
- /opt/fastapi-tutorial/.env (environment configuration file)
- /opt/fastapi-tutorial/app/main.py (FastAPI application entry point from repository)
- /etc/systemd/system/fastapi-tutorial.service (systemd unit file)
- /var/lib/pgsql/data/PG_VERSION (RHEL/Fedora - PostgreSQL data directory)
- /var/lib/postgresql/ (Debian/Ubuntu - PostgreSQL data directory)

**Service endpoints to check**:
- Port 8000: HTTP service listening on 0.0.0.0 (all interfaces)
- Port 5432: PostgreSQL database (localhost only by default)

**Configuration files created**:
- /opt/fastapi-tutorial/.env (1 file)
- /etc/systemd/system/fastapi-tutorial.service (1 file)

**Templates rendered**: None (all configuration files created with inline content via file resources)

## Pre-flight checks

```bash
# Service status - fastapi-tutorial
systemctl status fastapi-tutorial
systemctl is-enabled fastapi-tutorial
systemctl is-active fastapi-tutorial
ps aux | grep uvicorn | grep -v grep

# Service status - PostgreSQL
systemctl status postgresql
systemctl is-enabled postgresql
systemctl is-active postgresql
ps aux | grep postgres | grep -v grep

# FastAPI application health check - fastapi-tutorial instance
curl -I http://localhost:8000
curl -s http://localhost:8000/docs
curl -s http://localhost:8000/redoc
curl -s http://localhost:8000/ | head -20

# Network listening - fastapi-tutorial on port 8000
netstat -tulpn | grep 8000
ss -tlnp | grep 8000
lsof -i :8000

# Network listening - PostgreSQL on port 5432
netstat -tulpn | grep 5432
ss -tlnp | grep 5432
lsof -i :5432

# Database connectivity - verify fastapi user and fastapi_db database
psql -h localhost -U fastapi -d fastapi_db -c "SELECT version();"
psql -h localhost -U fastapi -d fastapi_db -c "SELECT current_database(), current_user;"
psql -h localhost -U postgres -c "SELECT usename FROM pg_user WHERE usename='fastapi';"
psql -h localhost -U postgres -c "SELECT datname FROM pg_database WHERE datname='fastapi_db';"

# Application directory and files - fastapi-tutorial
ls -lah /opt/fastapi-tutorial/
ls -lah /opt/fastapi-tutorial/venv/
ls -lah /opt/fastapi-tutorial/.env
cat /opt/fastapi-tutorial/.env

# Git repository verification - fastapi-tutorial
cd /opt/fastapi-tutorial && git remote -v
cd /opt/fastapi-tutorial && git branch
cd /opt/fastapi-tutorial && git log --oneline -n 5

# Python virtual environment - fastapi-tutorial
/opt/fastapi-tutorial/venv/bin/python --version
/opt/fastapi-tutorial/venv/bin/pip list | grep -E 'fastapi|uvicorn|sqlalchemy|psycopg2'

# Systemd service file - fastapi-tutorial
cat /etc/systemd/system/fastapi-tutorial.service
systemctl cat fastapi-tutorial.service

# Application logs - fastapi-tutorial
journalctl -u fastapi-tutorial -n 50 --no-pager
journalctl -u fastapi-tutorial -f

# PostgreSQL logs (platform-specific)
tail -f /var/lib/pgsql/data/log/postgresql-*.log
journalctl -u postgresql -n 50 --no-pager
tail -f /var/log/postgresql/postgresql-*-main.log

# Database initialization check (RHEL/Fedora)
ls -lah /var/lib/pgsql/data/PG_VERSION
cat /var/lib/pgsql/data/PG_VERSION

# Process ownership and working directory - fastapi-tutorial
ps aux | grep uvicorn | grep -v grep
lsof -p $(pgrep -f "uvicorn app.main:app") | grep /opt/fastapi-tutorial

# Application response time - fastapi-tutorial
time curl -s http://localhost:8000/ > /dev/null
curl -s http://localhost:8000/openapi.json | python3 -m json.tool | head -20

# Database connection from application - fastapi-tutorial
journalctl -u fastapi-tutorial -n 100 --no-pager | grep -i -E 'database|postgres|connect'

# Service restart test - fastapi-tutorial
systemctl restart fastapi-tutorial
sleep 5
systemctl status fastapi-tutorial
curl -I http://localhost:8000

# Dependency verification - fastapi-tutorial
systemctl list-dependencies fastapi-tutorial
systemctl list-dependencies fastapi-tutorial --reverse
```