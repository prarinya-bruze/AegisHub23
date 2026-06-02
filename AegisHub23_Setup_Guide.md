# AegisHub23 — คู่มือติดตั้งและโครงสร้างฐานข้อมูล
พัฒนาโดย BCLC23

---

## โครงสร้าง Google Sheets (4 Sheets)

### Sheet 1: Users
| คอลัมน์ | ชื่อ | ประเภท | ตัวอย่าง |
|---------|------|--------|---------|
| A | id | UUID | 550e8400-e29b-... |
| B | username | String | john_doe |
| C | displayName | String | John Doe |
| D | role | Enum: user/admin | user |
| E | publicKey | Base64 String | (WebAuthn Public Key) |
| F | credentialId | Base64 String | (WebAuthn Credential ID) |
| G | status | Enum: pending/approved/suspended | approved |
| H | createdAt | ISO DateTime | 2025-06-01T09:00:00Z |

**ข้อมูลเริ่มต้น:**
- Row 2: admin, Administrator, admin, N/A, N/A, approved

---

### Sheet 2: Login_Logs
| คอลัมน์ | ชื่อ | ประเภท | ตัวอย่าง |
|---------|------|--------|---------|
| A | id | UUID | 550e8400-... |
| B | username | String | john_doe |
| C | displayName | String | John Doe |
| D | date | YYYY-MM-DD | 2025-06-02 |
| E | time | HH:MM:SS | 09:45:33 |
| F | lat | Decimal (ถ้าไม่มี = ว่าง) | 13.756300 |
| G | lng | Decimal (ถ้าไม่มี = ว่าง) | 100.501800 |
| H | userAgent | String | Mozilla/5.0... |
| I | status | Enum: success/failed | success |

---

### Sheet 3: Dashboard_Links
| คอลัมน์ | ชื่อ | ประเภท | ตัวอย่าง |
|---------|------|--------|---------|
| A | id | UUID | 1 |
| B | order | Integer | 1 |
| C | icon | Remix Icon class | ri-dashboard-3-line |
| D | name | String | ระบบ ERP |
| E | url | URL | https://erp.example.com |
| F | description | String | ระบบจัดการองค์กร |
| G | color | HEX Color | #6366f1 |

---

### Sheet 4: Settings
| คอลัมน์ | ชื่อ | ประเภท | ตัวอย่าง |
|---------|------|--------|---------|
| A | key | String | theme |
| B | value | String | dark-slate |

---

## ขั้นตอนการติดตั้ง

### 1. สร้าง Google Sheets
1. เปิด Google Sheets ใหม่
2. เปลี่ยนชื่อไฟล์เป็น "AegisHub23_DB"
3. สร้าง 4 Sheets: Users, Login_Logs, Dashboard_Links, Settings
4. คัดลอก Spreadsheet ID จาก URL (ส่วนระหว่าง /d/ และ /edit)
   - ตัวอย่าง URL: https://docs.google.com/spreadsheets/d/**1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgVE2upms**/edit
   - Spreadsheet ID = `1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgVE2upms`

### 2. ตั้งค่า Google Apps Script
1. เปิด Google Sheets → Extensions → Apps Script
2. ลบโค้ดเดิมทั้งหมด และวางโค้ดจากไฟล์ `AegisHub23_GoogleAppsScript.js`
3. แทนค่า `SPREADSHEET_ID` ด้วย ID จริงของคุณ
4. บันทึกโปรเจกต์ (Ctrl+S)
5. รัน function `initializeSheets()` ครั้งเดียว เพื่อสร้างโครงสร้างและข้อมูลเริ่มต้น
6. Deploy as Web App:
   - Click Deploy → New Deployment
   - Type: Web App
   - Execute as: **Me**
   - Who has access: **Anyone**
   - Copy URL ที่ได้

### 3. ตั้งค่า Frontend
1. เปิดไฟล์ `AegisHub23.html`
2. แก้ไข CONFIG:
```javascript
const CONFIG = {
  GAS_URL: 'วางURL_จาก_Deploy_ที่นี่',
  DEMO_MODE: false  // เปลี่ยนเป็น false เพื่อใช้ GAS จริง
};
```
3. เปิดไฟล์ใน Browser

---

## บัญชีทดสอบ (Demo Mode)

| Username | Password | Role | สถานะ |
|---------|---------|------|------|
| admin | admin1234 | Admin | approved |
| john_doe | (Biometric) | User | approved |
| jane_smith | (Biometric) | User | pending |

**หมายเหตุ:** ใน Demo Mode กดปุ่ม Biometric และกรอก username ใดก็ได้ที่มีในรายการ จะสามารถเข้าระบบได้ทันที

---

## ธีมสีทั้ง 14 ธีม

### Dark Themes (7)
1. dark-slate — Indigo/Slate
2. dark-ocean — Sky Blue
3. dark-emerald — Emerald Green
4. dark-gold — Amber Gold
5. dark-rose — Rose Pink
6. dark-cyber — Purple Cyberpunk
7. dark-noir — Black & White

### Light Themes (7)
8. light-pearl — Pearl White/Indigo
9. light-sky — Sky Blue Light
10. light-mint — Mint Green
11. light-cream — Cream/Amber
12. light-blush — Blush Pink
13. light-lavender — Lavender
14. light-slate — Light Slate Gray

---

## API Endpoints (Google Apps Script)

### GET Actions
- `?action=getLinks` — ดึงข้อมูลลิงก์ทั้งหมด
- `?action=getUsers` — ดึงรายชื่อผู้ใช้
- `?action=getLogs` — ดึง Login Logs
- `?action=healthCheck` — ทดสอบการเชื่อมต่อ

### POST Actions (Body JSON)
- `{"action":"adminLogin","username":"...","password":"..."}` — Admin login
- `{"action":"registerWebAuthn","username":"...","publicKey":"...","credentialId":"..."}` — ลงทะเบียน
- `{"action":"verifyWebAuthn","username":"..."}` — ยืนยันตัวตน
- `{"action":"addLog","username":"...","lat":"...","lng":"..."}` — บันทึก Log
- `{"action":"updateLink","id":"...","name":"...","url":"..."}` — แก้ไขลิงก์
- `{"action":"approveUser","userId":"..."}` — อนุมัติผู้ใช้
- `{"action":"suspendUser","userId":"..."}` — ระงับผู้ใช้
- `{"action":"deleteUser","userId":"..."}` — ลบผู้ใช้
- `{"action":"deleteLog","logId":"..."}` — ลบ Log
- `{"action":"clearAllLogs"}` — ล้าง Logs ทั้งหมด
