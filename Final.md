#  สรุป Architecture ฟังก์ชันและขั้นตอนการทำงาน ของระบบ พร้อมไดอะแกรม
<img width="625" height="436" alt="image" src="https://github.com/user-attachments/assets/2eda57fd-d6c2-4b41-ad7a-a92b407c73e5" />

### ระบบประกอบด้วย 3 ส่วนหลัก:

(1) Frontend (HTML/JS Static Web App)
* หน้านักศึกษา,หน้าอาจารย์ สื่อสารกับ Backend ผ่าน REST API
* ใช้ Cognito ในการยืนยันตัวตนและตรวจสอบ role

(2) Backend – Serverless on AWS

Amazon Cognito
* จัดการ Authentication (login)
* จัดการ Role-based access (Students / Teachers groups)

API Gateway
* ทำหน้าที่เป็น REST API endpoint
* ตรวจสอบ Token (JWT) → ส่งข้อมูล claims เข้าสู่ Lambda

AWS Lambda Functions
1. ระบบล็อกอิน (Authentication)
* getMeFunction: ตรวจสอบ role จาก token
2. ระบบอาจารย์ (Lecturer System)
* startClassSession: ทำงานเมื่ออาจารย์กด "เริ่มสอน" สร้างคาบให้นักเรียนเช็คชื่อ
* endClassSession: ทำงานเมื่ออาจารย์กด "ปิดคาบเรียน" จะปิดการเข็คชื่อของนักเรียน
3. ระบบนักศึกษา (Student System)
* getActiveSession: เพื่อค้นหาว่ามีคาบเรียนไหนที่ status เป็น ACTIVE หรือไม่ ถ้ามี ก็จะส่ง sessionId กลับไปให้ปุ่ม "Check" ทำงาน
* recordAttendance: ทำงานเมื่อนักศึกษากด "ยืนยัน" การเช็คชื่อโดยจะบันทึกข้อมูลการเช็คชื่อ ลงในตาราง Attendance และสร้าง S3 Pre-signed URL สำหรับให้หน้าเว็บอัปโหลดไฟล์รูปภาพตามไป
4. ระบบรายงานและสถิติ (Dashboard & Stats)
* getAttendance: ดึงข้อมูล 2 ชุดหลัก: 1) "บัญชีรายชื่อเต็ม" (Full Roster) จาก Cognito Group 'Students' และ 2) "ข้อมูลการเช็คชื่อจริง" จากตาราง Attendance ของคาบเรียนนั้นๆ เพื่อนำมาเปรียบเทียบและแสดงผล (เข้าเรียน/ขาดเรียน)
* getStudentStats: ดึงข้อมูลสถิติเชิงลึกของนักศึกษา 1 คนใน 1 วิชา โดยจะดึง "คาบเรียนทั้งหมด" (จาก ClassSessions) และ "ประวัติการเช็คชื่อทั้งหมด" (จาก Attendance) ของนักศึกษาคนนั้นมาคำนวณ % การเข้าเรียน และสร้างตารางประวัติรายคาบ
* deleteAttendance: ลบข้อมูลการเช็คชื่อของนักศึกษา 1 รายการ ออกจากทั้งตาราง Attendance และลบไฟล์รูปภาพออกจาก S3
* exportAttendanceCSV: สร้างไฟล์ CSV สรุปสถานะการเข้าเรียน (เข้า/ขาด) ของนักศึกษาทุกคนใน "ทุกตาบเรียน" ที่ระบุ


(3) Storage Layer

DynamoDB
* Table: Attendance → เก็บข้อมูลเช็คชื่อ
* Table: ClassSessions → คาบเรียน
* Table: Courses → เก็บชื่อวิชา

Amazon S3
* เก็บรูปภาพที่นักศึกษา upload

### Core Functionalities of the System

Student

Login ผ่าน Cognito

ระบบ redirect อัตโนมัติไปหน้า student

หน้า Check-in:
สามารถให้คะแนนความเข้าใจ (1–5) + comment

ถ่าย/อัปโหลดรูป

บันทึกรูป → S3

บันทึกข้อมูล (checkingtime, userId, courseid, rating, comment) → DynamoDB

Teacher

Dashboard รายวิชาที่สอน

ดูข้อมูลผู้เช็คชื่อ :

รูป, เวลา, รายชื่อ, คะเเนนความเข้าใจ, comment, ลบข้อมูล 

Analytics:

เปอร์เซ็นต์ผู้เข้าเรียนรายสัปดาห์

เปอร์เซ็นต์รวมรายวิชา

Download CSV (ทุกคาบ)

ดู rating จากนักศึกษา