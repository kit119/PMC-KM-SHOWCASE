# PMC: KM Showcase Virtual Exhibition

นิทรรศการเสมือนจริงแบบ 3 มิติ (3D Virtual Exhibition) สำหรับงาน **PMC: KM Showcase** ของฝ่ายบริหารและก่อสร้างโรงไฟฟ้าพลังความร้อน (อหก.) กฟผ. พัฒนาในรูปแบบเว็บแอปพลิเคชันไฟล์เดียว (Single-file HTML) ด้วย **Three.js** ที่รองรับการใช้งานแบบออฟไลน์และเปิดผ่านเว็บเบราว์เซอร์ได้ทันที

*(An interactive 3D Virtual Exhibition for the **PMC: KM Showcase** by the Power Plant Management and Construction Division (PMC / อหก.), EGAT. Built as an offline-capable, single-file HTML application powered by **Three.js**.)*

---

## 🇹🇭 ภาษาไทย (Thai)

### ✨ ฟีเจอร์หลัก
* **นิทรรศการ 3 มิติ 8 ห้อง 8 ธีม 8 ผัง:** รองรับการจัดวางผังห้องอัตโนมัติ (เช่น Square, Circle, Corridor, Theater, Maze, Zigzag, Cross, Grid) พร้อมธีมบรรยากาศที่หลากหลายและเพลงประกอบแยกตามห้อง
* **ระบบผู้นำเสนอและเสียงบรรยาย:** แสดงรูปผู้นำเสนอแบบตัดพื้นหลังอัตโนมัติ (Cutout) พร้อมรองรับไฟล์เสียงบรรยาย (`.mp3`) และระบบอ่านออกเสียงภาษาไทย (Web Speech API) กรณีไม่มีไฟล์เสียง
* **โหมดนำชมอัตโนมัติ (Auto Tour) & Minimap:** เดินชมโปสเตอร์อัตโนมัติ คลิกที่แผนที่ย่อ (Minimap) เพื่อข้ามไปยังจุดที่ต้องการ หรือซูมดูภาพโปสเตอร์แบบเต็มจอได้สูงสุด 6 เท่า
* **ภารกิจสะสมดาวและไอเทม (KM Showcase Quest):**
  * เปิดดูโปสเตอร์จนครบ 8 วินาทีหรือฟังเสียงบรรยายจบเพื่อรับ **ดาว (★)**
  * ค้นหา **ไอเทมลับ 5 ชิ้น** ในแต่ละห้อง (คลิกที่ไกด์เพื่อขอคำใบ้ทิศทางได้) สลับโหมดไอเทมได้ระหว่าง *สุภาพ* และ *แฟนตาซี*
  * ระบบบันทึกข้อมูลการเยี่ยมชมและคะแนนโหวตลงในเบราว์เซอร์ (`localStorage`) อัตโนมัติ
* **Gift Shop & ใบประกาศนียบัตร:** แลกรับการ์ดสะสม (เมื่อเก็บไอเทมครบ 2 ชิ้นต่อห้อง) และสั่งพิมพ์ใบประกาศนียบัตรขนาด A4 แนวนอนได้ทันที (Bronze, Silver, Gold, KM Fellow)

### 🏛️ ห้องนิทรรศการทั้งหมด (8 ห้อง)
1. **Registration** — จุดลงทะเบียนและแนะนำงาน (4 หัวข้อ)
2. **1. Internal Learning** — การเรียนรู้ภายใน เช่น SMR, BAQ 2026, Hydrogen, Net Zero, Geothermal, CCUS, CIGRE 2027 (14 หัวข้อ)
3. **2. External Learning** — การเรียนรู้จากภายนอก เช่น Thailand Research Expo 2026, ศูนย์การเรียนรู้ กฟผ., 12th BAQ 2026 (3 หัวข้อ)
4. **3. KM Sharing** — แบ่งปันความรู้ สรุปประเด็นจากการประชุม 12th BAQ 2026 (10 หัวข้อ)
5. **4. REnovation and Transition** — พลังงานหมุนเวียนและการเปลี่ยนผ่าน เช่น PDP 2024, BIM, GASTECH Bangkok 2026, TSX 2026 (14 หัวข้อ)
6. **5. Innovation** — นวัตกรรมและสิ่งประดิษฐ์ เช่น Primavera P6 (XER), LoRa, Site SPARK, PMC Waste Tracking, Xite Flow, EDMS (12 หัวข้อ)
7. **6. AI Rise-Up** — ปัญญาประดิษฐ์ทะยาน เช่น AI Checky, Doc ไม่ดอง AI Agent, คู่มือตรวจสอบงานก่อสร้าง, Multi-Agent & RAG (4 หัวข้อ)
8. **Gift Shop** — ร้านค้าแลกของที่ระลึกและการ์ดสะสม พร้อมพิมพ์ใบประกาศนียบัตร (2 หัวข้อ)

### 🎮 วิธีใช้งานและปุ่มควบคุม
* **เดิน:** กดปุ่ม `W`, `A`, `S`, `D` หรือปุ่มลูกศร (`↑ ↓ ← →`) หรือคลิกที่พื้นห้อง
* **หันมุมมอง:** คลิกค้างแล้วลากเมาส์ (หรือใช้นิ้วปัดบนหน้าจอมือถือ)
* **เข้า/ออก:** เลื่อนลูกกลิ้งเมาส์ (Scroll Wheel)
* **ดูโปสเตอร์:** คลิกที่โปสเตอร์ 1 ครั้งเพื่อเดินเข้าไปหา และคลิกซ้ำอีกครั้งเพื่อเปิดดูภาพขยายเต็มจอ (รองรับการซูมด้วยลูกกลิ้งเมาส์หรือ Pinch-to-zoom)
* **ขอคำใบ้ / โหวต:** แตะที่ **ไกด์** เพื่อขอคำใบ้หาไอเทม หรือแตะที่ป้าย **จุดลงทะเบียน / จุดเซฟ** เพื่อกรอกชื่อ โหวตคะแนน และดูสรุปผล

### 📁 โครงสร้างไฟล์ (Assets)
แก้ไขเนื้อหาห้อง ชื่อโปสเตอร์ และลิงก์โหวตได้โดยตรงในตัวแปร `DATA` ภายในไฟล์ `index.html` โดยจัดวางไฟล์สื่อไว้ในโฟลเดอร์ `assets/` ดังนี้:
```text
.
├── index.html
└── assets/
    ├── three.module.min.js       # ไลบรารี Three.js แบบ Offline
    ├── fonts/                    # ฟอนต์ Chakra Petch (.woff2)
    ├── decor/                    # ของตกแต่งประจำห้อง (.webp/.png)
    ├── song/                     # เพลงประกอบประจำห้อง (.mp3)
    ├── main/, internal/, external/, temp/, work/, gift/
    │   └── <id>.jpg / .webp / .png / .mp3 / .jfif


## 🇬🇧 English

### ✨ Key Features
* **8 Interactive 3D Rooms:** Dynamically generated room layouts (Square, Circle, Corridor, Theater, Maze, Zigzag, Cross, Grid) paired with distinct visual themes and background music.
* **Presenters & Narration:** Supports automatic background-removed presenter cutouts, room/poster audio narration (`.mp3`), and Thai Web Speech API fallback.
* **Auto Tour & Minimap:** Guided automatic camera tour, clickable minimap for instant navigation, and a full-screen poster viewer with up to 6x zoom.
* **KM Showcase Quest (Gamification):**
  * View a poster for 8 seconds or finish its audio narration to earn a **Star (★)**.
  * Discover **5 hidden items** per room (click the 3D guide for directional hints), with toggleable *Office* and *Fantasy* icon modes.
  * Automatically saves visitor info, stars, items, and room votes in `localStorage`.
* **Gift Shop & Certificates:** Unlock collectible cards (2+ items per room) and print landscape A4 certificates directly from the browser (**Bronze**, **Silver**, **Gold**, **KM Fellow**).

### 🏛️ Exhibition Rooms
| # | Room | Description | Posters |
|:-:|:---|:---|:-:|
| 0 | **Registration** | Welcome, introduction, and division overview | 4 |
| 1 | **1. Internal Learning** | SMR, BAQ 2026, Hydrogen, Net Zero, Geothermal, CCUS, Wind, CIGRE 2027 | 14 |
| 2 | **2. External Learning** | Thailand Research Expo 2026, EGAT Learning Center, 12th BAQ 2026 | 3 |
| 3 | **3. KM Sharing** | Session highlights from the 12th Better Air Quality (BAQ) 2026 | 10 |
| 4 | **4. REnovation and Transition** | PDP 2024, BIM, GASTECH Bangkok 2026, TSX 2026, and clean tech | 14 |
| 5 | **5. Innovation** | Primavera P6 (XER), LoRa monitoring, Site SPARK, Waste Tracking, Xite Flow, EDMS | 12 |
| 6 | **6. AI Rise-Up** | AI Checky, Doc Agent, Construction Manual AI, Multi-Agent & RAG for TOR | 4 |
| 7 | **Gift Shop** | Collectible cards and printable A4 certificates | 2 |

### 🎮 Controls
* **Move:** `W` `A` `S` `D` / Arrow keys, or click on the floor.
* **Look around:** Click and drag (or swipe on touch devices).
* **Forward / Backward zoom:** Mouse scroll wheel.
* **Inspect Poster:** Click once to approach, click again to open full-screen zoom view (scroll or pinch to zoom).
* **Hints & Voting:** Click the **Guide** for hidden item hints, or click the **Registration / Save Kiosk** to enter visitor details, vote for rooms, copy a summary, or print certificates.

### 🛠️ Tech Stack & Credits
* **Engine:** [Three.js](https://threejs.org/) (bundled locally as `three.module.min.js` for offline use)
* **Typography:** [Chakra Petch](https://fonts.google.com/specimen/Chakra+Petch) (locally hosted `.woff2`)
* **Background Music:** Dhalius Music (CC BY-SA 4.0) with Web Audio API synthesizer fallback
