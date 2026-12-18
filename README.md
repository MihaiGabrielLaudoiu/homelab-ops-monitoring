# Homelab Ops & Monitoring

[English](README.md) | [Español](README.es.md)

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED.svg)](https://docker.com)
[![Uptime Kuma](https://img.shields.io/badge/Uptime%20Kuma-monitoring-5CDD8B.svg)](https://github.com/louislam/uptime-kuma)
[![ntfy](https://img.shields.io/badge/ntfy-push%20alerts-3EA8A0.svg)](https://ntfy.sh)
[![Duplicati](https://img.shields.io/badge/Duplicati-backups-1D6FA5.svg)](https://www.duplicati.com)
[![Watchtower](https://img.shields.io/badge/Watchtower-updates-0DB7ED.svg)](https://containrrr.dev/watchtower/)

**Operations documentation for a self-hosted Ubuntu homelab**: how monitoring, backups, push alerts, and image updates are configured, and why.

> This repository is **documentation only**. It describes configuration and decisions. It contains no upstream source code and no real hostnames, addresses, ports, credentials, or private paths. Addresses in examples are `192.0.2.0/24` (TEST-NET) placeholders.

---

## 🎯 What is this?

A single Ubuntu 24.04 server runs more than 50 Docker containers. Without a shared ops layer, failures are noticed late and backups go unchecked. This project documents the layer that answers three questions:

1. **Is it up?** Uptime Kuma monitors services and provides a status view.
2. **Did something break?** Unhealthy or exited containers become push alerts on ntfy, forwarded to Telegram and Discord.
3. **Can I recover?** Duplicati runs scheduled, versioned backups, one job per service.

Updates are handled by Watchtower in **monitor-only** mode, so nothing changes on the host without a deliberate decision.

---

## 🏗 Architecture

```mermaid
flowchart LR
    subgraph Host["Ubuntu host (LAN, uplink filtered)"]
        K["Uptime Kuma<br/>HTTP / TCP monitors"]
        H["Container health publisher<br/>cron, dedupe state file"]
        W["Watchtower<br/>monitor-only, weekly"]
        D["Duplicati<br/>scheduled backup jobs"]
        N["ntfy<br/>auth enabled"]
        B["ntfy to Telegram bridge<br/>systemd service"]
        R["ntfy to Discord relay<br/>systemd service"]
    end

    K -. "notifications (wiring not documented here)" .-> N
    H -->|"unhealthy / exited containers"| N
    N --> B
    N --> R
    W -->|"new image available: report only"| OP["Operator decides"]
    D --> DEST[("Local backup destination")]
```

### Alert chain: monitor → alert → action

```mermaid
flowchart LR
    F["Failure detected<br/>container health"] --> DEDUPE{"Already alerted?<br/>state file"}
    DEDUPE -- yes --> QUIET["Stay silent"]
    DEDUPE -- no --> PUB["Publish to ntfy topic<br/>by domain: critical, info, security…"]
    PUB --> TG["Telegram bridge<br/>subscribes to topics"]
    PUB --> DC["Discord relay"]
    TG --> ACT["Operator acts:<br/>inspect logs, restart, restore"]
    DC --> ACT
    ACT -. "next check confirms recovery" .-> F
```

The deduplication step matters. The health publisher records what it has already announced, so a container that stays broken alerts once instead of on every run. The first run seeds the baseline silently, which avoids a flood on install.

---

## 🧩 Components

| Component | Role | Configuration notes |
|---|---|---|
| **Uptime Kuma** | HTTP/TCP monitors, status view | Internal DNS resolvers set in compose, so monitors resolve LAN names the same way services do. Pinned to major version 1. |
| **Duplicati** | Scheduled, versioned backups | One job per service. Sources mounted read-only. Web UI password from the environment. |
| **ntfy** | Self-hosted push notifications | Auth file enabled, access granted per topic. Behind a reverse proxy (`NTFY_BEHIND_PROXY`). Healthcheck on `/v1/health`. |
| **Telegram / Discord bridges** | Forward ntfy topics to chat | systemd services. Tokens are supplied outside the repository. |
| **Container health publisher** | Publishes new unhealthy or exited containers to ntfy | Cron-driven and idempotent, using a state file. |
| **Watchtower** | Image update *reporting* | `MONITOR_ONLY=true`, opt-in by label, weekly schedule. |
| **Server health scripts** | On-demand CLI report: uptime, load, memory, disk, Docker status, listening ports, top processes | Human-readable output. Not packaged here, because they print host-specific paths and ports. |

---

## 💾 Backups: 3-2-1 strategy

The target is the classic **3-2-1** rule: three copies, on two kinds of media, one off-site.

| Copy | Status |
|---|---|
| Live data | Running services, data on the host |
| Local backup | Duplicati jobs write to a local destination. Each job keeps several versions. |
| Off-site copy | **Not verified in this documentation.** Pending. |

Practices applied:

- **One job per service**, so a restore touches only the service that needs it.
- **Sources mounted read-only** into the Duplicati container.
- **Web UI on loopback in the example** (`127.0.0.1`), reached through an SSH tunnel.
- **Passwords from the environment**, never committed.
- **Checks:** last successful run and next scheduled run are visible in the Duplicati UI. Alerting on backup failures is not documented here.
- **Restore testing:** a periodic test restore is the recommended next step. It is not documented as done.

---

## 🔄 Updates: Watchtower in monitor-only mode

- `WATCHTOWER_MONITOR_ONLY=true`: Watchtower reports new images and does **not** pull or restart anything.
- `WATCHTOWER_LABEL_ENABLE=true`: opt-in per container, so new services are not enrolled automatically.
- Weekly schedule, Sunday 06:00, placed after the nightly host window so the cycle can complete.
- `WATCHTOWER_DISABLE_CONTAINERS`: explicit exclusions for stateful services (databases, tunnels, DNS, backup agent). Those updates are manual and supervised.
- `WATCHTOWER_CLEANUP=true`: old images are removed after an update cycle.

---

## 🔒 Security decisions (hardening)

- **Filtered Docker ingress.** Published container ports are subject to a `DOCKER-USER` iptables policy, rebuilt at boot. It allows traffic from the LAN and established connections, and drops the rest from the uplink interface.
- **Loopback by default in the example.** Admin UIs bind to `127.0.0.1` in `docker-compose.example.yml`. Remote access uses the existing tunnel and VPN services.
- **`no-new-privileges`** on every container in the example.
- **ntfy auth enabled.** Topic access is granted per user. The default-access policy is an environment setting; deny-by-default is the recommended value.
- **Least-privilege mounts.** Backup sources are read-only. Config directories are scoped per service.
- **Secrets out of git.** `.env` is ignored. `.env.example` lists variables with placeholders only.
- **Internal DNS** for monitors, so checks run against the same names the services use.

### Known trade-offs

- **Watchtower needs the Docker socket.** Access to the socket is root-equivalent on the host. Monitor-only mode limits what it does, but not what it could do. A socket proxy with a narrower API surface would be stricter. This is an accepted trade-off.
- **Duplicati tracks `:latest`** in the example. Pinning a version tag is the planned improvement.

---

## 📸 Screenshots

**Duplicati: backup job list** (`docs/screenshots/duplicati-backups.png`)

![Duplicati backup job list showing job names, last run, versions and sizes](docs/screenshots/duplicati-backups.png)

Not included, for privacy:

- **Uptime Kuma:** the UI is behind a login that could not be used for documentation captures. Monitor names and targets would also expose the internal topology.
- **Server dashboard:** the view lists private project and container names. Only aggregated metrics would be safe to show, and no clean capture was obtained, so none is published.

---

## 🚀 Quick start (from the example files)

```bash
cp .env.example .env                                   # fill in every placeholder
docker compose -f docker-compose.example.yml config    # validate
docker compose -f docker-compose.example.yml up -d
```

Reach the web UIs over an SSH tunnel, for example `ssh -L 3001:127.0.0.1:3001 user@example.com`, then open `http://localhost:3001`.

---

## 📁 Files

| File | Purpose |
|---|---|
| `docker-compose.example.yml` | Sanitized compose for Uptime Kuma, Duplicati, ntfy and Watchtower |
| `.env.example` | Variables with placeholders only |
| `docs/screenshots/` | Captures reviewed for private data before commit |

The compose file is a **sanitized example**, not a byte-for-byte copy of the production file.

---

## 📅 Origin / configuration on this server

- **Created:** 2026-10-20. This is the Uptime Kuma container creation time from `docker inspect`, and the first commit is backdated to it.
- **Later changes:** the ntfy and Watchtower containers were recreated on 2026-11-05. The Watchtower weekly window moved from 05:00 to 06:00 to avoid colliding with the host's daily reboot window.
- **Not included:** the monitor list, backup destinations and job names beyond the screenshot, bridge topic names beyond their purpose, and all tokens and credentials.

---

## ⚖️ License & upstream

- **Documentation in this repository:** AGPL-3.0 (see [LICENSE](LICENSE)).
- **Upstream software**, not reproduced here: Uptime Kuma, Duplicati, ntfy, Watchtower. Each is licensed by its authors; check each upstream project for its terms.
- No upstream source code is included. The compose file is a configuration example that references public container images.

---

## 👤 Author

Mihai Gabriel Laudoiu · [GitHub](https://github.com/MihaiGabrielLaudoiu)
