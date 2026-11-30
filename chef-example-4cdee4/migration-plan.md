# MIGRATION FROM CHEF TO ANSIBLE

This repository contains a Chef-based infrastructure configuration for a multi-service web application stack that includes nginx-based multi-site hosting with SSL, caching services (Redis and Memcached), and a FastAPI application with PostgreSQL backend. The migration involves converting 3 custom Chef cookbooks to Ansible roles, managing encrypted data bags, and replacing external Chef Supermarket dependencies with Ansible Galaxy roles or native modules.

**Migration Scope**: 3 custom cookbooks, 3 external dependencies, encrypted secrets management, multi-site SSL configuration, and comprehensive security hardening.

**Estimated Complexity**: Medium to High - Due to encrypted data bag secrets, SSL certificate management, complex nginx multi-site configuration with dynamic site generation from data bags, and interdependencies between services.

**Estimated Timeline**: 3-4 weeks
- Week 1: Convert nginx-multisite cookbook (most complex)
- Week 2: Convert cache and fastapi-tutorial cookbooks
- Week 3: Implement secrets management with Ansible Vault, testing
- Week 4: Integration testing, documentation, and team training

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

**nginx-multisite**:
- Description: Multi-site nginx web server with SSL/TLS termination, self-signed certificate generation, security hardening (fail2ban, UFW firewall, SSH hardening), and dynamic virtual host configuration from data bags
- Path: cookbooks/nginx-multisite
- Technology: Chef
- Key Features: 
  - Dynamic site configuration from encrypted data bags (3 sites: ci.cluster.local, status.cluster.local, test.cluster.local)
  - Self-signed SSL certificate generation per site with modern TLS 1.2/1.3 protocols
  - Security headers (HSTS, X-Frame-Options, CSP, X-Content-Type-Options, XSS-Protection)
  - HTTP to HTTPS redirection with HTTP/2 support
  - fail2ban integration for intrusion prevention
  - UFW firewall with restrictive defaults (SSH, HTTP, HTTPS only)
  - SSH hardening (disable root login, disable password authentication)
  - Kernel security tuning via sysctl (IP forwarding controls, SYN cookies, etc.)
  - Gzip compression with configurable MIME types
  - Debian-style sites-available/sites-enabled directory structure on RHEL/Fedora
  - Custom lineinfile resource for idempotent file modifications

**cache**:
- Description: Distributed caching layer with Redis (authenticated) and Memcached services, including custom Redis configuration fixes for compatibility
- Path: cookbooks/cache
- Technology: Chef
- Key Features:
  - Redis 6379 with password authentication (requirepass configured)
  - Custom Redis configuration cleanup via Ruby block (removes deprecated replica directives)
  - Redis log directory creation with proper ownership
  - Memcached service configuration
  - SELinux compatibility (Fedora /run/redis path mapping)
  - Dependencies on external cookbooks: memcached ~> 6.0, redisio (pulls selinux ~> 6.2.4)

**fastapi-tutorial**:
- Description: FastAPI Python web application with PostgreSQL database backend, including git-based deployment, Python virtual environment, systemd service management, and database initialization
- Path: cookbooks/fastapi-tutorial
- Technology: Chef
- Key Features:
  - Platform-specific package installation (Python 3, pip, PostgreSQL, development libraries)
  - PostgreSQL initialization on RHEL/Fedora (postgresql-setup --initdb)
  - Git repository cloning from https://github.com/dibanez/fastapi_tutorial.git
  - Python virtual environment creation and dependency installation
  - PostgreSQL database and user provisioning (fastapi/fastapi_password/fastapi_db)
  - Environment file (.env) generation with DATABASE_URL connection string
  - Systemd service configuration for Uvicorn ASGI server (port 8000)
  - Service dependency management (requires network.target and postgresql.service)
  - Root user execution context (security consideration for Ansible migration)

### Infrastructure Files

- **Berksfile**: Chef dependency management defining external cookbook sources
  - Specifies Chef Supermarket as source
  - Local cookbooks: nginx-multisite, cache, fastapi-tutorial (from ./cookbooks/)
  - External dependencies: nginx ~> 12.0, memcached ~> 6.0, redisio ~> 7.2.4 (locked to 8.0.0 in Policyfile)
  - Migration: Replace with Ansible Galaxy requirements.yml or use native Ansible modules

- **Policyfile.rb & Policyfile.lock.json**: Chef policy defining run list and resolved dependencies
  - Run list order: nginx-multisite → cache → fastapi-tutorial
  - Resolved external dependencies: memcached 6.1.0, redisio 8.0.0, selinux 6.2.4
  - Migration: Convert to Ansible playbook with role execution order

- **solo.json & solo.rb**: Chef Solo configuration for local/Vagrant testing
  - Defines node attributes for SSL paths, security settings (fail2ban, UFW, SSH hardening)
  - Configures encrypted data bag secret path
  - Migration: Convert to Ansible inventory variables and ansible.cfg

- **data_bags/nginx_sites/**: Site configuration data for dynamic nginx virtual hosts
  - 3 sites: ci.cluster.local, status.cluster.local, test.cluster.local
  - Each with document_root and ssl_enabled flag
  - Migration: Convert to Ansible host_vars, group_vars, or vars files

- **data_bags/nginx_secrets/site.json**: Encrypted data bag with site authentication token
  - AES-256-CBC encrypted token value
  - Migration: Convert to Ansible Vault encrypted variable file

- **test/fixtures/encrypted_data_bag_secret**: Encryption key for Chef data bags
  - Used by Chef Solo to decrypt sensitive data
  - Migration: Generate new Ansible Vault password file

- **Vagrantfile**: Local development/testing environment using Fedora 42 base image
  - Libvirt provider configuration (2GB RAM, 2 CPUs)
  - Port forwarding: 8080→80, 8443→443
  - Private network: 192.168.121.10
  - Migration: Update to use Ansible provisioner instead of shell script

- **vagrant-provision.sh**: Shell provisioner for Chef Solo installation and execution
  - Migration: Replace with Ansible provisioner in Vagrantfile

### Target Details

Based on the source repository analysis:

- **Operating System**: Fedora 42 (primary), with multi-platform support for Ubuntu 18.04+ and CentOS/RHEL 7+
  - Identified from: Vagrantfile specifies Fedora 42 base box; metadata.rb in all cookbooks supports both Debian and RHEL families
  - Platform-specific logic present for package names (python3-venv vs python3-pip, postgresql-server vs postgresql, libpq-devel vs libpq-dev)
  - SELinux handling in cache cookbook indicates RHEL/Fedora focus
  
- **Virtual Machine Technology**: Libvirt/KVM
  - Identified from: Vagrantfile specifies libvirt provider configuration
  - 2GB RAM, 2 CPUs allocated per VM
  
- **Cloud Platform**: Not specified
  - No cloud provider-specific configurations detected (no AWS CLI, Azure tools, cloud-init configs)
  - Appears to be on-premises or local development environment

## Migration Approach

### Key Dependencies to Address

**External Chef Supermarket Cookbooks to Replace:**

- **nginx cookbook (~> 12.0)**: Not actually used directly in recipes; nginx package installed via native package resource
  - Migration: Use ansible.builtin.package module for nginx installation, no Galaxy role needed

- **memcached cookbook (6.1.0)**: External dependency used in cache cookbook for Memcached service configuration
  - Migration: Replace with native Ansible modules (ansible.builtin.package, ansible.builtin.service, ansible.builtin.template) or geerlingguy.memcached Galaxy role
  - Configuration approach: Use simple package installation and service management, as cookbook includes only basic memcached service setup

- **redisio cookbook (8.0.0)**: External dependency used in cache cookbook for Redis installation and configuration
  - Migration: Replace with geerlingguy.redis Galaxy role or native Ansible modules
  - Special considerations: Custom Redis configuration cleanup logic (removal of deprecated replica-* directives) must be replicated in Ansible
  - Requires selinux cookbook (6.2.4) as transitive dependency - replace with ansible.posix.selinux module

**Community Ansible Galaxy Roles (Recommended):**
- **geerlingguy.redis**: Well-maintained Redis role with extensive configuration options
- **geerlingguy.memcached**: Mature Memcached role with cross-platform support
- **geerlingguy.postgresql**: PostgreSQL installation and configuration role
- **geerlingguy.nginx**: Comprehensive nginx role (optional, as custom configuration is extensive)

### Security Considerations

**Secrets Management Migration:**

- **Encrypted Data Bags → Ansible Vault**:
  - Chef encrypted data bag (nginx_secrets/site.json) contains AES-256-CBC encrypted token
  - Migration: Re-encrypt secrets using Ansible Vault (AES-256 by default)
  - Create new vault file: `ansible-vault create group_vars/all/vault.yml`
  - Store decrypted token value in vault_nginx_site_token variable
  - Update templates to reference {{ vault_nginx_site_token }}

- **Data Bag Secret File**:
  - Current: test/fixtures/encrypted_data_bag_secret (Chef-specific)
  - Migration: Generate Ansible Vault password file: `openssl rand -base64 2048 > .vault_pass`
  - Configure in ansible.cfg: `vault_password_file = .vault_pass`
  - Add to .gitignore to prevent accidental commits

- **Hardcoded Credentials Identified**:
  - **Redis password**: Hardcoded in cache/recipes/default.rb as 'redis_secure_password_123'
    - Migration: Move to Ansible Vault variable (vault_redis_password)
  - **PostgreSQL credentials**: Hardcoded in fastapi-tutorial/recipes/default.rb
    - Database user: 'fastapi'
    - Database password: 'fastapi_password'
    - Database name: 'fastapi_db'
    - Migration: Move all three to Ansible Vault (vault_postgres_user, vault_postgres_password, vault_postgres_db)
  - **FastAPI .env file**: Contains DATABASE_URL with embedded password
    - Migration: Template with Ansible Vault variables

**SSL/TLS Certificate Management:**

- **Self-Signed Certificates**:
  - Current approach: OpenSSL command execution with hard-coded subject DN
  - 3 certificates generated (one per site: ci.cluster.local, status.cluster.local, test.cluster.local)
  - Migration: Use community.crypto.openssl_privatekey and community.crypto.x509_certificate Ansible modules
  - Consider: community.crypto collection for production-grade certificate management

- **Certificate Rotation**:
  - Current: Certificates regenerated only if missing (not_if file exists check)
  - Migration: Implement expiration-based renewal using Ansible certificate validity checks

**SSH Hardening:**

- **Configuration Changes**:
  - Disable root login (PermitRootLogin no)
  - Disable password authentication (PasswordAuthentication no)
  - Migration: Use ansible.posix.lineinfile module or template /etc/ssh/sshd_config with jinja2
  - Alternative: Use geerlingguy.security Ansible role for comprehensive SSH hardening

**Firewall Rules:**

- **UFW Firewall Configuration**:
  - Default deny policy
  - Allow SSH (22/tcp), HTTP (80/tcp), HTTPS (443/tcp)
  - Migration: Use community.general.ufw Ansible module
  - Idempotency: Ensure rules are not duplicated on repeated runs

**fail2ban Integration:**

- **Current Configuration**:
  - fail2ban package installation
  - Custom jail.local template for nginx protection
  - Migration: Use ansible.builtin.template module for jail.local
  - Verify fail2ban service restart handler after configuration changes

**Kernel Security Tuning:**

- **sysctl Configuration**:
  - Custom security parameters in sysctl-security.conf.erb template
  - Migration: Use ansible.posix.sysctl module for idempotent kernel parameter management
  - Apply immediately with sysctl_set: yes parameter

### Technical Challenges

**1. Dynamic Site Generation from Data Bags**:
- **Challenge**: nginx-multisite cookbook iterates over data_bag('nginx_sites') to create virtual hosts, SSL certificates, and document roots dynamically
- **Current Implementation**: 3 data bag items (ci.cluster.local, status.cluster.local, test.cluster.local) each define server_name, document_root, and ssl_enabled flag
- **Migration Strategy**:
  - Convert data bag items to Ansible list of dictionaries in group_vars/all/nginx_sites.yml
  - Use Ansible loops (loop: "{{ nginx_sites }}") with template module for site configuration
  - Use with_items or loop for SSL certificate generation per site
  - Example structure:
    ```yaml
    nginx_sites:
      - name: ci.cluster.local
        document_root: /var/www/ci.cluster.local
        ssl_enabled: true
      - name: status.cluster.local
        document_root: /var/www/status.cluster.local
        ssl_enabled: true
      - name: test.cluster.local
        document_root: /var/www/test.cluster.local
        ssl_enabled: true
    ```
- **Complexity**: Medium - Requires careful loop variable handling in Jinja2 templates

**2. Custom Redis Configuration Cleanup**:
- **Challenge**: cache cookbook uses Ruby block to modify /etc/redis/6379.conf by removing deprecated replica-* directives via regex substitution
- **Current Implementation**: Ruby File.read, gsub!, File.write pattern for in-place modification
- **Migration Strategy**:
  - Option 1: Use ansible.builtin.lineinfile with state=absent for each deprecated directive
  - Option 2: Use ansible.builtin.replace module with regexp for pattern-based removal
  - Option 3: Template entire redis.conf from Jinja2 (most idempotent approach)
- **Recommendation**: Use geerlingguy.redis role with proper configuration options, avoiding deprecated directives entirely
- **Complexity**: Low-Medium - Native Ansible modules handle this pattern well

**3. Platform-Specific Package Management**:
- **Challenge**: Recipes use platform_family? conditionals for Debian vs RHEL package names
- **Current Implementation**:
  - Fedora/RHEL: python3, postgresql-server, libpq-devel, postgresql-setup --initdb
  - Debian/Ubuntu: python3-venv, postgresql, libpq-dev, automatic initialization
- **Migration Strategy**:
  - Use Ansible facts (ansible_os_family) in when conditionals
  - Define platform-specific package maps in vars files:
    ```yaml
    # vars/RedHat.yml
    postgres_packages:
      - postgresql-server
      - postgresql-contrib
      - libpq-devel
    
    # vars/Debian.yml
    postgres_packages:
      - postgresql
      - postgresql-contrib
      - libpq-dev
    ```
  - Use include_vars with ansible_os_family
- **Complexity**: Low - Standard Ansible pattern for multi-platform support

**4. PostgreSQL Initialization on RHEL/Fedora**:
- **Challenge**: RHEL/Fedora requires manual postgresql-setup --initdb before service start
- **Current Implementation**: execute resource with creates guard
- **Migration Strategy**:
  - Use ansible.builtin.command with creates parameter: `creates: /var/lib/pgsql/data/PG_VERSION`
  - Ensure execution before postgresql service start (use handler or task ordering)
  - Alternative: Use geerlingguy.postgresql role which handles initialization
- **Complexity**: Low - Straightforward command module usage

**5. Git Repository Cloning and Python Virtual Environment**:
- **Challenge**: fastapi-tutorial cookbook clones git repo, creates venv, installs requirements
- **Current Implementation**: git resource with sync action, execute resources for venv and pip
- **Migration Strategy**:
  - Use ansible.builtin.git module with version parameter (replaces revision)
  - Use ansible.builtin.command for venv creation with creates guard
  - Use ansible.builtin.pip module with virtualenv parameter for dependencies
  - Example:
    ```yaml
    - name: Clone FastAPI repository
      ansible.builtin.git:
        repo: https://github.com/dibanez/fastapi_tutorial.git
        dest: /opt/fastapi-tutorial
        version: main
    
    - name: Install Python dependencies
      ansible.builtin.pip:
        requirements: /opt/fastapi-tutorial/requirements.txt
        virtualenv: /opt/fastapi-tutorial/venv
        virtualenv_command: python3 -m venv
    ```
- **Complexity**: Low - Native Ansible modules provide better abstractions than Chef

**6. Systemd Service Template Generation**:
- **Challenge**: fastapi-tutorial creates systemd unit file with embedded variables (app_path, service_port)
- **Current Implementation**: file resource with heredoc content and notifies for daemon-reload
- **Migration Strategy**:
  - Create Jinja2 template: templates/fastapi-tutorial.service.j2
  - Use ansible.builtin.template module with notify handler for systemd daemon-reload
  - Handler: `systemd: daemon_reload=yes`
  - Follow with service module to enable and start
- **Complexity**: Low - Standard Ansible pattern for systemd services

**7. Custom lineinfile Resource**:
- **Challenge**: nginx-multisite includes custom resources/lineinfile.rb resource definition
- **Current Implementation**: Not actively used in recipes (no invocations found)
- **Migration Strategy**: Ignore - Ansible has native lineinfile module that is more feature-rich
- **Complexity**: None - No migration needed

**8. Encrypted Data Bag Item Loading**:
- **Challenge**: nginx.rb recipe uses Chef::EncryptedDataBagItem.load to read encrypted token
- **Current Implementation**: Loads 'nginx_secrets/site' data bag and extracts 'token' field
- **Migration Strategy**:
  - Decrypt existing data bag using knife or Chef utilities
  - Re-encrypt value in Ansible Vault
  - Reference in templates as {{ vault_nginx_site_token }}
  - Ensure vault file is encrypted before commit: `ansible-vault encrypt group_vars/all/vault.yml`
- **Complexity**: Low - One-time manual decryption and re-encryption

### Migration Order

The following order minimizes risk and maximizes early value delivery:

**Phase 1: Foundation (Week 1)**
1. **fastapi-tutorial cookbook** (Low complexity, isolated, good test candidate)
   - Fewest dependencies (only PostgreSQL)
   - Clear service boundaries
   - Good candidate for establishing Ansible patterns
   - Deliverable: Working FastAPI application deployment via Ansible

2. **cache cookbook** (Medium complexity, external dependencies)
   - Depends on external cookbooks (memcached, redisio)
   - Custom configuration cleanup logic to replicate
   - No dependencies on other local cookbooks
   - Deliverable: Redis and Memcached services operational

**Phase 2: Complex Services (Week 2)**
3. **nginx-multisite cookbook** (High complexity, most critical)
   - Most complex with dynamic site generation
   - Encrypted data bag integration
   - SSL certificate management
   - Security hardening (fail2ban, UFW, SSH, sysctl)
   - Multiple templates and configuration files
   - Should be last to allow team to establish patterns with simpler cookbooks
   - Deliverable: Multi-site nginx with SSL and security hardening

**Phase 3: Integration & Secrets (Week 3)**
4. **Encrypted data bags migration**
   - Convert nginx_secrets to Ansible Vault
   - Migrate hardcoded credentials to Vault
   - Update all roles to use Vault variables

5. **Infrastructure files migration**
   - Convert solo.json attributes to inventory variables
   - Create ansible.cfg with appropriate settings
   - Update Vagrantfile to use Ansible provisioner

**Phase 4: Testing & Documentation (Week 4)**
6. **Integration testing**
   - Test full playbook execution in Vagrant environment
   - Verify all services start correctly
   - Test SSL certificates and site accessibility
   - Validate security configurations (fail2ban, UFW, SSH)

7. **Documentation and team training**
   - Document Ansible Vault usage
   - Create README with deployment instructions
   - Conduct team walkthrough of new Ansible structure

### Assumptions

**Repository Structure Assumptions:**
- All cookbook paths are relative to repository root (./cookbooks/)
- Data bag paths are relative to repository root (./data_bags/)
- Encrypted data bag secret is in test/fixtures/ directory and not committed to production repositories
- Vagrantfile is used for local development only, not production deployments

**Chef Solo Configuration Assumptions:**
- solo.rb configuration is specific to Vagrant/local testing
- Production deployments may use different cookbook_path or data_bag_path values
- Encrypted data bag secret path in production is assumed to be managed outside the repository

**Technology Stack Assumptions:**
- Primary target OS is Fedora 42 based on Vagrantfile, but cookbooks claim support for Ubuntu 18.04+ and CentOS/RHEL 7+
- Actual production deployments may use different OS versions than Vagrant development environment
- nginx package is installed from distribution repositories (not compiled from source or third-party repos)
- PostgreSQL version is not specified; assumes distribution default version is acceptable
- Redis version is not explicitly specified; redisio cookbook installs from source or distribution packages
- Python 3 version is not pinned; assumes distribution default Python 3.x is compatible with FastAPI tutorial

**Dependency Version Assumptions:**
- Berksfile specifies nginx ~> 12.0 but nginx package is installed natively (nginx cookbook not actually used)
- memcached cookbook 6.0-6.1 and redisio cookbook 7.2.4-8.0.0 version ranges may have breaking changes
- Policyfile.lock.json shows resolved versions (memcached 6.1.0, redisio 8.0.0, selinux 6.2.4)
- Ansible Galaxy equivalents may have different version numbering or feature sets

**Configuration Assumptions:**
- SSL certificates are self-signed and appropriate for development/testing only
- Production deployments would need proper CA-signed certificates (Let's Encrypt, commercial CA, or internal PKI)
- 365-day certificate validity is acceptable for self-signed certificates
- TLS 1.2 and 1.3 protocols are sufficient; no TLS 1.0/1.1 backward compatibility needed
- nginx HTTP/2 support is desired in production
- fail2ban configuration is primarily for nginx protection; other services may need additional jails

**Security Assumptions:**
- Hardcoded credentials in recipes (redis_secure_password_123, fastapi_password) are development placeholders
- Production secrets are managed through encrypted data bags (Chef) or Vault (Ansible)
- SSH key-based authentication is available for Ansible remote execution
- Target hosts allow sudo/root access for Ansible
- UFW firewall rules (SSH, HTTP, HTTPS only) are sufficient; no additional custom ports needed
- Kernel security tuning in sysctl-security.conf.erb is appropriate for all target systems

**Data Bag Content Assumptions:**
- Only 3 nginx sites are configured (ci.cluster.local, status.cluster.local, test.cluster.local)
- All sites have SSL enabled
- Document roots follow pattern /var/www/<site_name>
- Static HTML files in cookbooks/nginx-multisite/files/default/{ci,status,test}/ are the only site content
- No dynamic content, proxying, or upstream application integration for nginx sites (beyond FastAPI on separate port)
- nginx_secrets data bag contains only one item ('site') with one field ('token')

**Service Interdependency Assumptions:**
- nginx-multisite, cache, and fastapi-tutorial are independent services
- FastAPI application does not depend on Redis or Memcached (no session storage or caching integration)
- nginx does not proxy to FastAPI application (runs on separate port 8000)
- Run list order (nginx-multisite → cache → fastapi-tutorial) is not critical for dependencies but may be for bootstrap order

**Development Environment Assumptions:**
- Vagrantfile is the authoritative source for development environment setup
- Port forwarding 8080→80 and 8443→443 is sufficient for local testing
- Private network IP 192.168.121.10 does not conflict with existing network configuration
- 2GB RAM and 2 CPUs are adequate for running all services on a single VM
- Libvirt/KVM is the only supported virtualization provider (no VirtualBox, VMware, or Hyper-V support)

**Migration Process Assumptions:**
- Team has basic Ansible knowledge or will receive training
- Migration will be performed incrementally (one cookbook at a time)
- Existing Chef Solo setup remains operational during migration for rollback capability
- Vagrant environment can be rebuilt for testing Ansible playbooks
- No production downtime is acceptable; blue/green or canary deployment strategy needed
- Git repository structure can be modified to accommodate Ansible directory layout (roles/, group_vars/, etc.)

**Ambiguities and Unclear Areas:**

1. **External Cookbook Usage**:
   - nginx cookbook ~> 12.0 is listed in Berksfile but not explicitly included in recipes
   - Unclear if nginx cookbook was intended for use but abandoned in favor of native resources
   - Migration: Confirm nginx cookbook is truly unused before omitting from Ansible conversion

2. **Redis Configuration Cleanup**:
   - Ruby block removes replica-serve-stale-data, replica-read-only, etc. directives
   - Unclear why these specific directives need removal (redisio cookbook incompatibility? version mismatch?)
   - Migration: Investigate redisio cookbook behavior and determine if cleanup is still needed with Ansible redis role

3. **Static HTML File Deployment**:
   - nginx-multisite deploys index.html from cookbook_file resources
   - Files are in cookbooks/nginx-multisite/files/default/{ci,status,test}/ directories
   - Unclear if these are placeholder files or actual site content
   - Migration: Confirm site content source and whether it should be managed by Ansible or external CMS

4. **FastAPI Application Source**:
   - Clones from https://github.com/dibanez/fastapi_tutorial.git
   - No version pinning beyond 'main' branch
   - Unclear if this is a stable tutorial repository or an example that may change
   - Migration: Consider forking repository or pinning to specific commit SHA for stability

5. **Environment-Specific Configuration**:
   - solo.json contains development configuration
   - Unclear how production configurations differ (different SSL paths? different security settings?)
   - Migration: Identify production vs. development configuration differences before creating Ansible inventory structure

6. **Service User Accounts**:
   - nginx runs as 'nginx' user (created by package)
   - Redis runs as 'redis' user (created by redisio cookbook)
   - FastAPI runs as 'root' user (security concern)
   - Unclear if running FastAPI as root is intentional or oversight
   - Migration: Consider creating dedicated service account for FastAPI application

7. **Database Migration and Seeding**:
   - PostgreSQL database and user creation is handled via sudo -u postgres psql commands
   - No database schema migration or seeding is performed
   - Unclear if FastAPI application handles schema migrations internally (Alembic?) or if manual setup is required
   - Migration: Document application-level database initialization requirements

8. **Monitoring and Logging**:
   - nginx access and error logs configured per site
   - Redis log directory created in /var/log/redis
   - No centralized logging or monitoring configuration
   - Unclear if production deployments have additional monitoring requirements
   - Migration: Consider whether Ansible should configure log shipping or monitoring agents

9. **Backup and Recovery**:
   - No backup configuration for PostgreSQL, Redis, or nginx configurations
   - Unclear if backups are handled externally or if Ansible should manage them
   - Migration: Determine if backup automation should be included in Ansible roles

10. **Certificate Renewal**:
    - Self-signed certificates have 365-day validity
    - No renewal or rotation mechanism
    - Unclear if production uses Let's Encrypt (automated renewal) or manual certificate management
    - Migration: Clarify certificate lifecycle management strategy for Ansible implementation

11. **Network Configuration**:
    - Vagrantfile defines private network 192.168.121.10
    - Commented-out /etc/hosts entries for site names
    - Unclear how DNS resolution works in production or if /etc/hosts manipulation is needed
    - Migration: Determine if Ansible should manage /etc/hosts or if DNS is external

12. **Service Dependencies**:
    - FastAPI systemd service has After=network.target postgresql.service
    - nginx has no explicit service dependencies defined
    - Unclear if service ordering matters in production or if services are on separate hosts
    - Migration: Clarify multi-host vs. single-host deployment architecture
