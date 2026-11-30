# Ansible Role: fastapi_tutorial

Deploy FastAPI Python web application with PostgreSQL backend.

## Description

This role installs and configures a FastAPI Python web application running under uvicorn ASGI server. It clones the FastAPI tutorial application from GitHub, sets up a Python virtual environment, configures PostgreSQL database backend with user and database creation, and deploys systemd service unit for automatic startup and restart capability.

## Requirements

### Collections

This role requires the following Ansible collections:

- `community.postgresql` (>= 2.0.0)

Install the required collections using:

```bash
ansible-galaxy collection install -r meta/requirements.yml
```

### System Packages

The role automatically installs the following system packages:

**RHEL/Fedora:**
- python3
- python3-pip
- git
- postgresql-server
- postgresql-contrib
- libpq-devel
- python3-psycopg2

**Debian/Ubuntu:**
- python3
- python3-pip
- python3-venv
- git
- postgresql
- postgresql-contrib
- libpq-dev
- python3-psycopg2

## Role Variables

### Application Configuration

- `fastapi_tutorial_app_path`: Installation directory for the FastAPI application (default: `/opt/fastapi-tutorial`)
- `fastapi_tutorial_repository`: Git repository URL for the FastAPI tutorial application (default: `https://github.com/dibanez/fastapi_tutorial.git`)
- `fastapi_tutorial_revision`: Git branch or tag to checkout from the repository (default: `main`)
- `fastapi_tutorial_service_port`: TCP port for the FastAPI application to listen on (default: `8000`)

### Service Configuration

- `fastapi_tutorial_service_name`: Name of the systemd service unit (default: `fastapi-tutorial`)
- `fastapi_tutorial_service_user`: User account under which the FastAPI service runs (default: `root`)

### Project Metadata

- `fastapi_tutorial_project_name`: Project name displayed in the FastAPI application (default: `FastAPI Tutorial`)
- `fastapi_tutorial_api_version`: API version displayed in the FastAPI application (default: `1.0.0`)

### Database Configuration (AAP Credentials)

The following variables are **required** and should be injected by AAP credential type at runtime:

- `postgres_username`: PostgreSQL database username
- `postgres_password`: PostgreSQL database password
- `postgres_database`: PostgreSQL database name
- `postgres_host`: PostgreSQL database host

### Security Configuration

- `fastapi_tutorial_secure_logging`: Whether to suppress logging of sensitive credential data (default: `true`)

## Dependencies

None.

## Example Playbook

```yaml
---
- name: Deploy FastAPI Tutorial Application
  hosts: all
  become: true
  
  roles:
    - role: fastapi_tutorial
      vars:
        fastapi_tutorial_app_path: /opt/my-fastapi-app
        fastapi_tutorial_service_port: 8080
        # PostgreSQL credentials injected by AAP at runtime
```

## AAP Integration

This role is designed to integrate with Ansible Automation Platform (AAP) custom credential types. See `aap-configuration/` directory for credential type and credential definitions.

The credential type injects the following variables at runtime:
- `postgres_username`
- `postgres_password`
- `postgres_database`
- `postgres_host`

## Testing

This role includes Molecule tests. To run tests:

```bash
cd ansible/roles/fastapi_tutorial
molecule test
```

## License

Apache-2.0

## Author Information

Created by Migration Tool - Migrated from Chef to Ansible
