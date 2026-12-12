วิธีสร้างไฟล์ APK เพื่อติดตั้งลงมือถือ Android (แอป "เรียนดี")
===========================================================

วิธีที่ 1: สร้างไฟล์ APK อัตโนมัติฟรีบน GitHub (ไม่ต้องลงโปรแกรมในคอม)
1. แตกไฟล์ ZIP นี้ แล้วสร้าง Repository ใหม่บน GitHub (https://github.com/new)
2. อัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้ขึ้นไป (รวมถึงโฟลเดอร์ .github)
3. ไปที่แท็บ "Actions" บน GitHub -> เลือก "Build Android APK" -> กด "Run workflow"
4. รอประมาณ 1-2 นาที เมื่อขึ้นเครื่องหมายถูกสีเขียว ให้ดาวน์โหลดไฟล์ "rean-dee-debug-apk"
5. นำไฟล์ app-debug.apk ไปเปิดในมือถือ Android แล้วกดติดตั้งได้เลย

วิธีที่ 2: สร้างไฟล์ APK ด้วย Android Studio บนคอมพิวเตอร์
1. เปิด Android Studio -> เลือก Open -> เลือกโฟลเดอร์โปรเจกต์นี้
2. รอ Gradle ซิงก์เสร็จ แล้วไปที่เมนู Build -> Build Bundle(s) / APK(s) -> Build APK(s)
3. นำไฟล์ app-debug.apk จากโฟลเดอร์ app/build/outputs/apk/debug/ ไปติดตั้งลงเครื่อง Android
