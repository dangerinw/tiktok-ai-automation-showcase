# 🔌 REST API Specification

All endpoints are served per account profile (e.g., `http://localhost:3663` for Channel A, `http://localhost:3333` for Channel B).

---

## 1. Trigger AI Image-to-Video Pipeline

`POST /api/generate`

Deduplicates identical concurrent requests so retries from external orchestrators (like n8n) attach to the active worker rather than spawning duplicate browsers.

### Request Body
```json
{
  "filename": "products/1.jpg",
  "prompt": "Minimalist studio lighting, clean neutral backdrop, photorealistic, 8k",
  "animation_prompt": "Slow motion rotation"
}
```

### Response (`200 OK`)
```json
{
  "success": true,
  "media_urls": [
    "https://scontent.xx.fbcdn.net/.../generated_video.mp4"
  ],
  "session_url": "https://vibes.ai/projects/..."
}
```

---

## 2. Enqueue Video for TikTok Posting

`POST /api/queue`

Automatically maps `filename` to the account's `product_id` lookup table (or accepts an explicit `product_id`).

### Request Body
```json
{
  "filename": "products/1.jpg",
  "title": "Minimalist Desk Organizer",
  "caption": "Organize your workspace in seconds!",
  "hashtags": "#workspace #minimalist #desksetup",
  "video_url": "https://scontent.xx.fbcdn.net/.../generated_video.mp4"
}
```

### Response (`200 OK`)
```json
{
  "success": true,
  "data": {
    "id": "1733480000000",
    "product_id": "1730262949798840924",
    "status": "PENDING",
    "created_at": "2026-12-06T12:00:00.000Z"
  }
}
```

---

## 3. Process Next Queued Task

`POST /api/run-queue`

Picks the first `PENDING` entry, downloads the `.mp4` locally, uploads to TikTok Creator Center, links the Affiliate product cart, enables AIGC disclosure, publishes, removes the completed item from the queue, and sends a LINE push alert.

### Response (`200 OK`)
```json
{
  "success": true,
  "message": "Posted and removed task 1733480000000 from queue.",
  "task_id": "1733480000000"
}
```

---

## 4. System Status & Cookie Pool Telemetry

`GET /api/status`

### Response (`200 OK`)
```json
{
  "success": true,
  "account": "main",
  "label": "Channel A (Port 3663)",
  "port": 3663,
  "queueStats": {
    "total": 14,
    "pending": 4,
    "errors": 0
  },
  "cookiePools": {
    "meta": { "totalSlots": 2, "activeSlot": 1, "activeFile": "cookies.json" },
    "vibes": { "totalSlots": 3, "activeSlot": 1, "activeFile": "cookiesvibes.json" },
    "tiktok": { "totalSlots": 1, "activeSlot": 1, "activeFile": "cookiestiktok.json" }
  },
  "lineNotifyEnabled": true
}
```

---

## 5. Additional Management Endpoints

| Method | Path | Purpose |
| :--- | :--- | :--- |
| `GET` | `/api/logs?account=main` | Fetch filtered live terminal logs (`account` or `all`) |
| `GET` | `/api/queue` | Retrieve raw queue array |
| `POST` | `/api/queue/reset-errors` | Reset all `ERROR` tasks to `PENDING` |
| `POST` | `/api/queue/reset/:id` | Reset a specific task ID to `PENDING` |
| `POST` | `/api/queue/clear` | Clear all tasks from the queue |
| `POST` | `/api/rotate-cookie` | Rotate active cookie slot (`{ "platform": "vibes", "reason": "..." }`) |
| `POST` | `/api/notify-test` | Send a test LINE push alert |
| `GET` | `/api/login?slot=1` | Open interactive TikTok login window & save cookies via CDP |
| `GET` | `/api/login-meta?slot=1` | Open interactive Meta.ai login window & save cookies via CDP |
| `GET` | `/api/login-vibes?slot=1` | Open interactive Vibes.ai login window & save cookies via CDP |
