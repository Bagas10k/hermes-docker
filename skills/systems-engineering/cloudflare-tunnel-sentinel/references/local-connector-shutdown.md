# Persistent local connector shutdown

## 1. Resolve scope and owners

Establish the local host identity and whether the request covers one connector or every local tunnel. Separate the connector process from its upstream application and from the Cloudflare account-level tunnel. The same token can be used on another host: do not revoke or rotate it to stop this host.

Inspect systemd user and system units, PM2 entries, Docker containers, and application-managed tunnels. Emit only names, PIDs, safe status fields, and restart policies; avoid raw process arguments, environment dumps, token-file contents, and full application state JSON. A process count alone misses stopped entries that will restart later.

## 2. Disable the owning restart mechanism

Use only commands for owners actually discovered and authorized:

| Owner | Stop and persist | Read back |
|---|---|---|
| systemd user | `systemctl --user disable --now <unit>` | `systemctl --user is-active <unit>` and `is-enabled <unit>` |
| systemd system | `sudo systemctl disable --now <unit>` | System-level active/enabled states |
| PM2 | `pm2 stop <name>` then `pm2 save` | Matching live `pm2_env.status` and saved entry status in the active PM2 home's `dump.pm2` |
| Docker | `docker update --restart=no <container>` then `docker stop <container>` | Inspect only `State.Running` and `HostConfig.RestartPolicy.Name` |
| Application-managed | Use its installed tunnel-disable API/client | Fresh status response with tunnel disabled and not running |

Check targeted command results individually; a shell batch's final exit code cannot prove every earlier action succeeded. If another watcher or declarative orchestrator owns recreation, disable that authorized restart path too rather than repeatedly killing its child. Preserve definitions for rollback and keep upstream services running.

### Installed 9router client recipe

Locate and read the installed `src/cli/api/client.js`; do not assume a global package prefix, authentication header, export format, or endpoint route across versions. When it exposes `disableTunnel()` and `getTunnelStatus()`, call disable once and then fetch status through that client. This avoids bypassing local authentication or directly mutating tunnel state files.

For a CommonJS client with the observed export/response shape, adapt the verified absolute module path:

```javascript
const api = require(process.env.ROUTER_CLIENT_PATH);
(async () => {
  const disabled = await api.disableTunnel();
  console.log(JSON.stringify({action: 'disable', success: disabled.success,
    statusCode: disabled.statusCode}));
  const status = await api.getTunnelStatus();
  const tunnel = status.data?.tunnel;
  console.log(JSON.stringify({action: 'status', success: status.success,
    statusCode: status.statusCode, enabled: tunnel?.enabled,
    running: tunnel?.running}));
  if (disabled.success !== true || status.success !== true ||
      tunnel?.enabled !== false || tunnel?.running !== false) process.exitCode = 1;
})().catch(() => { console.error('Tunnel operation failed; inspect redacted local logs'); process.exitCode = 1; });
```

An HTTP success alone is insufficient: require explicit disabled/not-running state from the fresh response. Missing or changed fields mean verification is incomplete, not false by default. Keep 9router itself running; no source patch or router restart is needed merely to disable its tunnel.

## 3. Verify and report

For all-local shutdown, enumerate remaining `cloudflared` PIDs without printing arguments, then read each owner's persisted settings. Check upstream service state or a local health endpoint independently. Save a small checkpoint containing target names, safe observed states, and checks not performed; never store tokens.

Completion requires all authorized connectors stopped, restart paths disabled, and managed tunnel flags read back. Report upstream health only to the extent tested. State that the shared token and remote host were not changed; do not infer remote availability from local shutdown or public DNS behavior. Warn briefly that hostnames relying solely on these connectors lose public access.
