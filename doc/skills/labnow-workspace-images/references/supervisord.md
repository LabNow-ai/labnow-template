# Supervisord (process supervision in the `labnow-open` images)

The `labnow-open` images keep Caddy and every bundled service alive with
**supervisord** running under `tini`. This reference covers how it is
installed, configured, and controlled.

> This is the **lightweight Go re-implementation** — <https://github.com/LabNow-ai/supervisord>
> (a fork of [`ochinchina/supervisord`](https://github.com/ochinchina/supervisord)) — **not** the
> Python `supervisord` and **not** the `supervisorctl` tool. The compiled binary is <5 MB and needs
> no Python, which keeps the image small.

---

## 1. Where it fits

| Component | Role |
| --- | --- |
| `tini` | PID 1, reaps children (inherited `ENTRYPOINT` from the base image). |
| `supervisord` | Supervises `caddy` plus each bundled service. |
| `caddy` | Reverse proxy on `:80`; routes each service under `{$URL_PREFIX}`. |
| `labnow-open-web` | Workspace UI; `/home/` shows services from `src/api/programDefinitions.js`. |

Services that appear as supervisor programs when present in the base:
`caddy` (always), `selkies`, `ignis`, `jupyter`, `vscode`, `rserver`, `rshiny`,
`openclaw`, `hermes`.

## 2. Install & entrypoint (build)

```dockerfile
# src/labnow-open.Dockerfile (runtime stage)
RUN source /opt/utils/script-setup-sys.sh && setup_supervisord \
 && mkdir -pv /etc/supervisord \
 && ln -sf /opt/labnow-open/etc/supervisord.conf /etc/supervisord/ \
 && printf '\n[program:caddy]\ncommand=/usr/local/bin/start-caddy.sh\nautostart=true\n\n' >> /etc/supervisord/supervisord.conf \
 && printf '#!/bin/bash\nLOG_FORMAT=json exec supervisord -c /etc/supervisord/supervisord.conf\n' > /usr/local/bin/start-supervisord.sh
...
CMD ["/bin/bash", "start-supervisord.sh"]
```

- `setup_supervisord` installs the binary at `/opt/bin/supervisord` and
  symlinks it to `/usr/local/bin/supervisord`.
- `/etc/supervisord/supervisord.conf` is a symlink to the baked
  `/opt/labnow-open/etc/supervisord.conf` (= `src/labnow-open-etc/supervisord.conf`).
- `start-supervisord.sh` execs the daemon in the foreground
  (`LOG_FORMAT=json exec supervisord -c /etc/supervisord/supervisord.conf`).

### Per-service program blocks

For every optional service the build appends a `[program:<svc>]` **only when the
service binary is present in the base**, and otherwise deletes the matching
Caddy route:

```dockerfile
&& (type rserver  && printf "[program:rserver]\ncommand=/usr/local/bin/start-rserver.sh\n" >> /etc/supervisord/supervisord.conf || rm -f /opt/labnow-open/etc/CaddyRoutes/rserver.caddy) \
&& (type ob       && printf '[program:ignis]\ncommand=/opt/ignis/start-ignis.sh\n'        >> /etc/supervisord/supervisord.conf || rm -f /opt/labnow-open/etc/CaddyRoutes/ignis.caddy)  \
&& (type selkies  && printf '[program:selkies]\ncommand=/opt/selkies/docker-entrypoint.sh\n' >> /etc/supervisord/supervisord.conf || rm -f /opt/labnow-open/etc/CaddyRoutes/selkies.caddy) \
```

> Keep the supervisord **program name**, the Caddy route file
> (`src/labnow-open-etc/CaddyRoutes/<name>.caddy`), and the web-UI service
> definition (`src/labnow-open-web/src/api/programDefinitions.js`) consistent.
> Note that names are not always identical (e.g. program `rshiny` ↔ route
> `shiny.caddy`, program `ignis` ↔ route `ignis.caddy`).

## 3. Configuration

`src/labnow-open-etc/supervisord.conf` (baked → `/opt/labnow-open/etc/supervisord.conf`,
symlinked to `/etc/supervisord/supervisord.conf`):

```ini
[rpcinterface:supervisor]
supervisor.rpcinterface_factory = supervisor.rpcinterface:make_main_rpcinterface

[unix_http_server]
file=/var/run/supervisor.sock
chmod=0770
chown=root:supervisor

[inet_http_server]
port=:9001
;username=...       ; optional HTTP basic auth for the GUI/RPC
;password=...

[supervisorctl]
serverurl=unix:///var/run/supervisor.sock

[supervisord]
identifier=lab
nodaemon=true
pidfile=/var/run/supervisord.pid
logfile=/dev/stdout
loglevel=warning
minfds=2048
minprocs=256

[program-default]        ; shared defaults applied to every [program:*]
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
```

### 3.1 `[supervisord]` (daemon)

`identifier` (required when several instances share a namespace), `nodaemon`
(foreground), `pidfile`, `logfile`, `logfile_maxbytes` / `logfile_backups`
(rotation), `loglevel` (`trace|debug|info|warning|error|fatal|panic`, default
`info`), `minfds` / `minprocs` (rlimits reserved at startup).

### 3.2 `[program:<name>]` (one service)

Key options: `command` (required; full path or resolved via `PATH`),
`autostart` (default `true`), `autorestart`, `startsecs`, `startretries`,
`exitcodes`, `stopsignal`, `stopwaitsecs`, `stdout_logfile` / `stderr_logfile`
(+ `*_maxbytes` / `*_backups`), `redirect_stderr`, `environment`, `envFiles`,
`priority` (start/stop ordering), `user` (sudo to `USER` or `USER:GROUP`),
`directory` (chdir before exec), `stopasgroup` / `killasgroup`, `restartpause`,
`depends_on` (start another program first), and the file/binary-watch options
(`restart_directory_monitor`, `restart_file_pattern`,
`restart_when_binary_changed`, ...).

`[program-default]` holds options identical across all programs so they can be
omitted from each `[program:*]`. The `[group]` section and most supervisord 3.x
events (process state / communication / tick / log events) are supported.

## 4. Start, stop, and restart programs

Use the built-in **`ctl`** subcommand. There is **no** separate `supervisorctl`
binary in the image.

```shell
supervisord ctl status                  # status of all programs (name + PID)
supervisord ctl start <program>
supervisord ctl stop  <program>
supervisord ctl restart <program>       # e.g. `supervisord ctl restart caddy`
supervisord ctl pid   <program>
supervisord ctl reread                  # reload config files, no add/remove
supervisord ctl reload                  # reload config and apply add/remove + restarts
supervisord ctl signal <program> <sig>  # send a signal
supervisord ctl clear <program>         # clear a program's stdout/stderr log
supervisord ctl fg    <program>         # run a program in the foreground
supervisord ctl add / remove <name>     # activate / deactivate a program
supervisord ctl shutdown                # stop the daemon
```

`ctl` options: `-s/--serverurl` (e.g. `http://127.0.0.1:9001` or
`unix:///var/run/supervisor.sock`), `-c/--configuration`, `-u/--user`,
`-P/--password`, TLS flags (`--cacertfile`, `--certfile`, `--keyfile`,
`--servername`), `-v/--verbose`.

If the daemon can't be located automatically, pass the config or the server URL:

```shell
supervisord ctl -c /etc/supervisord/supervisord.conf status
supervisord ctl -s http://127.0.0.1:9001 status
```

> **Do not `kill` a supervised process and expect it to stay down** —
> `autorestart` (set in `[program-default]`) will bring it back. Always use
> `supervisord ctl stop` / `restart`.

## 5. Web GUI, XML-RPC, and Prometheus

`[inet_http_server] port=:9001` exposes the supervisord HTTP server:

- `/` — built-in web GUI to start/stop and inspect programs,
- `/RPC2` — the XML-RPC endpoint that `ctl` (and external clients) talk to,
- `/metrics` — Prometheus metrics (a node-exporter-style collector is built in;
  configure the `inet_http_server` port and scrape `http://<host>:9001/metrics`).

`ctl` can also drive the daemon over the unix socket (`[unix_http_server]`)
instead of TCP.

## 6. Logs

`stdout_logfile` / `stderr_logfile` accept any of: `/dev/null` (discard),
`/dev/stdout` / `/dev/stderr`, `syslog` (optionally
`syslog @[tcp|udp:]host[:port]`), or a file path (multiple targets can be
comma-separated). Syslog extras: `syslog_facility`, `syslog_tag`,
`syslog_stdout_priority`, `syslog_stderr_priority`.

The `labnow-open` images stream to `/dev/stdout` / `/dev/stderr` so `docker logs`
shows everything.

## 7. Debugging

```shell
docker exec <container> supervisord ctl status
curl -s http://127.0.0.1:9001/ | head          # web GUI
curl -s http://127.0.0.1:9001/metrics | head   # Prometheus metrics
```

To bring the daemon up manually for a config you are iterating on:

```shell
mkdir -pv /var/log/supervisord
supervisord -n -c /etc/supervisord/supervisord.conf
```

## 8. Upstream references

- Repository: <https://github.com/LabNow-ai/supervisord>
- Config guideline: <https://github.com/LabNow-ai/supervisord/blob/main/doc/doc-config.md>
- Debugging notes: <https://github.com/LabNow-ai/supervisord/blob/main/doc/doc-debug.md>
