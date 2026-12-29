# Flintbay — control station for robots and connected hardware

Put Flintbay on a Jetson, Raspberry Pi, laptop, or local server. Add live video, a joystick, buttons, setpoints, and telemetry; connect them to ROS 2, MQTT, REST, or WebSocket; then open a browser and control the machine. No separate frontend project required.

**Build the machine, not the control app.** Free to self-host, no subscription, and deployed with one Docker command.

🌐 [Live Demo](https://demo.flintbay.io) · 🏠 [Website](https://flintbay.io) · 💬 [Discord](https://discord.gg/ptCvyXAAnV) · 📝 [Issues](https://github.com/flintbayhq/flintbay/issues)

**[Explore Flintbay’s features](docs/features.md)** · [Connect your first sensor](docs/getting-started.md#connect-your-first-live-value) · [Run locally](#quick-start)

![Flintbay Demo](demo.gif)

## From Hardware to a Control Station

A joystick and a video player are easy to prototype. A control station that reconnects, keeps state synchronized, survives long sessions, controls access, and works across devices is a separate software project.

Flintbay packages that reusable layer:

- **Control + media + telemetry** — joysticks, D-pads, buttons, live streams, gauges, charts, tables, and more in one operator view
- **Runs beside the machine** — AMD64 and ARM64 images for servers, laptops, Jetson, and Raspberry Pi
- **4 protocol connectors** — REST, MQTT, WebSocket, and ROS 2 behind the same widget binding model
- **[Shared subscriptions](docs/bindings.md#shared-subscriptions-and-request-deduplication)** — feed a gauge, a chart and a status panel from one endpoint with a single polling loop or subscription
- **Visual control-station builder** — arrange 44 reusable widgets in 0.2.0 for a laptop, tablet, phone, or built-in display
- **Command feedback** — fire-and-forget, transport ACK, or execution confirmation by matching reported state
- **Application plumbing included** — authentication, sessions, workspace RBAC, rate limits, audit logs, reconnect behavior, and persisted layouts
- **AI-assisted configuration (MCP)** — tools for creating sources, endpoints, widgets, and bindings from supported AI clients
- **Custom widgets in 0.2.0** — [create a telemetry card](docs/custom-widget.md) from a JSON template or [customize a starter](docs/widgets.md#create-a-widget-from-a-template) in the browser
- **Local-first** — no cloud service, subscription, or telemetry required

## What You Can Build

**Robot or rover cockpit** — Put a camera, joystick, battery, connection state, and drive controls in one browser view.

**R&D or hardware test bench** — Reuse a panel for actuators, sensors, setpoints, logs, and live measurements instead of writing another throwaway UI.

**Robotics lab interface** — Give a TurtleBot, Jetson project, or classroom robot a control surface that opens on existing laptops and tablets.

**Connected-device controller** — Use the same widgets for lighting, irrigation, home-built automation, or anything exposed through REST, MQTT, or WebSocket.

> Flintbay is an application-level control interface, not a functional-safety system. Hardware interlocks, watchdogs, command timeouts, and emergency stops belong in the machine or lower-level controller.

## Quick Start

```yaml
# docker-compose.yml
services:
  flintbay:
    image: ghcr.io/flintbayhq/flintbay:latest
    container_name: flintbay
    ports:
      - "19580:19580"                       # web UI, API, MCP
      - "8189:8189/udp"                     # live video (WebRTC)
      - "8189:8189/tcp"                     # live video on UDP-blocked networks
    volumes:
      - flintbay_data:/var/lib/flintbay
    environment:
      # Keep localhost for local HTTP; use the real HTTPS origin when remote.
      FLINTBAY_PUBLIC_URL: "http://localhost:19580"
    restart: unless-stopped

volumes:
  flintbay_data:
```

### Platform Images

`ghcr.io/flintbayhq/flintbay` is one multi-architecture image. Docker selects the
right variant for the host, so the same tag works everywhere:

| Architecture | Devices |
|---|---|
| **amd64** (x86_64) | Desktop, server, cloud VMs |
| **arm64** (aarch64) | Jetson Orin/Nano, Raspberry Pi 4/5 |

> A version tag such as `flintbay:0.1.11` is immutable and covers both
> architectures; `latest` moves only when a stable version is published.
> Pin a version in production — see [upgrading](docs/upgrading.md).

### Requirements

| | |
|---|---|
| **OS** | 64-bit Linux with Docker Engine and Compose v2. On a Raspberry Pi, use a 64-bit OS — there is no 32-bit (armv7) image |
| **Memory** | About 220 MiB at idle, all services included (measured: 0.1.11 on amd64, `edge` profile, MCP on, no Sources). Plan for 1 GB free; video streams, many Sources and open dashboards add to it |
| **Disk** | About 320 MB download, 1.3 GB unpacked. A fresh data volume is about 50 MB and grows with audit and connection logs and with backups |
| **Network** | Port `19580` for the browser. Port `8189` only for low-latency live video |
| **Browser** | A current Chrome, Edge, Firefox or Safari, on desktop, tablet or phone |

The memory figure was measured on x86_64. It has not been measured on every
board, so check memory on your own device before a long unattended run
(`docker stats flintbay`).

### Works Offline

Once the image is on the device, Flintbay does not need the internet. It needs
no account, license check or cloud service, and it runs on an isolated
network, a robot's own Wi-Fi access point, or a machine with no network at all.

Only optional features need connectivity:

- **Update check.** Once a day it downloads the public release list. When
  offline, it logs the failure and tries again at the next interval. Set
  `FLINTBAY_UPDATE_ENABLED=false` to turn it off.
- **Push notifications.** Web Push goes through the browser vendor's push
  service, so both the deployment and the browser need internet access.
- **AI clients.** An MCP client talks to its own model provider. Flintbay only
  serves the `/mcp` endpoint.

To install on an air-gapped machine, copy the image in. Choose the target's
architecture (`linux/arm64` or `linux/amd64`):

```bash
# on a connected machine
docker pull --platform linux/arm64 ghcr.io/flintbayhq/flintbay:0.1.11
docker save --platform linux/arm64 ghcr.io/flintbayhq/flintbay:0.1.11 | gzip > flintbay-0.1.11.tar.gz
# on the target
gunzip -c flintbay-0.1.11.tar.gz | docker load
```

`docker save --platform` requires Docker 28 or later. On older Docker, drop
the flag. The `pull --platform` above already chose the architecture. Before the
next command, change the Compose image from `:latest` to `:0.1.11` to use the
loaded tag without a registry pull.

```bash
docker compose up -d
```

Open **http://localhost:19580** — done.

Data is stored in the `flintbay_data` volume and survives container restarts and image updates.

Next, open **Connection Studio** on a dashboard page: select an observed field in **Data**, select a
widget port in **Widgets**, then choose **Connect**. The [Getting Started guide](docs/getting-started.md)
walks from a fresh deployment to the first live value.

> **Two ports, one of them optional.** Everything — UI, API, MCP — is served
> over `19580`. Live camera video uses WebRTC, and WebRTC media cannot travel
> over HTTP, so it gets its own port `8189` (UDP, plus TCP for networks that
> block UDP). Remote deployments must open it in the firewall or cloud security
> group as well; if it stays closed, video still plays through `19580` as
> LL-HLS, only with about a second more latency.

> Or clone this repo for a ready-made setup:
> ```bash
> git clone https://github.com/flintbayhq/flintbay.git
> cd flintbay && docker compose up -d
> ```

## Concepts

- **Workspace** — isolated project environment; all resources belong to a workspace
- **Screen** → **Page** → **Widget** — UI hierarchy; screens contain pages, pages contain widgets
- **Widget** — UI control (button, joystick, slider, gauge, video, chart, etc.)
- **Source** → **Endpoint** — device connection; source is the transport (REST / MQTT / ROS 2 / WebSocket), endpoints are individual channels
- **Binding Group** → **Binding Mapping** — links widgets to endpoints for real-time data flow
- **Roles** — `admin`, `editor`, `operator`, `viewer` — workspace-scoped permissions. Observing a
  connection (`telemetry:view`: logs, health, failures) and configuring it (`source:view`, which
  exposes credentials) are separate rights, which is what lets an operator diagnose without
  reading secrets

## How It Runs

One container holds all of Flintbay. A supervisor starts the services inside
it, so you have one image to deploy, one volume to back up and one thing to
upgrade:

| Inside the image | Role |
|---|---|
| Caddy | Serves the web app, API and MCP on port `19580` |
| Web app | Vue 3 single-page app, served as static files. It runs in the browser, not on the device |
| API | FastAPI, written in Python and shipped compiled to native code. Runs the connectors, bindings, realtime WebSocket, auth and audit |
| PostgreSQL 17 | Stores workspaces, screens, widgets, sources, bindings, users, audit and logs |
| Redis | Holds rate limits, lockout counters and short-lived runtime state |
| MediaMTX | Converts RTSP/RTMP/SRT camera streams into WebRTC (port `8189`) and LL-HLS |
| MCP server | The `/mcp` endpoint for AI clients, shipped compiled to native code. Optional |

PostgreSQL and Redis are embedded and listen only inside the container. You do not install
them, and their passwords are generated on first start. To use your own servers,
point `FLINTBAY_DATABASE_URL` or `FLINTBAY_REDIS_URL` at them.

## When to Use Something Else

Flintbay builds operator interfaces: an operator sends commands and watches
live state and video, on a screen someone arranged for that machine. Other
tools are a better fit for other jobs:

- **Recording and replaying ROS data, 3D scenes, bag files.** Use a robotics
  visualization tool such as Foxglove or RViz.
- **Long-term metrics, dashboards over months of data, alerting on time series.**
  Use Grafana with a time-series database.
- **Programming logic by wiring flows.** Use Node-RED. Flintbay's bindings carry
  data between widgets and devices, and transform it on the way. They are not a
  general automation engine.
- **Fleets of thousands of devices, device provisioning, multi-tenant IoT.** Use
  an IoT platform such as ThingsBoard.
- **Home automation with ready-made device integrations.** Use Home Assistant.

These tools work alongside Flintbay: a robot can publish to MQTT, which feeds
both Grafana and a Flintbay cockpit.

## Default Credentials

| User | Password |
|------|----------|
| `admin` | `admin` |

> ⚠️ Change passwords after first login.

## Environment Variables

The all-in-one image accepts supported production overrides through the
`FLINTBAY_*` namespace. `FLINTBAY_PUBLIC_URL` is the primary networking input: it derives
CORS, secure-cookie behavior, and MCP metadata. Explicit container values win
over resource-profile defaults.

| Variable | Default | Description |
|----------|---------|-------------|
| `FLINTBAY_PUBLIC_URL` | `http://localhost:19580` | External origin without a path; set the real HTTPS origin for remote access |
| `FLINTBAY_RESOURCE_PROFILE` | `edge` | `edge` or `balanced`; individual overrides win |
| `FLINTBAY_API_WORKERS` | `1` | Keep `1`; connector/cache/runtime reload state is process-local |
| `FLINTBAY_JWT_SECRET_KEY` | *(generated)* | Persisted signing key; explicit production values need at least 32 bytes |
| `FLINTBAY_POSTGRES_PASSWORD` | *(generated)* | Embedded PostgreSQL password, persisted in the volume |
| `FLINTBAY_REDIS_PASSWORD` | *(generated)* | Embedded Redis password, persisted in the volume |
| `FLINTBAY_DATABASE_URL` | *(empty)* | External PostgreSQL URL; disables embedded PostgreSQL |
| `FLINTBAY_REDIS_URL` | *(generated local URL)* | Explicit external Redis URL; disables embedded Redis |
| `FLINTBAY_CORS_ORIGINS` | `FLINTBAY_PUBLIC_URL` | Optional comma-separated browser-origin override |
| `FLINTBAY_COOKIE_SECURE` | *(derived)* | `true` for HTTPS `FLINTBAY_PUBLIC_URL`, otherwise `false` |
| `FLINTBAY_TRUSTED_PROXIES` | *(empty)* | Trusted reverse-proxy IPs/CIDRs |
| `FLINTBAY_ALLOW_PRIVATE_HOSTS` | `true` | Allow private-network robot/IoT source URLs |
| `FLINTBAY_MEDIA_WEBRTC_PORT` | `8189` | Live-video transport port; publish it with equal host and container numbers |
| `FLINTBAY_MEDIA_WEBRTC_HOST` | *(derived)* | ICE candidate host; set only when media is reached through another address than `FLINTBAY_PUBLIC_URL` |
| `FLINTBAY_MEDIA_GATEWAY_ENABLED` | `true` | Live video for `rtsp://` / `rtmp://` / `srt://` Sources |
| `FLINTBAY_LOG_LEVEL` | `WARNING` | API log level |
| `FLINTBAY_METRICS_ENABLED` | `true` | Enable Prometheus `/metrics` |
| `FLINTBAY_MCP_ENABLE` | `true` | Enable bundled MCP; disabling saves about 43–44 MiB cgroup RAM |
| `FLINTBAY_MCP_PUBLIC_URL` | `${FLINTBAY_PUBLIC_URL}/mcp` | Optional public MCP resource URL override |
| `FLINTBAY_MCP_ISSUER_URL` | `${FLINTBAY_PUBLIC_URL}/api` | Optional MCP issuer/API metadata override |
| `FLINTBAY_MCP_LOG_LEVEL` | `INFO` | Bundled MCP log level |

See the complete [environment contract](docs/environment.md) for namespaces,
precedence, edge/balanced profile values, advanced settings, and compatibility
aliases. Generic `POSTGRES_*` and `MCP_*` names are internal adapters, not
all-in-one image inputs.

## Monitoring (Prometheus)

Flintbay serves a Prometheus exposition. Scrape it over the container network, on the
internal API port:

```yaml
# prometheus.yml
scrape_configs:
  - job_name: flintbay
    static_configs:
      - targets: ['flintbay:19500']
    metrics_path: /metrics
```

The same exposition is also reachable from outside, unauthenticated, at
`GET /api/metrics` on the published port `19580`. That is a property of the
all-in-one image: it has one port and no separate internal network, so the
exposition cannot be hidden behind the proxy without also hiding it from a
scraper. Note the prefix — a scrape aimed at `/metrics` on `19580` is answered by
the web UI with a cheerful `200` and no metrics in it.

Restrict `/api/metrics` at your own reverse proxy or firewall if the port is
reachable from anywhere you do not control, or set `FLINTBAY_METRICS_ENABLED=false`
to switch the exposition off entirely. Nothing in it identifies a workspace or an
endpoint, but it does report login attempts, session counts and the number of live
realtime connections.

Make sure both containers share a Docker network:

```yaml
services:
  flintbay:
    image: ghcr.io/flintbayhq/flintbay:latest
    networks: [monitoring]
  prometheus:
    image: prom/prometheus
    networks: [monitoring]

networks:
  monitoring:
```

**Available metrics:**
- `flintbay_realtime_connections_active` — active WebSocket connections
- `flintbay_realtime_messages_total` — WS messages by direction and type
- `flintbay_realtime_pipeline_phase_duration_seconds` — latency by bounded realtime phase and outcome
- `flintbay_realtime_backpressure_events_total` — queue, rejection, coalescing, timeout, and disconnect decisions
- `flintbay_realtime_backpressure_depth` — aggregate active and pending realtime work
- `flintbay_source_connector_state` — connector status (1 = connected, 0 = down)
- `flintbay_auth_login_attempts_total` — login attempts by outcome
- `http_requests_total` — HTTP requests by handler, method, status
- `http_request_duration_seconds` — request latency histogram

Set `FLINTBAY_METRICS_ENABLED=false` to disable the endpoint entirely.

## Memory Profiling

Flintbay ships with an **opt-in** memory profiler for diagnosing slow memory growth
on long-running or resource-constrained deployments (e.g. an edge box). It is
**inert unless enabled**: when off, it adds no overhead and its routes return
nothing but a note that it is disabled, so it is safe to leave in the production image.

Enable it by setting two environment variables and restarting the container:

| Variable | Default | Description |
|----------|---------|-------------|
| `FLINTBAY_MEMPROF_ENABLED` | `false` | `true` / `1` to turn the profiler on |
| `FLINTBAY_MEMPROF_TOKEN` | — | Shared secret; required to reach the debug routes in production |

Optional tuning (sensible defaults — change only if needed):

| Variable | Default | Description |
|----------|---------|-------------|
| `FLINTBAY_MEMPROF_INTERVAL_S` | `300` | Seconds between automatic samples |
| `FLINTBAY_MEMPROF_SINKS` | `stdout,redis` | Where samples are written: `stdout`, `redis`, `file` |
| `FLINTBAY_MEMPROF_TOP_N` | `25` | Number of top allocation sites reported |
| `FLINTBAY_MEMPROF_HISTORY` | `50` | Recent samples kept in memory for the `/history` route |

Once enabled, the profiler samples periodically (process RSS, GC stats,
internal structure sizes, hot-path activity counters, and top allocation
sites). Read the data via:

| Route | Purpose |
|-------|---------|
| `GET /api/debug/memory/status` | Profiler state + configuration at a glance |
| `GET /api/debug/memory/snapshot` | Take a sample immediately |
| `GET /api/debug/memory/history?limit=N` | Recent samples (newest last) |
| `GET /api/debug/memory/redis?limit=N` | Dump the persisted Redis sample list |
| `GET /api/debug/memory/reset-baseline` | Re-anchor growth tracking to *now* (call after warm-up) |

While the profiler is disabled, every route answers `404`. Once enabled, every route
requires the token: in the image it is mandatory, and without one every route
refuses. A wrong or missing token answers `401`.

Send the token in the `X-Memprof-Token` header. `?token=` also works, but reverse-proxy
access logs record URLs. Remove the token together with `FLINTBAY_MEMPROF_ENABLED` when
you are done.

> Before 0.1.7, a disabled profiler answered `200` with a hint, a refused request
> answered `200` with `{"error": "unauthorized"}`, and only `?token=` was accepted.

```bash
# enable in the container env, then restart
FLINTBAY_MEMPROF_ENABLED=1
FLINTBAY_MEMPROF_TOKEN=<your-secret>

# after warm-up, re-anchor and then watch the trend
curl -H "X-Memprof-Token: <your-secret>" "http://localhost:19580/api/debug/memory/reset-baseline"
curl -H "X-Memprof-Token: <your-secret>" "http://localhost:19580/api/debug/memory/history?limit=30"
```

> **Note:** the profiler uses Python's `tracemalloc`, which adds measurable CPU
> overhead while enabled. Use it to diagnose an issue, then set
> `FLINTBAY_MEMPROF_ENABLED=0` and restart for full performance in steady state.

## AI Integration (MCP)

Flintbay ships with a built-in [MCP server](https://modelcontextprotocol.io/) — no separate install, no extra process to run. Generate a key in the UI and paste the config into your AI tool.

For setup, client configurations, permission checks and revocation see the
[MCP quickstart](docs/mcp/quickstart.md); agents can use the [widget guide](docs/mcp/SKILL.md).

**Supported clients:** Kiro CLI, Claude Code, Claude Desktop, Cursor, Windsurf, Continue.dev, VS Code (Copilot Chat).

### Three steps

**1. Generate an API key**

Sidebar → **Administration** → **API Keys** → **Create Key**. Select one workspace and an expiry.
Use read-only access to inspect it or **Dashboard Management** to build pages. Copy the key once
and keep it in your client configuration. Leave destructive actions off for the first dashboard.

**2. Paste the config**

The Create Key dialog shows ready-made snippets for every supported client. For Kiro / Cursor / Windsurf / Continue.dev:

```json
{
  "mcpServers": {
    "flintbay": {
      "url": "http://localhost:19580/mcp",
      "headers": {
        "Authorization": "Bearer flintbay_pat_..."
      }
    }
  }
}
```

For Claude Code:

```bash
claude mcp add --transport http flintbay http://localhost:19580/mcp \
  --header "Authorization: Bearer flintbay_pat_..."
```

For Claude Desktop using the third-party [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) bridge:

```json
{
  "mcpServers": {
    "flintbay": {
      "command": "npx",
      "args": [
        "mcp-remote@0.19.1",
        "http://localhost:19580/mcp",
        "--header",
        "Authorization:Bearer flintbay_pat_..."
      ]
    }
  }
}
```

**3. Ask**

> In my test workspace, find the MQTT topic `sensors/temp`. Inspect the observed fields,
> propose a Gauge and preview its connection. Ask before saving. Do not send device commands.

Verify a new message in the browser. For a custom display, follow the
[two-port widget walkthrough](docs/custom-widget.md). The public demo has MCP disabled.

MCP tools cover workspaces, widgets, sources/endpoints, bindings, payload discovery, and monitoring.

Set `FLINTBAY_MCP_ENABLE=false` in `docker-compose.yml` to disable the bundled MCP server.

## Backup & Restore

Create a backup (PostgreSQL dump + Redis snapshot):

```bash
docker exec flintbay /usr/local/bin/backup.sh
```

Backups are saved to `/var/lib/flintbay/backups/` (inside the data volume). Old backups are auto-pruned after 7 days.

To restore, follow [Restore from Backup](docs/upgrading.md#restore-from-backup) — the schema has to
be cleared first, so a plain `psql` replay into a running database fails.

## Deployment Administration

Some things belong to the deployment rather than to a workspace: the accounts that
can sign in, the personal access tokens, and the platform's own event log. Keys can
optionally be restricted to one workspace in releases supporting that feature.
Workspace roles cannot govern these deployment-wide surfaces —
an administrator of one workspace has no claim on accounts or events that concern
the others.

Name the account that administers the deployment, and give it a password:

```yaml
environment:
  FLINTBAY_SUPERADMIN_USERNAME: admin
  FLINTBAY_SUPERADMIN_PASSWORD: change-me     # defaults to "admin" — change it
```

Both default, so a fresh deployment can be signed into as `admin` / `admin`
without reading anything first. **Change the password before exposing the
deployment beyond a trusted network**: while the default is in force, startup logs
a warning and the Users dialog shows a banner.

The account is reconciled with the environment on every start. It is created if
absent and reactivated if disabled, so deleting or deactivating it survives no
further than the next restart. The password is applied only when the environment
value *changes* — an administrator who sets their own password in the interface
keeps it across restarts, and an upgrade adopts an existing account without
resetting its credential.

That is also the recovery path. Lost the password? Change
`FLINTBAY_SUPERADMIN_PASSWORD`, restart, sign in. No shell, and no command-line tool to
learn.

One account, not a list. Everything the authority unlocks is deployment-wide, so a
second holder adds no capability — only a second secret to keep. Teams are served
by the other axis, where four roles divide work per workspace.

There is deliberately no way to grant this from inside the product. Controlling
the deployment *is* the authority, so it lives in the deployment's configuration.
Leave `FLINTBAY_SUPERADMIN_USERNAME` empty and nobody administers the deployment: the
surfaces below answer 403 to everyone.

A deployment administrator gets three extra buttons in the sidebar:

| Button | What it covers |
|--------|----------------|
| **API Keys** | Create, rotate and revoke personal access tokens |
| **System Log** | Platform events: rejected content-security policies, rate-limit hits, rejected API keys and expired tokens, scheduler runs, lifecycle changes |
| **Users** | Create accounts, rename, activate/deactivate, reset passwords, delete, and grant workspace access |

The audit trail is on the same footing: **Information → Activity** shows who signed
in, who failed to, and who changed what, and the tab is absent without deployment
authority. Failed sign-ins are recorded there rather than in the platform log,
because an attempt claims an identity from an address — the platform log keeps the
rejections that name nobody, such as an invalid API key.

Two changes are refused, because nothing inside the product could undo them:
deactivating or deleting your own account, and doing either to the account named in
`FLINTBAY_SUPERADMIN_USERNAME`.

Creating an account grants no access on its own. Give it a workspace from the same
Users dialog — pick a role per workspace — or let a workspace administrator invite
it, see [Workspace Sharing](docs/workspace-sharing.md). Either way the grant is
explicit and recorded in the audit trail; what differs is only who may make it.

API key management requires a browser session: keys cannot manage keys, and they
cannot reach any of these three surfaces even when their owner is named above.

## User Management

Accounts are managed entirely from the web interface, above — creating,
renaming, resetting passwords, activating, deactivating, deleting, and granting
workspace access. The Users dialog is visible only to the deployment administrator.

There is no command-line equivalent, by design: a second implementation of the
same rules would be a second place for them to drift.

## Supported Languages

Arabic, Chinese (Simplified), English, French, German, Hindi, Italian, Japanese, Korean, Polish, Portuguese (Brazil), Spanish, Ukrainian.

Change language in the sidebar → your name (bottom of the sidebar) → **User Settings**.

## Documentation

**Start here**

- [Feature guide](docs/features.md) — endpoint discovery, shared reads, grouped commands, live video, access control and the Widget SDK
- [Getting Started](docs/getting-started.md) — zero to a first live value through Connection Studio
- [Widget Catalog](docs/widgets.md) — all 44 widget types in 0.2.0 and their ports
- [Bindings](docs/bindings.md) — field-to-port connections, advanced Groups/Mappings, transforms, history, triggers, policies, and ACK behavior
- [Data Transforms](docs/transforms.md) — the 13 transforms, with recipes

**Worked examples**

- [MQTT + ESP32](docs/examples/mqtt-temperature.md) — a temperature sensor to a gauge
- [ROS 2 TurtleBot](docs/examples/ros2-turtlebot.md) — joystick, camera and an emergency stop
- [REST Polling](docs/examples/rest-api-polling.md) — an HTTP API to a chart

**Running a deployment**

- [Environment Variables](docs/environment.md) — the contract, precedence, resource profiles, live video
- [Reverse Proxy](docs/reverse-proxy.md) — HTTPS with Caddy, Nginx, Traefik or a Cloudflare tunnel
- [Security Configuration](docs/security.md) — lockout, password policy, JWT rotation, audit retention
- [Upgrading](docs/upgrading.md) — what changes on startup, and what a volume keeps
- [Changelog](CHANGELOG.md) — what shipped in each version, and which image it is

**Integrating**

- [API Keys](docs/api-keys.md) — scope presets, `allow_destructive`, rotation
- [Workspace Sharing](docs/workspace-sharing.md) — roles, invitations, isolation
- [Push Notifications](docs/push-notifications.md) — Web Push for alerts when the tab is closed
- [RTSP Cameras](docs/rtsp-proxy.md) — an IP camera in a widget through a media Source

**Evidence and policy**

- [Realtime Performance](docs/realtime-performance.md) — measured load, saturation, fan-out and soak results
- [Security Policy](SECURITY.md) — supported versions, image signature verification, reporting a vulnerability
- [Contributing](CONTRIBUTING.md) — where to take a bug, a feature request, a question, or a docs fix

## License

Free to use, personally and commercially. No subscription, no license key, no seat count, no
feature held back for a paid tier, and no telemetry. Run it on one machine or on fifty. The full
terms are in [EULA.txt](EULA.txt), and a copy ships inside every image at `/app/EULA.txt` — the copy
inside an image governs that image.

Flintbay is distributed as a ready-to-run container image. The application is compiled to native
code and is not distributed in source form; the source is proprietary. The documentation and
deployment files in this repository are [MIT licensed](LICENSE), and that MIT grant covers those
files only.

Third-party components keep their own licenses. Attributions are generated when each image is built,
from the components actually installed in it, and ship at `/app/THIRD_PARTY_NOTICES.txt`:

```bash
docker run --rm --entrypoint cat ghcr.io/flintbayhq/flintbay:latest /app/THIRD_PARTY_NOTICES.txt
```

Shipping Flintbay with hardware, embedding it in a commercial offering, or needing a support
commitment, warranty, indemnity or a source license — [let's talk](https://flintbay.io/).

> Flintbay is actively developed by a solo developer, and given away because a control station
> should not be the expensive part of building a machine. Feedback and ideas are welcome —
> [open an issue](https://github.com/flintbayhq/flintbay/issues/new/choose) for a bug or a feature
> request, or ask on [Discord](https://discord.gg/ptCvyXAAnV). What makes a report actionable is in
> [CONTRIBUTING.md](CONTRIBUTING.md).
> For custom widget development — [let's talk](https://flintbay.io/).
