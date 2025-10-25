# ช่วงเวลาที่ดำเนินการ
เริ่มต้น: 29 ก.ย. 2568

สิ้นสุด: 26 ต.ค. 2568

# ความคืบหน้าจาก GitHub Repo
<img width="1920" height="952" alt="Screenshot 2025-10-25 202747" src="https://github.com/user-attachments/assets/73deb46b-eb39-49e0-a4aa-27bf4eb7c692" />

# Progress Report
S – Situation

- ระบบเช็คชื่อออนไลน์ทำงานครบลูปแล้ว (Login → Check-in → Dashboard)

T – Task

- เพิ่มคุณลักษณะเชิง analytics และ feedback เพื่อยกระดับระบบให้มีความสมบูรณ์ตามแนวคิด Cloud Architecture

A – Action

- พัฒนา Lambda saveFeedbackFunction เพื่อเก็บคะแนนความเข้าใจ (rating 1–5) และข้อความเพิ่มเติม
- ปรับปรุง getDashboardFunction ให้สามารถรวมข้อมูลการเข้าเรียนรายสัปดาห์ และแปลงเป็นไฟล์ CSV ผ่าน boto3 ใน S3
- ออกแบบหน้า Dashboard ใหม่ให้มีส่วนสรุปเปอร์เซ็นต์การเข้าเรียนต่อสัปดาห์

R – Result

- ระบบสามารถรับ feedback จากนักศึกษาได้จริง และเก็บไว้ใน DynamoDB
- Dashboard แสดงข้อมูลสรุปการเข้าเรียนรายสัปดาห์ และมีปุ่ม Download CSV ที่อาจารย์สามารถกดดาวน์โหลดข้อมูลทั้งหมดได้