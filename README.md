# สถิติรถอ้อยเข้าโรงงาน (PWA) — TIS Cane Intake Monitor

## ติดตั้งใช้งาน
1. ใน Apps Script ให้ doGet อนุญาตให้ฝังใน iframe แล้ว Deploy เวอร์ชันใหม่
   `return HtmlService.createHtmlOutputFromFile('Index').setTitle('TIS Cane Intake Monitor')
     .addMetaTag('viewport','width=device-width, initial-scale=1')
     .setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL);`
2. สร้าง GitHub repository ใหม่ อัปโหลดไฟล์ทั้งหมดไว้ที่ root
3. Settings → Pages → main / (root) แล้วเปิดลิงก์ https ที่ได้

เปลี่ยนลิงก์: แก้ URL ใน index.html (2 จุด: iframe และ noscript)
อัปเดต: เปลี่ยนเลข tiscane-v1 ใน sw.js

## ข้อจำกัด
- ปุ่มย้อนกลับ: กันได้หลังผู้ใช้แตะจอแล้ว เบราว์เซอร์บางรุ่น (โดยเฉพาะท่าปัดของ iOS หรือกดย้อนรัว ๆ) อาจยังออกได้
- หน้าตาภายในกรอบมาจาก Apps Script ถ้าตารางหรือกราฟล้นจอมือถือ ต้องแก้ที่ Index.html ฝั่ง Apps Script
