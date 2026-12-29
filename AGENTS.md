# AGENTS.md — LabNow workspace images (`labnow-template`)

Guidance for agents (and humans) working in this repository, which builds the
`labnow-open` workspace images: a Caddy reverse proxy + web UI + process
supervision layered on a pinned base image (`developer`, `gui-linux`, ...).

## Layout

| Path | Purpose |
| --- | --- |
| `src/labnow-open.Dockerfile` | The shared image build (adds Caddy, the workspace UI, and supervisord to the selected base). Build variants `gui` and `ignis` select the base via `BASE_IMG`. |
| `src/labnow-open-etc/` | Baked runtime config: `Caddyfile`, `CaddyRoutes/*.caddy`, `supervisord.conf`. |
| `src/labnow-open-web/` | The workspace UI (Vite/pnpm app). `src/api/programDefinitions.js` defines the services shown in the UI. |
| `doc/skills/labnow-workspace-images/` | The skill for this repo (`.agents/skills` symlinks here). |

Build with `tool.sh` / the GHA workflow; see the skill
[`doc/skills/labnow-workspace-images/SKILL.md`](doc/skills/labnow-workspace-images/SKILL.md)
for `BASE_IMG`/`PROFILE_LOCALIZE` and target checks.

## Conventions

- Runtime is `tini` (inherited `ENTRYPOINT` from the base) →
  **supervisord** → supervised programs; Caddy listens on `:80` and routes each
  service under `{$URL_PREFIX}` (supplied by the Launcher at runtime; default `/`).
- Keep three things consistent for any service: the supervisord **program name**,
  the Caddy route file (`src/labnow-open-etc/CaddyRoutes/<name>.caddy`), and the
  web-UI service definition (`src/labnow-open-web/src/api/programDefinitions.js`).
- The build appends a `[program:<svc>]` only when the service binary exists in
  the base, and otherwise deletes the matching `CaddyRoutes/<svc>.caddy`.

---

## Process supervision with supervisord (inside the image)

The images supervise Caddy plus each bundled service (`selkies`, `ignis`, and —
when the base provides them — `jupyter`, `vscode`, `rserver`, `rshiny`,
`openclaw`, `hermes`) with **supervisord**. It is the **lightweight Go
re-implementation**, *not* the Python `supervisord` and *not* the
`supervisorctl` tool:

- Upstream: <https://github.com/LabNow-ai/supervisord>
  (fork of `ochinchina/supervisord`; <5 MB, no Python needed).
- Install during build:
  `source /opt/utils/script-setup-sys.sh && setup_supervisord`
  → binary `/opt/bin/supervisord`, symlinked to `/usr/local/bin/supervisord`.
- Config: `/etc/supervisord/supervisord.conf` —
  a symlink to `/opt/labnow-open/etc/supervisord.conf` (i.e. the baked
  `src/labnow-open-etc/supervisord.conf`).
- Entrypoint: `CMD ["/bin/bash", "start-supervisord.sh"]` runs
  `LOG_FORMAT=json exec supervisord -c /etc/supervisord/supervisord.conf`.

### Controlling services in a running container

There is **no separate `supervisorctl` binary**; use the built-in `ctl`
subcommand (it mirrors the original `supervisorctl`):

```shell
supervisord ctl status                 # list programs + PIDs
supervisord ctl restart caddy          # restart one program by name
supervisord ctl start|stop|pid <name>
supervisord ctl reread                 # reload config, no restarts
supervisord ctl reload                 # reload config and add/remove/restart
# if the daemon cannot be auto-located, point it at the config or server URL:
supervisord ctl -c /etc/supervisord/supervisord.conf status
supervisord ctl -s http://127.0.0.1:9001 status   # or -s unix:///var/run/supervisor.sock
```

Other `ctl` commands: `signal`, `clear`, `fg`, `add`, `remove`, `shutdown`.

> Do **not** `kill` a supervised process and expect it to stay down —
> `autorestart` (from `[program-default]`) brings it straight back. Use
> `supervisord ctl stop <name>` / `restart <name>`.

### Config shape

`[program-default]` holds the options shared by every program; each service is a
`[program:<name>]` section; `[program:caddy]` is always added by the Dockerfile:

```ini
[program-default]
stdout_logfile=/dev/stdout
stderr_logfile=/dev/stderr
redirect_stderr=true
autostart=false
autorestart=true
startsecs=5
startretries=3
stopwaitsecs=30
killasgroup=true
stopasgroup=true

[program:caddy]
command=/usr/local/bin/start-caddy.sh
autostart=true
```

### Endpoints

`[inet_http_server] port=:9001` exposes the supervisord HTTP server:

- `/` — built-in web GUI (start/stop/status),
- `/RPC2` — XML-RPC endpoint (what `ctl` talks to),
- `/metrics` — Prometheus metrics (available once the port is configured).

### Debugging

```shell
docker exec <container> supervisord ctl status
curl -s http://127.0.0.1:9001/ | head        # web GUI
```

Full option reference (daemon/program options, groups, events, log targets,
syslog, Prometheus): see
[`doc/skills/labnow-workspace-images/references/supervisord.md`](doc/skills/labnow-workspace-images/references/supervisord.md).
