---
name: pm2-systemd-watchdog
description: Monitor and harden Linux PM2 and systemd user services.
version: 1.0.0
author: Bagas Cihuy & Hermes Agent
license: MIT
platforms: [linux]
metadata:
  hermes:
    tags: [pm2, systemd, watchdog, process-management, systems-engineering, linux]
    related_skills: [sqlite-production-hardening, cloudflare-tunnel-sentinel]
---

# PM2 & Systemd Process Sentinel

Operational watchdog and hardening discipline for persistent Linux daemons, microservices, and user-space service supervisors.

## When to Use

- Inspecting production daemons across PM2 and systemd user services.
- Mitigating fast restart loops, runaway memory consumption, or zombie/orphan workers.
- Tuning ecosystem configurations (`max_memory_restart`, `exp_backoff_restart_delay`).
- Ensuring systemd user linger permanence and zero-downtime microservice reloads.

## Prerequisites

- Linux host running PM2 and systemd user instance.
- User lingering enabled (`loginctl show-user $USER | grep Linger=yes`).
- Python 3.8+ for automated health probes.

## Quick Reference

```bash
# Run unified sentinel audit
python3 ~/.hermes/skills/systems-engineering/pm2-systemd-watchdog/scripts/sentinel_audit.py

# Check user lingering
loginctl show-user ubuntu | grep Linger

# Inspect systemd user units
systemctl --user status

# Inspect PM2 process table and memory
pm2 jlist | jq '.[] | {name: .name, status: .pm2_env.status, mem_mb: (.monit.memory/1048576 | round), restarts: .pm2_env.restart_time}'
```

## Procedure

1. **Audit Live State**:
   Run `sentinel_audit.py` to evaluate both PM2 and Systemd units in a single sub-second pass. Check for processes with errored states, excessive restarts, or memory usage approaching server thresholds.

2. **Diagnose Process Instability**:
   If restarts exceed 50 with low uptime (< 1h), inspect logs immediately:
   ```bash
   pm2 logs <app-name> --lines 50 --nostream
   ```
   Identify root cause (unhandled rejection, port conflict, missing environment variable).

3. **Enforce Memory Caps**:
   For memory-heavy workers (ML inference, Puppeteer headless browsers), declare explicit limits in `ecosystem.config.js`:
   - `max_memory_restart`: "700M"
   - `exp_backoff_restart_delay`: 2000
   - `kill_timeout`: 5000

4. **Verify Systemd User Linger**:
   Verify lingering is active:
   ```bash
   loginctl show-user ubuntu | grep Linger
   ```
   If missing, enable lingering to guarantee daemons survive SSH disconnects.

5. **Commit Configuration**:
   After adjusting processes, persist PM2 dump:
   ```bash
   pm2 save
   ```

## Intentional shutdown and persistence

1. Map the requested process to its actual owner before stopping it: systemd user/system units, PM2, Docker, or an application's built-in supervisor. Inspect only safe identity/status fields; raw command lines and full environment dumps can expose tokens.
2. Stop only the authorized component and disable its restart path together. For a user unit use `systemctl --user disable --now <unit>`; for PM2 use `pm2 stop <name>` then `pm2 save`; for Docker use `docker update --restart=no <container>` then `docker stop <container>`. Check system units separately when applicable. Preserve application services when the requested target is their tunnel.
3. Read back both runtime and persisted intent: systemd active/enabled states, PM2 live status plus the matching saved dump entry, Docker running state plus restart policy, and application-managed enable/running flags. Do not resurrect or reboot unrelated services just to test persistence.
4. Treat an intentionally stopped component as success for a shutdown request, not as a watchdog fault to repair. Report unaffected services separately; a generic all-services-healthy gate is inappropriate for deliberate shutdown.

For Cloudflare connectors shared across hosts, follow `cloudflare-tunnel-sentinel`: stop local connectors without revoking the shared token, and include application-managed tunnels in discovery.

## 9router runtime and combo checks

- For its built-in tunnel, inspect the installed CLI API client before guessing endpoint paths or editing state files. When the installed client exports them, use `disableTunnel()` and read back `getTunnelStatus()` through that same client; it handles the local authentication conventions. Extract only success/HTTP status and tunnel enabled/running flags, not URLs or credentials. Keep the router itself running.

- Resolve the actual Node executable before writing a unit: `/usr/bin/node` can be obsolete even when interactive `node` is current. Check both versions; use the verified absolute executable path. Avoid competing CLI and systemd listeners on port 20128; stop only the identified old process before starting the unit.
- Probe `/v1/models`, not just the dashboard. In 9router 0.5.95, object-valued combo models can raise `b.includes is not a function`; normalize model objects to routedModel/fullModel/provider+model in the shared combo reader, preserving stored configuration. The installed regression check is `app/check-combo-models.cjs`; compiled bundle patches can be overwritten by upgrades and must be rechecked afterwards.
- Hermes only follows combo changes when its selected model is the exact combo name, not a direct provider/model ID. Set the default with `hermes config set model.default NAME`, verify via a fresh one-shot plus router usage records, and distinguish this from an already-running session's model selection. Do not modify other profiles or cron snapshots implicitly.

## Pitfalls

- **Mass Restart Starvation**: Never run `pm2 restart all` blindly on production servers. Restart services individually to prevent memory spikes and connection dropouts.
- **Log Disk Exhaustion**: Without `pm2-logrotate`, unhandled exceptions can generate gigabytes of log files in `~/.pm2/logs/`.
- **Systemd Linger Inactive**: If linger is disabled, systemd user services terminate as soon as the user logs out.
- **Stale In-Memory Code Trap**: Editing files on disk does not update running Node/Python daemons supervised by PM2. Before concluding a bug fix or patch failed, compare file modification time (`stat -c "%y" <file>`) against process start time (`ps -o lstart -p <pid>` or `pm2 describe <app>`). If `mtime > start_time`, the daemon is executing stale bytecode in memory and must be restarted individually.

## Verification

- Audit script returns exit code `0` and `"healthy": true`.
- Zero services in `errored` status.
- Memory consumption within allocated boundaries (<650MB per microservice).
