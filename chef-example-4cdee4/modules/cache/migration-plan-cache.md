---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: This cookbook configures two caching services: a single memcached instance listening on port 11211 with 64MB memory and 1024 max connections, and a single Redis instance on port 6379 with password authentication. The cookbook uses the memcached custom resource for memcached configuration and redisio cookbook for Redis setup, with a configuration hack to remove certain replication-related settings from Redis config.

## Service Type and Instances

**Service Type**: Cache (Memcached + Redis)

**Configured Instances**:

**Memcached Instance**:
- **memcached**: Single default instance
  - Location/Path: Managed by systemd service `memcached.service`
  - Port/Socket: TCP port 11211, UDP port 11211
  - Listen Address: 0.0.0.0 (all interfaces)
  - Key Config:
    - Memory: 64 MB
    - Max connections: 1024
    - Max object size: 1m
    - User: memcache (Debian) / memcached (RHEL)
    - Ulimit: 1024
    - Log path: /var/log/memcached/memcached.log
    - Run directory: /var/run/memcached
    - Log level: info

**Redis Instance**:
- **redis-6379**: Single instance on port 6379
  - Location/Path: Configuration at /etc/redis/6379.conf
  - Port/Socket: TCP port 6379
  - Key Config:
    - Password: redis_secure_password_123 (requirepass)
    - Base PID directory: /run/redis
    - Log directory: /var/log/redis (owner: redis:redis, mode 0755)
    - Configuration hack: Removes replica-serve-stale-data, replica-read-only, repl-ping-replica-period, client-output-buffer-limit, and replica-priority settings from config file

## File Structure

**Recipes:**
```
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb
```

**Resources:**
```
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/resources/memcached_instance.rb
```

**Libraries:**
```
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/libraries/helpers.rb
```

**Attributes:**
```
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb
```

## Module Explanation

The cookbook performs operations in this order:

1. **cache::default** (`cookbooks/cache/recipes/default.rb`):
   - Sets Redis configuration attributes:
     - node.default['redisio']['servers']: Array with 1 server config (port: 6379, requirepass: redis_secure_password_123, replicaservestaledata: nil)
     - node.default['redisio']['base_piddir']: /run/redis
   - Includes memcached::default recipe
   - Includes redisio recipe (external dependency)
   - Creates Redis log directory: /var/log/redis (owner: redis, group: redis, mode: 0755, recursive: true)
   - Executes ruby_block 'fix_redis_config' to modify /etc/redis/6379.conf by removing lines matching: ^replica-serve-stale-data.*$, ^replica-read-only.*$, ^repl-ping-replica-period.*$, ^client-output-buffer-limit.*$, ^replica-priority.*$
   - Includes redisio::enable recipe (external dependency)
   - Resources: directory (1), ruby_block (1), include_recipe (3)

2. **memcached::default** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Uses custom resource: memcached_instance['memcached']
   - Configuration properties:
     - memory: 64 (MB)
     - port: 11211
     - udp_port: 11211
     - listen: 0.0.0.0
     - maxconn: 1024
     - max_object_size: 1m
     - ulimit: 1024
     - user: platform-dependent (memcache on Debian, memcached on RHEL)
   - Actions: [:start, :enable]
   - Resources: memcached_instance (1)

3. **memcached_instance resource** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/resources/memcached_instance.rb`):
   - Triggers include_recipe 'memcached::_package' internally
   - Creates systemd unit file: /etc/systemd/system/memcached.service
   - Disables default memcached instance (if exists)
   - Removes default config files: /etc/memcached.conf, /etc/sysconfig/memcached, /etc/default/memcached
   - Systemd service configuration includes:
     - User: memcache or memcached (platform-dependent)
     - LimitNOFILE: 1024
     - ExecStart: /usr/bin/memcached -m 64 -u [user] -c 1024 -I 1m -U 11211 -p 11211 -l 0.0.0.0 -v
     - Security hardening: PrivateTmp, ProtectSystem=full, NoNewPrivileges, PrivateDevices, CapabilityBoundingSet
     - Restart policy: on-failure
   - Resources: systemd_unit (1), service (2), include_recipe (1)

4. **memcached::_package** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/_package.rb`):
   - Installs memcached package (latest from repos)
   - Creates memcached system group (platform-dependent name)
   - Creates memcached system user:
     - System user: true
     - Manage home: false
     - Home: /nonexistent
     - Comment: Memcached
     - Shell: /bin/false
     - Actions: create, lock
   - Creates log directory: /var/log/memcached (owner: memcache/memcached, mode 0755)
   - Creates run directory: /var/run/memcached (owner: memcache/memcached, mode 0755)
   - Resources: package (1), group (1), user (1), directory (2)

## Dependencies

**External cookbook dependencies**:
- memcached ~> 6.0
- redisio (version not specified)

**System package dependencies**:
- memcached (installed by memcached::_package)
- redis-server (installed by redisio cookbook)

**Service dependencies**:
- memcached.service (systemd service for memcached instance)
- redis@6379.service or redis_6379.service (systemd service created by redisio)

**Platform support**:
- Ubuntu >= 18.04
- CentOS >= 7.0

## Credentials

**Detection Summary**: 1 credential detected across 1 file

**Source**:
  - **Provider**: Hardcoded
  - **URL**: N/A
  - **Path**: N/A

### Redis Password

- **Variable(s)**: `node.default['redisio']['servers'][0]['requirepass']`
- **Source file(s)**: `cookbooks/cache/recipes/default.rb`
- **Current storage**: Hardcoded (plaintext in recipe file)
- **Usage context**: Redis authentication password (requirepass directive) for the Redis instance on port 6379. This password is required for all client connections to Redis. Currently set to "redis_secure_password_123" and should be replaced with a secure credential from AAP vault.

## Checks for the Migration

**Files to verify**:
- Memcached systemd unit: /etc/systemd/system/memcached.service
- Memcached log directory: /var/log/memcached/
- Memcached log file: /var/log/memcached/memcached.log
- Memcached run directory: /var/run/memcached/
- Redis configuration: /etc/redis/6379.conf
- Redis log directory: /var/log/redis/
- Redis PID directory: /run/redis/
- Deleted default configs: /etc/memcached.conf, /etc/sysconfig/memcached, /etc/default/memcached (should not exist)

**Service endpoints to check**:
- Memcached TCP port: 11211 (listening on 0.0.0.0)
- Memcached UDP port: 11211 (listening on 0.0.0.0)
- Redis TCP port: 6379

**Templates rendered**:
- None (memcached_instance creates systemd unit via inline content; redisio cookbook templates not visible in execution tree)

## Pre-flight checks

```bash
# ============================================================================
# MEMCACHED INSTANCE: memcached
# ============================================================================

# Service status
systemctl status memcached
systemctl is-enabled memcached
systemctl is-active memcached
ps aux | grep memcached | grep -v grep

# Memcached connectivity and functionality
echo "stats" | nc localhost 11211
echo -e "version\nquit" | nc localhost 11211

# Test set/get operation
echo -e "set test_key 0 60 5\r\nhello\r\nget test_key\r\nquit" | nc localhost 11211

# Check memcached statistics
echo -e "stats\nquit" | nc localhost 11211 | grep -E 'curr_connections|total_connections|bytes|limit_maxbytes|threads'
echo -e "stats settings\nquit" | nc localhost 11211 | grep -E 'maxconns|maxbytes|tcp_port|udp_port'

# Verify configuration parameters
echo -e "stats settings\nquit" | nc localhost 11211 | grep maxbytes  # should show 67108864 (64MB)
echo -e "stats settings\nquit" | nc localhost 11211 | grep maxconns  # should show 1024
echo -e "stats settings\nquit" | nc localhost 11211 | grep -E 'tcp_port|udp_port'  # should show 11211

# Configuration file verification
cat /etc/systemd/system/memcached.service
grep -E 'ExecStart|User|LimitNOFILE' /etc/systemd/system/memcached.service
systemctl cat memcached | grep -E 'ExecStart|User|LimitNOFILE|PrivateTmp|ProtectSystem'

# Verify deleted default configs
test ! -f /etc/memcached.conf && echo "Default config removed: /etc/memcached.conf" || echo "ERROR: /etc/memcached.conf still exists"
test ! -f /etc/sysconfig/memcached && echo "Default config removed: /etc/sysconfig/memcached" || echo "ERROR: /etc/sysconfig/memcached still exists"
test ! -f /etc/default/memcached && echo "Default config removed: /etc/default/memcached" || echo "ERROR: /etc/default/memcached still exists"

# User and group verification
id memcache || id memcached
getent passwd memcache || getent passwd memcached
getent group memcache || getent group memcached

# Directory permissions
ls -ld /var/log/memcached
ls -ld /var/run/memcached
test -d /var/log/memcached && stat -c "%a %U:%G" /var/log/memcached  # should show 755 memcache:memcache or memcached:memcached
test -d /var/run/memcached && stat -c "%a %U:%G" /var/run/memcached  # should show 755 memcache:memcache or memcached:memcached

# Logs
tail -f /var/log/memcached/memcached.log
journalctl -u memcached -f
journalctl -u memcached --no-pager -n 50

# Network listening - verify both TCP and UDP
netstat -tulpn | grep 11211
ss -tulpn | grep 11211
lsof -i :11211

# Process limits
cat /proc/$(pgrep memcached)/limits | grep -E 'open files|processes'  # Max open files should be 1024

# ============================================================================
# REDIS INSTANCE: redis-6379
# ============================================================================

# Service status
systemctl status redis@6379 || systemctl status redis_6379 || systemctl status redis-server
ps aux | grep redis | grep -v grep

# Redis connectivity with authentication
redis-cli -p 6379 -a redis_secure_password_123 ping  # should return PONG

# Test connection fails without password
redis-cli -p 6379 ping 2>&1 | grep -i "NOAUTH"  # should show authentication required error

# Redis info and statistics
redis-cli -p 6379 -a redis_secure_password_123 INFO server
redis-cli -p 6379 -a redis_secure_password_123 INFO memory
redis-cli -p 6379 -a redis_secure_password_123 INFO stats
redis-cli -p 6379 -a redis_secure_password_123 INFO replication

# Test basic Redis operations
redis-cli -p 6379 -a redis_secure_password_123 SET test_key "test_value"
redis-cli -p 6379 -a redis_secure_password_123 GET test_key  # should return "test_value"
redis-cli -p 6379 -a redis_secure_password_123 DEL test_key

# Configuration file verification
cat /etc/redis/6379.conf
grep -i requirepass /etc/redis/6379.conf  # should show: requirepass redis_secure_password_123
grep -i port /etc/redis/6379.conf  # should show: port 6379

# Verify config hack - these lines should NOT exist
grep -E 'replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority' /etc/redis/6379.conf
# Above command should return nothing - these lines were removed by ruby_block

# User and group verification
id redis
getent passwd redis
getent group redis

# Directory permissions
ls -ld /var/log/redis
ls -ld /run/redis
stat -c "%a %U:%G" /var/log/redis  # should show 755 redis:redis
test -d /run/redis && stat -c "%a %U:%G" /run/redis  # should show redis:redis ownership

# Logs
tail -f /var/log/redis/redis_6379.log || tail -f /var/log/redis/6379.log
journalctl -u redis@6379 -f || journalctl -u redis_6379 -f
grep -i error /var/log/redis/*.log | tail -20

# Network listening
netstat -tulpn | grep 6379
ss -tlnp | grep redis
lsof -i :6379

# Redis connection count
redis-cli -p 6379 -a redis_secure_password_123 CLIENT LIST | wc -l

# Memory usage
redis-cli -p 6379 -a redis_secure_password_123 INFO memory | grep -E 'used_memory_human|used_memory_peak_human|maxmemory'

# ============================================================================
# COMBINED SYSTEM CHECKS
# ============================================================================

# Verify both services are running
systemctl is-active memcached && systemctl is-active redis@6379 || systemctl is-active redis_6379
echo "Both caching services status:"
systemctl status memcached --no-pager -l
systemctl status redis@6379 --no-pager -l || systemctl status redis_6379 --no-pager -l

# Network ports summary
echo "=== All cache service ports ==="
netstat -tulpn | grep -E '11211|6379'
ss -tlnp | grep -E 'memcached|redis'

# Overall resource usage
echo "=== Cache services resource usage ==="
ps aux | grep -E 'memcached|redis' | grep -v grep
top -b -n 1 | grep -E 'memcached|redis'
```