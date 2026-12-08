<div align="center">

<img src="./assets/cover-banner.png" alt="TikTok Affiliate AI Automation Engine" width="760" />

# 🚀 TikTok Affiliate AI Automation Engine

**End-to-End Multi-Tenant AI Video Generation, Auto-Posting & Affiliate Cart Automation Platform**

[![Node.js](https://img.shields.io/badge/Node.js-22%2B-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-5.x-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![Puppeteer](https://img.shields.io/badge/Puppeteer-Stealth_Automation-40B5A4?style=for-the-badge&logo=puppeteer&logoColor=white)](https://pptr.dev/)
[![LINE Messaging API](https://img.shields.io/badge/LINE-Messaging_API-00C300?style=for-the-badge&logo=line&logoColor=white)](https://developers.line.biz/)
[![n8n Ready](https://img.shields.io/badge/n8n-REST_API_Ready-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io/)
[![Live Demo](https://img.shields.io/badge/🚀_Live_Interactive_Demo-Open_Sandbox-22d3ee?style=for-the-badge)](https://dangerinw.github.io/tiktok-ai-automation-showcase/)

[**🚀 Live Interactive Demo**](https://dangerinw.github.io/tiktok-ai-automation-showcase/) · [**🇺🇸 English**](./README.md) · [**🇹🇭 ภาษาไทย (Thai)**](./README.th.md) · [**📐 Architecture**](./docs/ARCHITECTURE.md) · [**🔌 API Spec**](./docs/API_SPEC.md)

> **Portfolio & Architecture Showcase:** This repository documents the architecture, REST API specification, and Live Control Dashboard of a production multi-account TikTok Affiliate AI Automation system. Core proprietary browser automation scripts are maintained in a private commercial repository.

</div>

---

## ✨ Overview

**TikTok Affiliate AI Automation Engine** eliminates manual video editing and repetitive uploading for multi-channel TikTok Affiliate operations. Given a base product image and prompt metadata, the engine orchestrates a dual-stage AI media pipeline, captures the rendered `.mp4` stream, manages a fault-tolerant upload queue, attaches the exact TikTok Shop Affiliate product cart, enables the AIGC disclosure toggle, and dispatches real-time status alerts via **LINE Messaging API**.

### Key Engineering Highlights
- **Dual-Stage AI Pipeline (`Meta.ai` + `Vibes.ai`):** Enhances product photography and converts static frames into motion video using a fast `~35s` Auto-Animate pipeline with a smart-switch fallback and network sniffer.
- **Multi-Tenant Account Isolation:** Run multiple TikTok channels concurrently on isolated ports, isolated working directories, isolated queues, and isolated cookie stores.
- **Multi-Slot Cookie Pool & Auto-Rotation:** Isolates session cookies per platform (`meta`, `vibes`, `tiktok`) and automatically rotates to backup cookie slots when rate limits or quota errors occur.
- **Resilient DOM & XPath Fallback Engine:** Multi-strategy selectors supporting both English and Thai TikTok Creator Center UIs, atomic queue persistence, and automatic 24h temp-file cleanup.
- **Live Control Web Dashboard:** Browser-based control panel per account featuring live queue metrics, one-click cookie re-login, per-account streaming terminal logs, and error recovery controls.
- **LINE Messaging API Alerting:** Instant push notifications on successful post/cart linking or urgent session expiry with one-click recovery URLs.

---

## ⚡ Interactive Live Demo (Sandbox)

Try the **Multi-Account Dashboard, AI Pipeline Simulator, Cookie Pool Rotation & LINE Alert Preview** directly in your browser:

<div align="center">

[![Launch Interactive Demo](https://img.shields.io/badge/🚀_LAUNCH_INTERACTIVE_DEMO-Try_Now_on_GitHub_Pages-10b981?style=for-the-badge)](https://dangerinw.github.io/tiktok-ai-automation-showcase/)

<a href="https://dangerinw.github.io/tiktok-ai-automation-showcase/">
  <img src="./assets/demo-preview.gif" alt="Interactive Live Demo Preview" width="850" />
</a>

</div>

---

## 🔄 End-to-End Workflow

<div align="center">
<img src="./assets/workflow.jpg" alt="End-to-End Automation Workflow" width="850" />
</div>

```mermaid
flowchart LR
    A["📦 Product Image & Metadata<br/>(n8n / REST Client)"] -->|"POST /api/generate"| B["🎨 Stage 1: Meta.ai<br/>Image Enhancement"]
    B -->|"Network Sniffer"| C["🎬 Stage 2: Vibes.ai<br/>Image-to-Video (~35s)"]
    C -->|"POST /api/queue"| D["📋 Atomic Queue<br/>tiktok_queue.json"]
    D -->|"POST /api/run-queue"| E["📱 TikTok Creator Center<br/>Upload + Product Cart + AIGC"]
    E -->|"Success / Auth Alert"| F["📲 LINE Messaging API<br/>Real-Time Push Alert"]
```

---

## 🖥️ Live Control Dashboard

Each account runs its own dedicated web dashboard (e.g., `:3663`, `:3333`) with isolated live terminal log filtering, cookie pool slot indicators, and queue actions:

<div align="center">
<img src="./assets/live-dashboard.png" alt="Live Control Dashboard Screenshot" width="850" />
</div>

### Dashboard Capabilities
| Module | Features |
| :--- | :--- |
| **Queue Overview** | Real-time counts for `Total`, `Pending`, and `Error` jobs; trigger `Run Queue`, unlock errors, or clear queue safely |
| **Cookie Pools** | Live slot status (`Slot 1/N`) per service (`Vibes.ai`, `Meta.ai`, `TikTok`) + one-click headless-off manual login (`/api/login*`) |
| **Live Terminal Logs** | Real-time `stdout`/`stderr` streaming filtered per account (`Channel Only` vs `All Accounts`) with colorized severity |
| **Queue Preview Table** | Inspect latest pending/error items, mapped Product IDs, and per-task reset buttons |

---

## 🔌 REST API Surface

Full request/response examples are available in [**docs/API_SPEC.md**](./docs/API_SPEC.md).

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Account-specific Live Control Web Dashboard |
| `GET` | `/api/status` | System health, queue metrics, active cookie pool slots, LINE status |
| `GET` | `/api/logs?account=<id>` | Account-filtered live terminal log stream |
| `POST` | `/api/generate` | Trigger Stage 1 + Stage 2 AI image-to-video pipeline (deduplicated concurrent jobs) |
| `GET` | `/api/queue` | List queued TikTok publishing tasks |
| `POST` | `/api/queue` | Enqueue a generated video with caption, hashtags, and auto-mapped `product_id` |
| `POST` | `/api/run-queue` | Process the next `PENDING` task in TikTok Creator Center + link Affiliate cart |
| `POST` | `/api/queue/reset-errors` | Reset all `ERROR` tasks back to `PENDING` |
| `POST` | `/api/queue/clear` | Safely clear all tasks in the account queue |
| `POST` | `/api/rotate-cookie` | Manually rotate active cookie slot for a specific platform |
| `GET` | `/api/login` / `/api/login-meta` / `/api/login-vibes` | Launch interactive browser with floating "Save Cookies & Close" overlay (`?slot=N`) |
| `POST` | `/api/notify-test` | Send a test notification via LINE Messaging API |

---

## 🏗️ Modular Architecture

```text
core-engine/
├── index.js                     # CLI & multi-account bootstrapper (single / all)
├── src/
│   ├── config/
│   │   ├── accounts.js          # Multi-tenant account profiles, ports, product maps
│   │   └── env.js               # Environment variable loader
│   ├── services/
│   │   ├── browserService.js    # Puppeteer launcher & CDP cookie persistence
│   │   ├── cookiePool.js        # Per-platform cookie slots & auto-rotation
│   │   ├── logger.js            # Tag-aware stdout/stderr live ring buffer
│   │   ├── metaService.js       # Meta.ai visual generation + sniffer
│   │   ├── vibesService.js      # Vibes.ai Studio I2V + 45s smart fallback
│   │   ├── tiktokService.js     # TikTok Creator upload, cart linking, AIGC toggle
│   │   ├── queueService.js      # Atomic JSON queue & 24h temp cleanup
│   │   └── notifyService.js     # LINE Messaging API push alerts
│   ├── views/
│   │   └── dashboard.js         # Zero-dependency SSR Live Web Dashboard
│   └── server.js                # Express app factory per account profile
└── docs/                        # Architecture & API documentation
```

---

## 🛠️ Tech Stack

- **Runtime:** Node.js (ESM)
- **Web & API:** Express 5
- **Browser Automation:** Puppeteer + Chrome DevTools Protocol (CDP) network/cookie hooks
- **Workflow Integration:** Designed for **n8n**, **Make**, or cron-based REST automation
- **Notifications:** LINE Messaging API Push Endpoints

---

## 💼 Commercial Implementation & Custom Setup

Need a custom **TikTok Affiliate Automation**, **AI Video Pipeline**, or **n8n Multi-Account Workflow** tailored for your business or team?

- **GitHub:** [@dangerinw](https://github.com/dangerinw)
- **Available for custom setup, VPS deployment, and API integration** *(Windows / Linux VPS / n8n)*
