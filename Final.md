#  สรุป Architecture ฟังก์ชันและขั้นตอนการทำงาน ของระบบ พร้อมไดอะแกรม
<img width="625" height="436" alt="image" src="https://github.com/user-attachments/assets/2eda57fd-d6c2-4b41-ad7a-a92b407c73e5" />

### ระบบประกอบด้วย 3 ส่วนหลัก:

(1) Frontend (HTML/JS Static Web App)
* หน้านักศึกษา,หน้าอาจารย์ สื่อสารกับ Backend ผ่าน REST API
* ใช้ Cognito ในการยืนยันตัวตนและตรวจสอบ role

(2) Backend – Serverless on AWS

### Amazon Cognito
* จัดการ Authentication (login)
* จัดการ Role-based access (Students / Teachers groups)

### API Gateway
* ทำหน้าที่เป็น REST API endpoint
* ตรวจสอบ Token (JWT) → ส่งข้อมูล claims เข้าสู่ Lambda

### AWS Lambda Functions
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

### DynamoDB
* Table: Attendance → เก็บข้อมูลเช็คชื่อ
* Table: ClassSessions → คาบเรียน
* Table: Courses → เก็บชื่อวิชา

### Amazon S3
* เก็บรูปภาพที่นักศึกษา upload

### Core Functionalities of the System

### Student

* Login ผ่าน Cognito
* ระบบ redirect อัตโนมัติไปหน้า student
* หน้า Check-in:
* สามารถให้คะแนนความเข้าใจ (1–5) + comment
* ถ่าย/อัปโหลดรูป
* บันทึกรูป → S3
* บันทึกข้อมูล (checkingtime, userId, courseid, rating, comment) → DynamoDB

### Teacher

* Dashboard รายวิชาที่สอน
* ดูข้อมูลผู้เช็คชื่อ :
* รูป, เวลา, รายชื่อ, คะเเนนความเข้าใจ, comment, ลบข้อมูล 

### Analytics:

* เปอร์เซ็นต์ผู้เข้าเรียนรายสัปดาห์
* เปอร์เซ็นต์รวมรายวิชา
* Download CSV (ทุกคาบ)
* ดู rating จากนักศึกษา

# Well Architected Framework

## Operational Excellence (การดำเนินงานมีประสิทธิภาพ)
หลักฐานในระบบ:

* ใช้ Serverless 100% AWS Lambda + API Gateway ทำให้ deployment ง่ายมาก (push code → deploy)
* ระบบรองรับการเก็บ log ผ่าน CloudWatch Logs ในการติดตามและดีบัก (Debug) ปัญหาที่ซับซ้อน
* แยก Lambda ชัดเจนตามหน้าที่ เช่น
* getMeFunction
* recordAttendance
* getStudentStats
* exportCSVFunction

ประโยชน์:

* แก้ปัญหาเฉพาะจุดได้ง่าย (function isolation)
* ลด downtime เพราะไม่มี server
* เวอร์ชันโค้ดถูกจัดเก็บใน GitHub อย่างเป็นระบบและตรวจสอบย้อนหลังได้

## Security (ความปลอดภัยของข้อมูล)

หลักฐานในระบบ:

* ใช้ Amazon Cognito สำหรับ Authentication + Authorization
* แยก Role ชัดเจน:
* Students → เช็คชื่อ
* Teachers → ดู Dashboard / Export CSV
* API Gateway Authorizer: ทุก Endpoint ที่มีความสำคัญ ถูกตั้งค่าให้บังคับว่าผู้ใช้ต้องส่ง id_token ที่ถูกต้องมาใน Header เสมอ
* การเข้าถึง Lambda ทุกรายการต้องมี ID Token แบบ Bearer
* S3 ใช้โฟลเดอร์แบบ studentId/* ลดการรั่วไหลของไฟล์
* DynamoDB ไม่มีข้อมูล PII ที่ไวต่อความเสี่ยง (เช่น เบอร์โทร / ที่อยู่)

ประโยชน์:

* ลดความเสี่ยงจากการโจมตี SQL Injection เพราะเป็น NoSQL
* จำกัดสิทธิ์ตาม principle of least privilege
* ผู้ใช้ทุกคนต้อง Auth ผ่าน Cognito เสมอ
* ป้องกันการเข้าถึงข้อมูลโดยไม่ได้รับอนุญาตอย่างสมบูรณ์

## Reliability (ความเสถียร)

หลักฐานในระบบ:

* API Gateway รองรับ auto-scaling ตามปริมาณ request
* DynamoDB ไม่ต้องดูแล server ไม่มี downtime จาก maintenance
* DynamoDB: เราออกแบบ Primary Key ของตาราง Attendance ให้เป็น Composite Key (sessionId + userId) เพื่อป้องกันการเขียนข้อมูลทับกัน (Data Overwriting) เมื่อนักศึกษาเช็คชื่อ     พร้อมกัน
* Lambda รองรับ execution concurrency โดยอัตโนมัติ
* การออกแบบ table:

1. Attendance ใช้ (sessionId, userId) → ไม่ชนกัน
1. Enrollments ใช้ (courseId, userId) → ค้นหาได้เร็วมาก
1. Dashboard query เฉพาะ courseId ลด scan overload

ประโยชน์:

* ระบบไม่ล่มแม้มีนักศึกษาจำนวนมากเช็คชื่อพร้อมกัน
* ไม่ต้องทำ Load Balancer หรือ HA เอง
* ข้อมูลการเช็คชื่อของนักศึกษาทุกคนจะถูกบันทึกอย่างถูกต้อง ไม่มีการทับซ้อนหรือสูญหาย

## Performance Efficiency (ประสิทธิภาพการประมวลผล)

หลักฐานในระบบ:

* ใช้ DynamoDB เป็นฐานข้อมูลหลัก ซึ่งให้ประสิทธิภาพในการอ่าน/เขียนข้อมูลที่รวดเร็วมาก (Low-latency)
* การใช้ GSI (Global Secondary Index): เราสร้าง GSI บนตาราง เพื่อให้ Lambda getStudentStats สามารถ Query ข้อมูลสถิติได้อย่างรวดเร็ว แทนการใช้ Scan ที่ช้าและเปลืองทรัพยากร
* Backend for Frontend : Logic การคำนวณที่ซับซ้อน (เช่น การนับ %, การจัดกลุ่มตามคาบเรียน) ถูกย้ายไปทำใน Lambda ทั้งหมด ทำให้ Frontend (stats.js) ทำหน้าที่แค่ "แสดงผล" เท่านั้น
* ระบบ Export CSV ทำงานแบบ on-demand เพื่อไม่กินทรัพยากร

ประโยชน์:

* Query เร็วมากแม้ข้อมูลจำนวนมาก
* หน้า Dashboard สถิติโหลดเร็ว แม้ว่าจะมีข้อมูลการเช็คชื่อหลายพันรายการ
* ภาระงานส่วนใหญ่ไปอยู่ใน Lambda ไม่ได้ดึงมาประมวลผลบน client

## Cost Optimization (ลดค่าใช้จ่าย)

หลักฐานในระบบ:

* 100% Serverless → จ่ายเท่าที่ใช้ (Pay-per-use)
* DynamoDB ใช้ on-demand capacity (เหมาะกับระบบที่ traffic ไม่แน่นอน)
* รูปภาพนักเรียนเก็บบน S3 ซึ่งมีราคาถูกกว่า RDS หลายเท่า

ประโยชน์:

* เหมาะกับระบบสาขา CS ที่ไม่ได้มี traffic ตลอดทั้งปี
* ไม่ต้องเช่า EC2 หรือฐานข้อมูลราคาแพง

## Sustainability (ความยั่งยืนด้านพลังงาน)

หลักฐานในระบบ:

* Lambda + DynamoDB + S3 → ไม่มี server วิ่งค้าง (Zero idle resources)
* Static Web Hosting → ไม่มีการ render ฝั่ง server
* Query เฉพาะข้อมูลที่จำเป็น ลด compute load
* Export CSV แบบ on-demand ไม่สร้าง batch job ไม่สิ้นเปลืองพลังงาน

ประโยชน์:

* ลด energy footprint แบบชัดเจน
* Serverless architecture คือโมเดลที่ประหยัดพลังงานที่สุดของ AWS

# ภาพแสดงผลรวมในการทํางานจาก Github Repo Project

<img width="625" height="600" alt="image" src="https://github.com/user-attachments/assets/d2bd60cb-05e5-49f1-877a-4e04b2f684dd" />

<img width="625" height="603" alt="image" src="https://github.com/user-attachments/assets/c51ee09e-eac6-49af-abf6-89b377ae4934" />

# Lessons Learned

## Technical Lessons

* เข้าใจการทำ Serverless Architecture จริง ผ่านการใช้ Cognito, API Gateway, Lambda, S3, DynamoDB ทำให้รู้วิธีออกแบบระบบที่ไม่ต้องดูแลเซิร์ฟเวอร์และสเกลอัตโนมัติ
* เข้าใจ Authentication Flow ของ Cognito เช่นการจัดการ token ใน URL, การตรวจสอบ group, การส่ง Authorization header ซึ่งช่วยแก้ปัญหา CORS และ token expired ได้
* เรียนรู้การเชื่อมต่อระหว่าง Frontend → API → Lambda → DynamoDB อย่างเป็นระบบ ทำให้มองเห็นภาพครบลูปตั้งแต่ผู้ใช้ submit รูปจนถึงบันทึกลงฐานข้อมูลพร้อมแสดงใน Dashboard
* ได้ฝึกออกแบบข้อมูลบน DynamoDB แบบ NoSQL เช่นการใช้ composite key, scan/filter และการทำข้อมูล summary สำหรับ Dashboard
* เรียนรู้การทำ Feature จริงบนระบบ Cloud เช่นการอัปโหลดรูป base64 ไป S3, การสรุปเปอร์เซ็นต์การเข้าเรียน, การ export CSV ซึ่งเป็นทักษะที่ใช้จริงในงานสาย Cloud/Full-stack

## Teamwork Lessons

* การแบ่งงานตามฟีเจอร์ช่วยแก้ปัญหาซ้ำซ้อน เช่นแบ่งเป็น Login/auth, Check-in flow, Dashboard, AWS backend
* การใช้ GitHub Issues และ Project Board ช่วยติดตามงานได้ดีมาก ทุกคนรู้ว่ากำลังทำอะไรอยู่และต้องทำต่ออะไร
* การสื่อสารและแก้ปัญหาร่วมกันสำคัญมาก โดยเฉพาะปัญหาซับซ้อน เช่น CORS, callback URL, IAM ทำให้เรียนรู้วิธี debug ทีละชั้น
* Feedback จากอาจารย์ช่วยพัฒนาระบบให้สมบูรณ์ขึ้น เช่นการเพิ่ม rating, การคิดเปอร์เซ็นต์การเข้าเรียน, การดาวน์โหลด CSV
* ได้ฝึกทำงานแบบทีมจริงในสภาพแวดล้อม Production-level โดยเรียนรู้การ review โค้ด แบ่งงาน และช่วยกันแก้ปัญหาแบบเป็นระบบ

# Impact & Next Steps

## Impact

1. ต่ออาจารย์

**ตรวจสอบรายชื่อผู้เข้าชั้นเรียนได้แบบ Real-time**
**เห็นข้อมูลยืนยันตัวตนชัดเจนผ่านรูปภาพ → ลดการปลอมเช็คชื่อ**
**Dashboard รวบรวมข้อมูลครบ เช่น รายชื่อ, รูป, เวลาเช็ค**
**ดาวน์โหลดข้อมูลเป็น CSV ได้ทันที ช่วยลดงานเอกสารมาก**

2. ต่อนักศึกษา

* เช็คชื่อสะดวกขึ้นด้วยมือถือ ไม่ต้องเซ็นกระดาษ
* ส่ง Rating ความเข้าใจในคาบได้ ช่วยให้ feedback ถึงอาจารย์เร็วขึ้น
* ลดปัญหาลืมเช็คชื่อหรือเช็คชื่อไม่ทัน

3. ต่อระบบรายวิชา/คณะ

* ได้ข้อมูล เปอร์เซ็นต์การเข้าเรียน, แนวโน้มการมาเรียน, พฤติกรรมรายสัปดาห์
* ข้อมูลพร้อมนำไปใช้วิเคราะห์ความเสี่ยงต่อการ drop หรือการขาดเรียนเรื้อรัง
* เหมาะเป็นต้นแบบสำหรับระบบเช็คชื่อบน Cloud ของมหาวิทยาลัย

4. ด้านเทคโนโลยีและการเรียนรู้

* ทีมได้พัฒนาทักษะ Cloud เต็มรูปแบบ (Cognito, Lambda, API Gateway, DynamoDB)
* ระบบใช้ Serverless ทำให้ต้นทุนต่ำและยั่งยืน (Sustainability)
* เป็นระบบจริงที่สามารถใช้งานในคาบเรียนจริงได้ ไม่ใช่ Mock-up

## Next Steps

1. เพิ่ม GPS Validation

เช็คตำแหน่งปัจจุบันว่าผู้ใช้อยู่ในมหาวิทยาลัยจริงก่อนอนุญาตเช็คชื่อ → เพิ่มความน่าเชื่อถือของระบบ

2. ระบบแจ้งเตือนอัตโนมัติ (Notifications)

* แจ้งเตือนผ่าน LINE Notify / SNS เช่น
* คาบเรียนกำลังเริ่ม
* เช็คชื่อใกล้ปิด
* ขาดเรียนหลายครั้งติดกัน

3. Integration กับระบบทะเบียน มธ. (Student/ Course API)

* ดึงข้อมูล
* รายวิชา
* นักศึกษาที่ลงทะเบียน
* ตารางเรียน
* อัตโนมัติ ไม่ต้องกรอกเอง ลดความผิดพลาดของข้อมูล

4. Dashboard สำหรับผู้ดูแลระบบระดับคณะ/สำนักทะเบียน

* สรุปการเข้าเรียนของทุกวิชา
* วิเคราะห์แนวโน้มการมาเรียนระดับคณะ
* จัดอันดับวิชาที่มีการเข้าเรียนต่ำ

5. ปรับ UI/UX ให้ดีขึ้นสำหรับ Mobile-first

* ทำ Responsive แท้
* ปุ่มใหญ่ขึ้น
* Dark mode
* Loading state + error state ที่ชัดเจนขึ้น

6. Analytics ขั้นสูง

* สร้าง Insight เช่น
* นักศึกษาที่มีความเสี่ยงไม่ผ่านรายวิชา
* ความสัมพันธ์ระหว่างคะแนน Rating กับการเข้าเรียน
* พฤติกรรมการมาเรียนในแต่ละสัปดาห์
