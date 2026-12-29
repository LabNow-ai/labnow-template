---
name: labnow-workspace-images
description: Build, update, and debug the labnow-open Linux Desktop and Ignis workspace images, including Docker targets, bundled services, Caddy routes, supervisord process supervision, the Obsidian compatibility patch, and image publication.
---

# LabNow workspace images

Use [.github/workflows/build-docker.yml](../../../.github/workflows/build-docker.yml) for the build arguments and pinned base digests. Use the LabNow Shell workspace templates Skill for the Console, Launcher, SSH preview, and shared deployments.

## Runtime

```mermaid
flowchart LR
    Work["LabNow gateway /studio/user/..."] --> Caddy["Workspace Caddy :80"]
    Caddy -->|"/home/"| Home["Workspace UI"]
    Home --> Supervisor["supervisord"]
    Caddy -->|"/selkies/ HTTP and signaling"| Desktop["Selkies"]
    Caddy -->|"/ignis/ HTTP and WebSocket"| Ignis["Ignis"]
    Supervisor --> Desktop
    Supervisor --> Ignis
    Desktop <--> X11["Xvfb and Openbox"]
    Ignis <--> Volume["/srv/ignis"]
```

The two targets run in separate containers. [The Dockerfile](../../../src/labnow-open.Dockerfile) adds the shared Caddy and workspace UI to the selected base image. Launcher supplies `URL_PREFIX`. Keep the Caddy route, supervisor program name, and [workspace UI service definition](../../../src/labnow-open-web/src/api/programDefinitions.js) consistent with the Shell service link.

| Target | Build and runtime checks |
| --- | --- |
| `gui` | The pinned `gui-linux` base provides Selkies. Supervisor starts it in WebRTC mode. The `/selkies/` path carries the page and signaling. ICE selects a separate path for video and input. Test that the browser decodes frames and can run `uname -s` in the desktop terminal. |
| `ignis` | The pinned `ignis` base contains the upstream checkout in `/app` and the workspace patch. The build checks the commit and rebuilds Ignis. Startup requires a mounted `/srv/ignis` and runs the upstream entrypoint. Check the `/ignis/api/vault/list` endpoint under the configured prefix. |

## Build and upgrade

1. Build from the repository root with `-f src/labnow-open.Dockerfile src` and the corresponding job's `BASE_IMG` and `PROFILE_LOCALIZE` arguments. Use `BASE_NAMESPACE=quay.io/labnow` for the pinned bases. Verify the image on the target architecture using a disposable volume and a non-root `URL_PREFIX` such as `/studio/user/smoke/lab/`.
2. For an Ignis upgrade, keep the base digest, checked upstream commit, and patch aligned. Run `git apply --check` against that commit before rebuilding. `IGNIS_OBSIDIAN_PIN` sets the tested compatibility baseline and the default `OBSIDIAN_VERSION`. With `1.15.1`, the upstream HTML preloads `app.js` and then loads it from an inline script. The workspace patch makes Ignis load the bundle once, after the discovered scripts and its compatibility layer.
3. Start Ignis with a copy of an existing vault and keep the app cache in `/srv/ignis/obsidian-app`. Confirm the cache version from `.obsidian-version`. Open and edit an existing note in the browser, reload, and verify the saved Markdown on disk. The optional headless sync CLI has its own startup and availability checks.
4. Check the GUI and Ignis image jobs individually. Record the actual repository namespace, versioned tag, digest, and mirror result. PR builds can use a different namespace from main. Pass the verified reference to the Shell template catalog.

## Process supervision (supervisord)

The runtime keeps `caddy` and every bundled service alive with **supervisord** under `tini`. It is the lightweight **Go** supervisord — <https://github.com/LabNow-ai/supervisord> (fork of `ochinchina/supervisord`) — **not** the Python `supervisord` and **not** `supervisorctl`. The binary is `/opt/bin/supervisord` (symlinked to `/usr/local/bin/supervisord`); the config is `/etc/supervisord/supervisord.conf`, a symlink to `/opt/labnow-open/etc/supervisord.conf` (= [`src/labnow-open-etc/supervisord.conf`](../../../src/labnow-open-etc/supervisord.conf)); `CMD` runs `start-supervisord.sh`.

Control programs in a running container with the built-in `ctl` subcommand (there is no separate `supervisorctl`):

```shell
supervisord ctl status                 # list programs + PIDs
supervisord ctl restart caddy          # restart one program by name
supervisord ctl start|stop|pid <name>
supervisord ctl reread | reload        # reload config (reload also add/remove/restart)
supervisord ctl -c /etc/supervisord/supervisord.conf status   # or -s http://127.0.0.1:9001
```

`[program-default]` holds shared options; each service adds a `[program:<name>]` (the Dockerfile appends one per service present in the base and removes the matching Caddy route otherwise). `[inet_http_server] port=:9001` exposes the web GUI (`/`), XML-RPC (`/RPC2`, used by `ctl`), and Prometheus metrics (`/metrics`). Do not `kill` a supervised process expecting it to stay down — `autorestart` brings it back.

Full option reference (daemon/program options, groups, events, log targets, syslog, Prometheus): [references/supervisord.md](references/supervisord.md).
