# ช่วงเวลาที่ดำเนินการ
เริ่มต้น: 29 ก.ย. 2568

สิ้นสุด: 26 ต.ค. 2568

# Update Architecture Diagram
<img width="2000" height="600" alt="diagram" src="https://github.com/user-attachments/assets/6f000ac3-53a8-46ec-830b-b47dbb0324c5" />

# ความคืบหน้าจาก GitHub Repo
<img width="2000" height="600" alt="image" src="https://github.com/user-attachments/assets/650a6c1b-786c-4bae-a3b3-bc1a72931e20" />

# Progress Report
S – Situation

- ระบบเช็คชื่อออนไลน์ทำงานครบลูปแล้ว (Login → Check-in → Dashboard) แล้วแต่ยังขาดส่วนวิเคราะห์ข้อมูล (analytics) และการ feedback

T – Task

- เพิ่มคุณลักษณะเชิง analytics และ feedback เพื่อยกระดับระบบให้สอดคล้องกับแนวคิด AWS Well-Architected Pillars: Operational Excellence & Performance Efficiency
- ระบบต้องสามารถเก็บคะแนน feedback และสรุปข้อมูลการเข้าเรียนรายสัปดาห์ได้
- ทำให้ Dashboard มีรายชื่อเพิ่มขึ้นแบบ Real-Time

A – Action

- พัฒนา Lambda Function (saveFeedbackFunction) สำหรับบันทึกคะแนนความเข้าใจ (rating 1–5) และข้อความแสดงความคิดเห็น โดยเชื่อมต่อกับ DynamoDB เพื่อเก็บข้อมูลแบบ Serverless ช่วยเพิ่ม Operational Efficiency
- ปรับปรุง getDashboardFunction ให้สามารถรวมข้อมูลการเข้าเรียนรายสัปดาห์ และแปลงเป็นไฟล์ CSV ให้ดาวน์โหลดได้
- ออกแบบหน้า Dashboard ใหม่ให้มีส่วนสรุปเปอร์เซ็นต์การเข้าเรียนต่อสัปดาห์ และปุ่ม “Download CSV” สำหรับอาจารย์

R – Result

- ระบบสามารถรับ feedback จากนักศึกษาได้จริง และเก็บไว้ใน DynamoDB
- Dashboard แสดงข้อมูลสรุปการเข้าเรียนรายสัปดาห์ และมีปุ่ม Download CSV ที่อาจารย์สามารถกดดาวน์โหลดข้อมูลทั้งหมดได้