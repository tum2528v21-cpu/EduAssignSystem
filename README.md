# ระบบเช็คชื่อนักเรียนด้วย QR Code V.2

แอปพลิเคชันเว็บระดับมืออาชีพสำหรับติดตามการเข้าเรียนของนักเรียนผ่าน QR Code พร้อมแดชบอร์ดจัดการข้อมูลและระะบบแจ้งเตือนผ่าน Telegram

## ฟีเจอร์หลัก
- **QR Scanner:** สแกนชื่อเข้าเรียนผ่านกล้องมือถือ/แท็บเล็ต
- **Teacher Dashboard:** จัดการรายชื่อนักเรียน ห้องเรียน และดูสถิติการมาเรียน
- **Real-time Data:** ใช้ Firebase Firestore ในการเก็บข้อมูลแบบเรียลไทม์
- **Telegram Notification:** แจ้งเตือนสถานะการเข้าเรียนไปยังกลุ่มหรือผู้เกี่ยวข้อง
- **Authentication:** ระบบล็อกอินปลอดภัยด้วย Google Auth

## เทคโนโลยีที่ใช้
- **Frontend:** React + TypeScript + Tailwind CSS
- **Backend/Database:** Firebase (Firestore & Auth)
- **Icons:** Lucide React
- **Animations:** Framer Motion

## วิธีติดตั้งและรันโปรเจกต์ (Local)
1. Clone repository นี้ลงเครื่อง
2. รันคำสั่ง `npm install` เพื่อติดตั้ง dependencies
3. สร้างไฟล์ `.env.local` และใส่ค่า Firebase Config ของคุณ
4. รันคำสั่ง `npm run dev` เพื่อเริ่มทดสอบในเครื่อง

## การตั้งค่า Firebase
โปรเจกต์นี้ต้องการ Firebase Firestore และ Google Authentication ที่เปิดใช้งานแล้ว
อย่าลืมตั้งค่า **Firestore Rules** ตามไฟล์ `firestore.rules` ในโปรเจกต์นี้เพื่อให้ระบบมีความปลอดภัย
