# PhysicsGo

เว็บเรียนฟิสิกส์ ม.ปลาย (ม.4–ม.6) — บทเรียนสั้น แล็บจำลอง และ dashboard
เว็บ static (HTML / CSS / JavaScript ล้วน ไม่ต้อง build) แปลงจากดีไซน์ Figma:
https://www.figma.com/design/3ZAdRYVq0mkfhhdJAck2Xn

## หน้าในเว็บ
| Path | ไฟล์ | รายละเอียด |
|---|---|---|
| `/` | `index.html` | Landing page |
| `/dashboard` | `dashboard.html` | Dashboard นักเรียน |
| `/lesson` | `lesson.html` | บทเรียนเรื่องความเร่ง |
| `/lab` | `lab.html` | แล็บจำลองโพรเจกไทล์ (ปรับค่าได้จริง) |
| — | `404.html` | หน้าไม่พบ (Vercel ใช้อัตโนมัติ) |

## โครงสร้างโปรเจกต์
```
.
├── index.html · dashboard.html · lesson.html · lab.html · 404.html
├── css/styles.css      # design tokens (ตรงกับ Figma variables) + responsive layout
├── js/app.js           # เมนูมือถือ + simulation ของแล็บ
├── vercel.json         # clean URLs + security headers + cache
├── package.json        # สคริปต์รันในเครื่อง (ไม่มี dependency)
├── robots.txt
└── README.md
```

## รันในเครื่อง
```bash
npm run dev          # เปิด http://localhost:3000
# หรือ
python3 -m http.server 8080
```

## อัปโหลดขึ้น GitHub
```bash
cd physicsgo
git init
git add .
git commit -m "Initial commit: PhysicsGo static site"
git branch -M main
git remote add origin https://github.com/<username>/physicsgo.git
git push -u origin main
```
(สร้าง repo เปล่าบน github.com/new ก่อน โดยไม่ต้องติ๊กเพิ่ม README / .gitignore)

## Deploy ขึ้น Vercel
1. เข้า https://vercel.com/new แล้ว **Import** repo `physicsgo` จาก GitHub
2. ตั้งค่าดังนี้ (Vercel จะตรวจจับให้เอง):
   - **Framework Preset:** Other
   - **Build Command:** เว้นว่าง
   - **Output Directory:** เว้นว่าง (ใช้โฟลเดอร์ราก)
   - **Install Command:** เว้นว่าง
3. กด **Deploy** — เสร็จแล้วได้ URL แบบ `https://physicsgo-xxxx.vercel.app`

หลังจากนี้ ทุกครั้งที่ `git push` ขึ้น `main` Vercel จะ deploy ใหม่อัตโนมัติ
และทุก Pull Request จะได้ Preview URL แยกต่างหาก

หรือใช้ CLI: `npx vercel --prod`

## หมายเหตุ
- ฟอนต์ Prompt โหลดจาก Google Fonts (มี fallback เป็น Noto Sans Thai / system-ui)
- `vercel.json` ตั้ง Content-Security-Policy ไว้เข้มงวด: ถ้าจะเพิ่มสคริปต์หรือบริการภายนอก
  (เช่น analytics) ต้องเพิ่มโดเมนใน `script-src` / `connect-src` ด้วย
- เปิด `cleanUrls` — ลิงก์ `lab.html` จะ redirect เป็น `/lab` อัตโนมัติ
- ลิงก์ “ควิซ / อันดับ / เกี่ยวกับเรา / FAQ / นโยบายความเป็นส่วนตัว” ยังเป็น placeholder (`#`)
- ยังไม่ได้ใส่ LICENSE — เลือกให้เหมาะกับโปรเจกต์ก่อนเปิดเป็น public repo
