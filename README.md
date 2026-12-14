<img width="1920" height="1080" alt="Screenshot 2026-12-14 210502" src="https://github.com/user-attachments/assets/0eb14d34-ca27-4507-b6d2-b3e339a35af6" />
<img width="1920" height="1080" alt="Screenshot 2026-12-14 210453" src="https://github.com/user-attachments/assets/0b077100-e5a5-4d19-8c71-262291044491" />
# แบบฝึกหัด: การประมวลผลพร้อมกันในโปรแกรมเครือข่าย (Concurrent Network Programming)

รายวิชา: [ใส่ชื่อรายวิชา เช่น การโปรแกรมเครือข่ายคอมพิวเตอร์]
เสนอ: [ใส่ชื่ออาจารย์ผู้สอน]
จัดทำโดย: [ชื่อ-นามสกุล ของคุณ] รหัสนักศึกษา [รหัสของคุณ]

---

## 📌 สรุปแบบฝึกหัด
Repository นี้จัดทำขึ้นเพื่อส่งแบบฝึกหัดเรื่อง Concurrency ในเครือข่ายคอมพิวเตอร์ ประกอบไปด้วย 2 ส่วนหลักคือ:
1. **Multithreading** - การดาวน์โหลดข้อมูลพร้อมกันด้วยการแบ่ง Thread
2. **Asynchronous Programming** - การใช้ `asyncio` และ `aiohttp` เพื่อดึงข้อมูลแบบไม่บล็อกการทำงาน (Non-blocking I/O)

---

## 📁 โครงสร้างโปรเจกต์
- [📂 Multithreading](./Multithreading) : บรรจุไฟล์ซอร์สโค้ดและรูปภาพของแบบฝึกหัดที่ 1
- [📂 Asynchronous](./Asynchronous) : บรรจุไฟล์ซอร์สโค้ดและรูปภาพของแบบฝึกหัดที่ 2

---

## ⚙️ วิธีการทดสอบและรันโปรแกรม

### 1. การติดตั้งไลบรารีที่จำเป็น
```bash
# ติดตั้งสำหรับการทดสอบ Multithreading
pip install requests

# ติดตั้งสำหรับการทดสอบ Asynchronous
pip install aiohttp
