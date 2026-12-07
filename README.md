# KitchSync Field Capture (PWA)

แอปพลิเคชัน **Progressive Web App (PWA)** สำหรับทีมภาคสนามในการสแกนบาร์โค้ดและถ่ายภาพสินค้าในซุปเปอร์มาร์เก็ตแบบ **Offline-First** สร้างด้วย **HTML5 + Tailwind CSS + Vanilla JS** โดยไม่ต้องใช้ Build Step

---

## โครงสร้างไฟล์ (Project Structure)

```text
KitchSync-Field-Capture/
├── index.html      # หน้าหลักของแอป (UI Dark Supermarket Mode + Camera/Scanner + Dexie.js)
├── manifest.json   # PWA Web App Manifest (standalone, theme #064e3b, bg #0b1411)
├── sw.js           # Service Worker แคชไฟล์พื้นฐานและ CDN สำหรับใช้งานออฟไลน์
├── icon.svg        # ไอคอนแอปแบบ SVG (any / maskable)
└── README.md       # เอกสารสถาปัตยกรรมและวิธีใช้งาน
```

---

## สถาปัตยกรรมระบบ (Architecture)

1. **Dark Supermarket Mode UI**
   - พื้นหลังเข้ม `#0b1411` และโทนสี Emerald (`#064e3b`, `#10b981`) ลดแสงสะท้อนในซุปเปอร์มาร์เก็ต พร้อมรองรับ `env(safe-area-inset-top / bottom)` สำหรับจอมือถือมีรอยบาก
   - แถบ **Step 6 ช่องด้านบน**: ช่องที่ 1 สีฟ้า (`#38bdf8`) = สแกนบาร์โค้ด, ช่องที่ 2–6 สีเขียว (`#10b981`) = ถ่ายรูปสินค้า 1–5
   - **วงแหวนชัตเตอร์ SVG 6 ช่อง (ช่องละ 60° ตามเข็มนาฬิกา)**:
     - ช่องที่ 1 (สีฟ้า `#38bdf8`): มุม `0°–60°` วัดตามเข็มนาฬิกาจาก 12 นาฬิกา (กึ่งกลางอยู่ที่ตำแหน่ง **1 นาฬิกา**)
     - ช่องที่ 2–6 (สีเขียว `#10b981`): เรียงต่อกันตามเข็มนาฬิกา (`60°–120°`, `120°–180°`, `180°–240°`, `240°–300°`, `300°–360°`)

2. **Single Camera Session**
   - เปิดกล้องหลังด้วย `getUserMedia({ video: { facingMode: { ideal: 'environment' }, width: { ideal: 1920 }, height: { ideal: 1080 } } })` ค้างไว้ตลอดรอบการทำงาน
   - เมื่อกด `Next →` เพื่อบันทึกและขึ้นชิ้นถัดไป จะรีเซ็ตเฉพาะสถานะข้อมูลกลับ Step 1 โดย **ไม่ปิด-เปิดกล้องใหม่** เพื่อความเร็วสูงสุด
   - หยุดสตรีมกล้องเฉพาะเมื่อกดปุ่ม `Next → (2x Exit)` ซ้ำ 2 ครั้งภายใน `500ms`

3. **ระบบสแกนบาร์โค้ด & จับภาพ**
   - **Primary**: Native `BarcodeDetector` API (`ean_13`, `ean_8`, `upc_a`, `upc_e`, `code_128`)
   - **Fallback**: `@zxing/library` โหลดผ่าน CDN อัตโนมัติเมื่อเบราว์เซอร์ไม่รองรับ `BarcodeDetector`
   - **Manual Input**: ปุ่ม `กรอกเอง` สำหรับกรณีฉลากยับหรือสแกนไม่ติด
   - ทันทีที่สแกนติด ระบบจะจับภาพเฟรมกล้อง ณ ขณะนั้นย่อขนาด (ด้านยาวสูงสุด `1080px`, JPEG `0.85`) เก็บเป็น `barcodeImage` คู่กับเลข `barcode` พร้อมเสียงติ๊ด (Web Audio API) และการสั่น (`navigator.vibrate`)

4. **การเช็กซ้ำและฐานข้อมูลออฟไลน์ (Offline-First)**
   - **Central Catalog Cache**: ดึงข้อมูลจาก `https://ceogeorgecop.github.io/kitchsync-data/data/barcodes.json` แบบ non-blocking และแคชลง `localStorage` (TTL 12 ชั่วโมง)
   - **Duplicate Check**: ตรวจสอบทั้งในคลังกลางและในคิว IndexedDB หากพบซ้ำจะขึ้นแถบเตือน **"มีในคลังแล้ว"** พร้อมปุ่ม **"ข้าม"** และ **"ถ่ายทับ"**
   - **IndexedDB (Dexie.js)**: ฐานข้อมูลชื่อ `KitchSyncFieldDB` ตาราง `queue`
     ```js
     {
       id,            // auto-increment primary key
       barcode,       // เลขบาร์โค้ด
       barcodeImage,  // Data URL (JPEG 0.85, max 1080px)
       photos,        // Array ของภาพสินค้า 0-5 รูป (JPEG 0.85, max 1080px)
       createdAt,     // ISO timestamp
       status         // 'pending' | 'exported'
     }
     ```

5. **ระบบ Export `.zip` เข้า Studio & Sync Bridge**
   - **Export `.zip` (JSZip)**: แพ็กรายการที่ค้างส่ง (`pending`) หรือเลือก `"Export ทั้งหมด"` เป็นไฟล์ `kitchsync_field_YYYYMMDD_HHMM.zip` เมื่อดาวน์โหลดสำเร็จจะอัปเดตสถานะใน IndexedDB เป็น `exported` (ไม่ลบทิ้งทันที เผื่อต้องโหลดซ้ำ)
   - **โครงสร้างภายในไฟล์ `.zip`**:
     ```text
     kitchsync_field_YYYYMMDD_HHMM.zip
     ├── batch_manifest.json
     └── photos/
         ├── 8851234567890_barcode.jpg
         ├── 8851234567890_1.jpg
         └── 8851234567890_2.jpg
     ```
   - **โครงสร้าง `batch_manifest.json`**:
     ```json
     {
       "exportedAt": "2026-12-07T09:30:00.000Z",
       "totalItems": 1,
       "items": [
         {
           "barcode": "8851234567890",
           "code": "8851234567890",
           "capturedAt": "2026-12-07T09:20:00.000Z",
           "barcodeImage": "photos/8851234567890_barcode.jpg",
           "photos": [
             "photos/8851234567890_1.jpg",
             "photos/8851234567890_2.jpg"
           ]
         }
       ]
     }
     ```
   - **Sync Bridge (ขั้นสูง)**: ตั้งค่า Bridge URL (ค่าเริ่มต้น `http://127.0.0.1:3999`, บันทึกใน `localStorage`) เพื่อส่งข้อมูล JSON + Base64 รูปภาพไปยัง `POST <bridgeUrl>/api/field-queue` โดยตรง หากเชื่อมต่อไม่ได้ระบบจะแจ้งเตือนให้ใช้ปุ่ม **Export `.zip`** แทน
   - **การจัดการคิว**: รองรับการลบรายชิ้น, `🧹 ล้างรายการที่ Export แล้ว`, และ `🗑️ ล้างคิวทั้งหมด` พร้อมหน้าต่างยืนยันก่อนลบ

---

## วิธีใช้งาน (Usage)

1. **เปิดใช้งานบนเครื่องหรือผ่าน HTTPS**
   - กล้อง (`getUserMedia`) และ Service Worker ต้องรันผ่าน `https://` หรือ `http://localhost`
   - ตัวอย่างการรันเซิร์ฟเวอร์ทดสอบบนเครื่อง:
     ```bash
     npx serve .
     # หรือ
     python -m http.server 8080
     ```
2. **ขั้นตอนการเก็บข้อมูลภาคสนาม**
   - **Step 1 (สีฟ้า — 1 นาฬิกา)**: เล็งบาร์โค้ดให้อยู่ในกรอบ (หรือกด `กรอกเอง`) เมื่อสแกนติดจะมีเสียงติ๊ด + สั่น และเลื่อนเข้า Step 2 อัตโนมัติ
   - **Step 2–6 (สีเขียว)**: กดปุ่มชัตเตอร์ตรงกลางเพื่อถ่ายภาพสินค้าได้สูงสุด 5 รูป วงแหวนสีเขียวจะติดไฟทีละช่องตามเข็มนาฬิกา
   - **ตรวจสอบ/ลบรูป**: กดปุ่มอัลบั้มด้านขวา (มี Badge จำนวนรูป) เพื่อดูภาพบาร์โค้ดและภาพสินค้า 1–5 หรือลบรูปที่ไม่ต้องการ
   - **บันทึกและไปชิ้นถัดไป**: กดปุ่ม **`Next →`** 1 ครั้ง เพื่อบันทึกลง IndexedDB และรีเซ็ตกลับ Step 1 ทันที
   - **พักกล้อง**: กดปุ่ม **`Next → (2x Exit)`** 2 ครั้งติดกันภายใน `500ms` เพื่อหยุดกล้องและเข้าหน้าพัก/สรุปคิว
   - **ดูคิวรอซิงก์**: กดปุ่ม Pill **`Ready to Sync: X`** ด้านล่างสุด เพื่อเปิด Drawer ดูรายการที่บันทึกไว้ทั้งหมดและลบรายชิ้นได้
