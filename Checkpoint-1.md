# ช่วงเวลาที่ดำเนินการ
เริ่มต้น: 25 ส.ค. 2568

สิ้นสุด: 26 ก.ย. 2568

# Progress Report
S – Situation

ผู้ใช้ (นักศึกษา/อาจารย์) ยังไม่มีวิธีที่สะดวกในการเช็คชื่อออนไลน์

หน้าเว็บเช็คชื่อจำเป็นต้องใช้งานง่ายและพร้อมให้ deploy บน Cloud

T – Task

ออกแบบ UI/UX ให้เข้าใจง่ายและใช้งานสะดวก

ทำ Frontend Prototype ที่สามารถ deploy ได้จริงบน AWS S3

KPI: มี prototype ที่ deploy แล้ว พร้อมให้ผู้ใช้เริ่มทดสอบ flow เบื้องต้น

A – Action

ทีม UI/UX ใช้ Figma ออกแบบหน้าจอ → หน้า Login, หน้าเช็คชื่อ, Dashboard อาจารย์

ทีม Frontend พัฒนา static site (React) และ deploy บน AWS S3 + CloudFront

ทดสอบการเข้าถึงผ่าน public URL

R – Result

ได้ Figma UI Design ครบทุกหน้าหลัก

Deploy Frontend สำเร็จ → นักศึกษาสามารถเข้าผ่าน URL ได้

ตรงตาม Well-Architected Pillars:

Operational Excellence: มีระบบ prototype ที่ deploy และ monitor ได้

Performance Efficiency: ใช้ CloudFront ทำให้โหลดได้เร็วขึ้น (~40% เมื่อเทียบกับไม่ใช้ CDN)