# Lucky

แอพวิเคราะห์ราคาบอล ตัวแอพจริงรันบน claude.ai
https://claude.ai/artifact/S4KyP3bdKrYkAa7mZwep3T

## กติกาที่ต้องทำเสมอ
เจ้าของแอพสั่งไว้: เมื่อแก้ไขแอพเสร็จ (ทดสอบผ่านแล้ว) ให้ทำทั้งสองอย่างในรอบเดียวกัน ไม่ต้องถามซ้ำ
1. อัปเดตแอพบน claude.ai ที่ลิงก์เดิม (แชร์แบบ public, title "Lucky")
2. คัดลอกไฟล์แอพเดียวกันไปที่ `app/index.html` ใน repo นี้ แล้ว commit และ push ขึ้น `main`

ก่อนแก้ ให้เทียบ `app/index.html` กับเวอร์ชันบน claude.ai ถ้าไม่ตรง ให้ยึดเวอร์ชันบน claude.ai

## โครงสร้าง
- `app/index.html` โค้ดแอพ (สำเนา) ใช้งานได้จริงเมื่อเปิดผ่าน claude.ai เท่านั้น
- `index.html`, `manifest.webmanifest`, ไฟล์ไอคอน `.png` คือหน้าทางเข้าและไอคอนหน้าจอโฮม (GitHub Pages)
  อย่าเอาโค้ดแอพมาทับ `index.html`

## ความสามารถที่แอพประกาศไว้
`{"db":{},"sample":{"webSearch":true,"images":true},"ui":{"claims":"all"},"user":{}}`

## ข้อควรระวัง
repo นี้เป็น public ห้ามใส่อีเมล รหัสผ่าน (รวมถึง SBOBET) หรือข้อมูลส่วนตัว
