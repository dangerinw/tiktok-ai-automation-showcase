<div align="center">

<img src="./assets/cover-banner.png" alt="TikTok Affiliate AI Automation Engine" width="760" />

# 🚀 ระบบบอท AI สร้างคลิป & โพสต์ TikTok ปักตะกร้าอัตโนมัติ

**แพลตฟอร์ม Automation ครบวงจรสำหรับ TikTok Affiliate: เจนภาพ/คลิป AI, โพสต์ออโต้, ปักตะกร้า, คุมหลายช่อง + แจ้งเตือน LINE**

[**🚀 ทดลองเล่น Live Demo**](https://dangerinw.github.io/tiktok-ai-automation-showcase/) · [**🇺🇸 English**](./README.md) · [**🇹🇭 ภาษาไทย (Thai)**](./README.th.md) · [**📐 สถาปัตยกรรมระบบ**](./docs/ARCHITECTURE.md) · [**🔌 คู่มือ API**](./docs/API_SPEC.md)

> **Portfolio Showcase:** Repository นี้จัดทำขึ้นเพื่อแสดงสถาปัตยกรรมระบบ โครงสร้าง API และตัวอย่างหน้าจอ Dashboard ของระบบ Automation สำหรับงานจริง (ซอร์สโค้ดหลักฉบับเต็มเก็บเป็น Private สำหรับลูกค้าที่สั่งติดตั้ง)

</div>

---

## ✨ จุดเด่นของระบบ

1. **🎬 AI สร้างภาพและวิดีโออัตโนมัติ (`Meta.ai` + `Vibes.ai`)**
   - รับรูปสินค้าต้นฉบับแล้วอัปสเกล/สร้างฉากใหม่ด้วย AI ก่อนนำไปทำคลิปเคลื่อนไหว (Image-to-Video)
   - ใช้โหมด **Fast Auto Animate (~35 วินาที)** ลดปัญหาค้างหรือ Timeout พร้อมระบบ Smart Fallback

2. **🛒 อัปโหลดลง TikTok พร้อมปักตะกร้าสินค้าอัตโนมัติ**
   - จับคู่รหัสสินค้า (`Product ID`) จากไฟล์รูปภาพให้อัตโนมัติ
   - รองรับหน้าเว็บ TikTok Creator Center ทั้งเมนู **ภาษาไทยและภาษาอังกฤษ**
   - ใส่ Title, Caption, Hashtags และเปิดสวิตช์ **AIGC (เนื้อหาที่สร้างโดย AI)** ครบจบในขั้นตอนเดียว

3. **👥 แยกการทำงานหลายบัญชี (Multi-Account Isolation)**
   - รันได้หลายช่องพร้อมกันบนคนละพอร์ต (เช่น `:3663`, `:3333`)
   - แยกไฟล์คิวงาน โฟลเดอร์สินค้า และไฟล์ Cookie ของแต่ละช่อง 100% ไม่ปะปนกัน

4. **🍪 ระบบ Cookie Pool & สลับบัญชีสำรองอัตโนมัติ**
   - แยก Cookie ระหว่าง `Meta.ai`, `Vibes.ai` และ `TikTok` ชัดเจน
   - รองรับหลาย Slot (`Slot 1, Slot 2, ...`) พร้อมสลับบัญชีอัตโนมัติเมื่อติดลิมิต

5. **📊 Live Web Dashboard ควบคุมผ่านเบราว์เซอร์**
   - ดูสถิติคิวงาน, กดสั่งรันคิวทันที, ปลดล็อคงานที่ติด Error หรือกดล้างคิวได้
   - ดู **Live Terminal Logs** แบบแยกเฉพาะช่องหรือดูรวมทุกช่องได้แบบเรียลไทม์
   - มีปุ่มกดเปิดเบราว์เซอร์เพื่อ Login เก็บ Cookie ใหม่ได้ในคลิกเดียว

6. **📲 แจ้งเตือนผ่าน LINE Messaging API**
   - ส่งข้อความแจ้งเตือนเข้า LINE ทันทีเมื่อโพสต์สำเร็จ หรือเมื่อตรวจพบ Cookie หลุดพร้อมแนบลิงก์แก้ไข

---

## ⚡ ทดลองเล่น Interactive Live Demo บนเบราว์เซอร์

ลองกดทดสอบ **จำลอง Pipeline เจนคลิป AI + ปักตะกร้า, สลับหลายช่อง, สลับ Cookie Pool และดูแจ้งเตือน LINE** ได้ทันทีผ่านลิงก์ด้านล่าง:

<div align="center">

[![Launch Interactive Demo](https://img.shields.io/badge/🚀_เปิดหน้า_LIVE_DEMO-คลิกทดลองเล่นระบบจริง-10b981?style=for-the-badge)](https://dangerinw.github.io/tiktok-ai-automation-showcase/)

<a href="https://dangerinw.github.io/tiktok-ai-automation-showcase/">
  <img src="./assets/demo-preview.gif" alt="Interactive Live Demo Preview" width="850" />
</a>

</div>

---

## 🔄 ขั้นตอนการทำงาน (End-to-End Workflow)

<div align="center">
<img src="./assets/workflow.jpg" alt="End-to-End Workflow" width="850" />
</div>

---

## 🖥️ ตัวอย่างหน้าจอ Live Dashboard จริง

<div align="center">
<img src="./assets/live-dashboard.png" alt="Live Dashboard" width="850" />
</div>

---

## 🔌 REST API สำหรับเชื่อมต่อ n8n / Make

- `POST /api/generate` — สั่งเจนภาพและวิดีโอจากรูปสินค้า
- `POST /api/queue` — เพิ่มงานลงคิวพร้อมแคปชั่น แฮชแท็ก และรหัสสินค้า
- `POST /api/run-queue` — สั่งอัปโหลดคลิปลง TikTok และปักตะกร้า
- `GET /api/status` — ตรวจสอบสถานะคิวงานและ Cookie Pool
- `GET /api/logs?account=<id>` — ดึง Log สดแยกตามช่อง

ดูรายละเอียด JSON Payload เพิ่มเติมได้ที่ [**docs/API_SPEC.md**](./docs/API_SPEC.md)

---

## 💼 ติดต่อสอบถาม / จ้างวางระบบ

สนใจวางระบบบอท AI สร้างคลิป & โพสต์ TikTok ปักตะกร้าอัตโนมัติ หรือเชื่อมต่อกับ n8n บนเครื่อง PC / VPS:
- **GitHub:** [@dangerinw](https://github.com/dangerinw)
- พร้อมให้คำปรึกษาและติดตั้งใช้งานจริงครบวงจรครับ
