# 📐 System Architecture & Engineering Design

This document outlines the internal architecture and reliability patterns implemented in the **TikTok Affiliate AI Automation Engine**.

---

## 1. Multi-Tenant Isolation Model

Rather than duplicating codebases per TikTok channel, a centralized **Core Engine** serves N isolated channel profiles simultaneously from a single Node.js process (or per-port processes).

```mermaid
flowchart TB
    Entry["index.js (--account=all | main | channel_b)"] --> Engine["Core Engine (src/server.js)"]
    Engine --> P1["Express App :3663 (Profile A)"]
    Engine --> P2["Express App :3333 (Profile B)"]

    P1 --> D1["BaseDir A<br/>products/ | tiktok_queue.json | cookies*.json"]
    P2 --> D2["BaseDir B<br/>products_b/ | tiktok_queue.json | cookies*.json"]

    Engine --> Logger["Tag-Aware Logger (stdout/stderr hook)"]
    Logger -->|"account=main"| P1
    Logger -->|"account=channel_b"| P2
```

Each profile defines:
- `id` & `label`: Account identifier used for log tagging and LINE alerts.
- `port`: Independent HTTP port for REST API & Web Dashboard.
- `baseDir`: Isolated directory storing product images, temporary media, `tiktok_queue.json`, and platform cookies.
- `productMap`: Filename-to-TikTok Product ID dictionary.

---

## 2. Dual-Stage AI Pipeline & Timeout Prevention

1. **Stage 1 (`metaService.js`)**:
   - Launches stealth Puppeteer instance with active `Meta.ai` cookie slot.
   - Polls chat composer input (up to 20s) and dismisses transient login/reload prompts.
   - Uploads base product image via hidden `<input type="file">`, enforces `Thinking` mode, submits visual prompt, and intercepts high-res CDN image URLs via response sniffer.
2. **Stage 2 (`vibesService.js`)**:
   - Navigates to `Vibes.ai`, initializes a new Studio project, uploads the Stage-1 enhanced image, and triggers pointer events (`page.mouse.click`) on the uploaded media card to open the React action drawer.
   - **Fast Auto-Animate Mode (`VIBES_MODE=auto`)**: Triggers native `Auto animate` for predictable ~35s video rendering.
   - **Smart-Switch Fallback (`VIBES_MODE=manual`)**: If a manual prompt takes >45s without completion, automatically switches to `Auto animate` on the active project instead of waiting 180s for a timeout.
   - Extracts `.mp4` streams via network sniffer (`content-type: video` / `.mp4`) with DOM `<video>` polling fallback.

---

## 3. Cookie Pool & Session Recovery

- Cookies are strictly isolated per platform (`meta`, `vibes`, `tiktok`) and per account directory.
- Supports multi-slot naming (`cookiesvibes.json`, `cookiesvibes_2.json`, etc.).
- On credit exhaustion, quota limits, or generation alerts, `cookiePool.rotateCookie()` switches the active slot index in memory and retries without interrupting the API caller.
- If all slots expire (`AUTH_REQUIRED`), `notifyService` dispatches an urgent **LINE Messaging API** alert containing the exact local login URL (`/api/login-vibes?slot=1`).

---

## 4. Queue Resilience & TikTok Creator Automation

- **Atomic Writes:** Queue updates write to a temporary `.tmp` file before replacing `tiktok_queue.json`, preventing JSON corruption during crashes.
- **24-Hour Temp Hygiene:** On startup, stale `temp_generated_*` and `temp_tiktok_upload_*` files older than 24 hours are purged automatically.
- **Multi-Strategy Selectors:** Product search, confirmation dialogs, and the AI-generated content (AIGC) toggle handle both **English** and **Thai** TikTok Studio DOM layouts with XPath and bounding-box click fallbacks.
