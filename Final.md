#  สรุป Architecture ฟังก์ชันและขั้นตอนการทำงาน ของระบบ พร้อมไดอะแกรม
<img width="625" height="436" alt="image" src="https://github.com/user-attachments/assets/2eda57fd-d6c2-4b41-ad7a-a92b407c73e5" />

### ระบบประกอบด้วย 3 ส่วนหลัก:

(1) Frontend (HTML/JS Static Web App)
* หน้านักศึกษา,หน้าอาจารย์ สื่อสารกับ Backend ผ่าน REST API
* ใช้ Cognito ในการยืนยันตัวตนและตรวจสอบ role

(2) Backend – Serverless on AWS

### Amazon Cognito
* จัดการ Authentication (login)
* จัดการ Role-based access (student / teacher groups)

### API Gateway
* ทำหน้าที่เป็น REST API endpoint
* ตรวจสอบ Token (JWT) → ส่งข้อมูล claims เข้าสู่ Lambda

### AWS Lambda Functions
* getMeFunction: ตรวจสอบ role จาก token
* saveCheckinFunction: บันทึกข้อมูลเช็คชื่อ + อัปโหลดรูปไป S3
* getDashboardFunction: ดึงข้อมูลผู้เช็คชื่อ + สรุปเปอร์เซ็นต์การเข้าเรียน
* saveFeedbackFunction: นักศึกษาให้คะแนนความเข้าใจ
* exportCSVFunction: สร้างไฟล์ CSV และเก็บลง S3

(3) Storage Layer

### DynamoDB
* Table: Attendance → เก็บข้อมูลเช็คชื่อ
* Table: Users → เก็บข้อมูลนักศึกษา/อาจารย์
* Table: ClassSessions → คาบเรียน
* Table: Feedback → คะแนนความเข้าใจ

### Amazon S3
* เก็บรูปภาพที่นักศึกษา upload
* เก็บไฟล์ CSV ที่อาจารย์ export

### Core Functionalities of the System

#### Student

* Login ผ่าน Cognito

* ระบบ redirect อัตโนมัติไปหน้า student

* หน้า Check-in:

* ถ่าย/อัปโหลดรูป

* บันทึกรูป → S3

* บันทึกข้อมูล (เวลา, email, userId, course, location) → DynamoDB

* สามารถให้คะแนนความเข้าใจ (1–5) + comment

#### Teacher

* Dashboard รายวิชาที่สอน

* ดูข้อมูลผู้เช็คชื่อ (เรียลไทม์):

* รูป, เวลา, รายชื่อ

#### Analytics

* เปอร์เซ็นต์ผู้เข้าเรียนรายสัปดาห์

* เปอร์เซ็นต์รวมรายวิชา

* Download CSV (รายสัปดาห์หรือรายคาบ)

* ดู rating จากนักศึกษา

# Well Architected Framework

# ภาพแสดงผลรวมในการทํางานจาก Github Repo Project

<img width="3000" height="600" alt="image" src="https://github.com/user-attachments/assets/d2bd60cb-05e5-49f1-877a-4e04b2f684dd" />

<img width="3000" height="603" alt="image" src="https://github.com/user-attachments/assets/c51ee09e-eac6-49af-abf6-89b377ae4934" />


# Lessons Learned

# Impact & Next Steps