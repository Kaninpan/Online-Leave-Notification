# 📝 Online-Leave-Notification

![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-10.4.28-003545?style=for-the-badge&logo=mariadb&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=000000)
![phpMyAdmin](https://img.shields.io/badge/phpMyAdmin-5.2.1-6C78AF?style=for-the-badge&logo=phpmyadmin&logoColor=white)
![LINE Notify](https://img.shields.io/badge/LINE%20Notify-00C300?style=for-the-badge&logo=line&logoColor=white)
![Google Fonts](https://img.shields.io/badge/Google%20Fonts-4285F4?style=for-the-badge&logo=googlefonts&logoColor=white)
![Font Awesome](https://img.shields.io/badge/Font%20Awesome-538DD7?style=for-the-badge&logo=fontawesome&logoColor=white)

การแจ้งลางานผ่านเว็บไซต์ออนไลน์

ตอนออกฝึกสหกิจศึกษา ได้ทำ Project การแจ้งลางานผ่านเว็บไซต์ออนไลน์  
โดยพัฒนาในรูปแบบเว็บแอปพลิเคชันด้วยภาษา PHP เชื่อมต่อฐานข้อมูล MySQL และจัดการฐานข้อมูลผ่าน phpMyAdmin ผู้ใช้งานสามารถเข้าสู่ระบบ แจ้งลางาน ตรวจสอบสถานะการลา และให้ฝ่าย HR หรือหัวหน้า HR ตรวจสอบพร้อมอัปเดตสถานะการลาได้

## 🛠️ เทคโนโลยีที่ใช้

- `PHP` สำหรับพัฒนา
- `MySQL / MariaDB` สำหรับจัดเก็บข้อมูลผู้ใช้งานและข้อมูลการลา
- `phpMyAdmin` สำหรับสร้างและจัดการฐานข้อมูลจำลอง
- `HTML` สำหรับโครงสร้างหน้าเว็บ
- `CSS` สำหรับตกแต่งหน้าตาเว็บไซต์
- `JavaScript` สำหรับการสลับแท็บและโต้ตอบหน้าเว็บเบื้องต้น
- `jQuery UI Datepicker` สำหรับช่วยเลือกวันที่ในบางหน้ารายงาน
- `LINE Notify API` สำหรับส่งการแจ้งเตือนเมื่อมีการแจ้งลา
- `Google Fonts` และ `Font Awesome` สำหรับฟอนต์และไอคอนบนหน้าเว็บ

## 🏗️ ความสามารถหลักของระบบ

- ล็อกอินเข้าสู่ระบบด้วยรหัสพนักงานและวันเดือนปีเกิด
- แยกสิทธิ์การใช้งานตามบทบาทผู้ใช้
- กรอกแบบฟอร์มแจ้งลางานผ่านเว็บไซต์
- เลือกประเภทการลา เช่น ลากิจ ลาป่วย และอื่น ๆ
- บันทึกข้อมูลการลาลงฐานข้อมูล
- ส่งแจ้งเตือนไปยัง LINE เมื่อมีการแจ้งลา
- ตรวจสอบประวัติและสถานะการลาย้อนหลังได้
- HR สามารถอนุมัติ ยกเลิก หรือปรับสถานะการลาได้
- Head of HR สามารถกำหนดสิทธิ์ผู้ใช้งานเพิ่มเติมได้
- มีหน้ารายงานและสถิติการลาของพนักงาน

## 👥 ระดับผู้ใช้งานในระบบ

- `User` สำหรับพนักงานทั่วไป ใช้แจ้งลาและตรวจสอบสถานะของตนเอง
- `HR` สำหรับเจ้าหน้าที่ HR ใช้ตรวจสอบและอัปเดตสถานะการลา
- `Head of HR` สำหรับหัวหน้า HR ใช้ตรวจสอบข้อมูลทั้งหมดและจัดการสิทธิ์ผู้ใช้งาน

## 🔑 การทดสอบการเข้าใช้งานระบบ

      ระดับผู้จัดการ HR Manager
      Username : 22222
      Password : 221242

      ระดับพนักงาน HR ทั่วไป
      Username : 11111
      Password : 010143

      ระดับพนักงานทั่วไป
      Username : 00000
      Password : 271043

ฐานข้อมูลชื่อ : leave_memo.sql
