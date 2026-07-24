# WeekKitchen

[English](README.md)

WeekKitchen คือ Prototype เว็บแอป mobile-first สำหรับวางแผนเมนูทั้งสัปดาห์ของครัวไทย ผู้ใช้วางแผนมื้อกลางวันและมื้อเย็น เลือกเมนูจาก catalog ตัวอย่าง แล้วระบบรวมวัตถุดิบทั้งหมดเป็น shopping list แยกหมวดพร้อมงบประมาณโดยประมาณ

> Internal idea key: Weekly Menu ชื่อผลิตภัณฑ์ที่ใช้เผยแพร่คือ WeekKitchen

## สิ่งที่ใช้งานได้ใน Prototype

- Home summary ของสัปดาห์ตัวอย่าง แสดงจำนวนมื้อที่วางแผน งบประมาณโดยประมาณ เมนูวันนี้ คำเตือนเมนูซ้ำ และการ์ดเชื่อม LINE
- ปฏิทินเมนูรายสัปดาห์ พร้อมช่องมื้อกลางวันและมื้อเย็น
- หน้าจอเลือกเมนู พร้อม filter ตามหมวด search ป้ายราคา เวลาในการทำ และป้ายเมนูที่ใช้แล้ว
- ปุ่มสุ่มเมนูเพื่อเติมช่องว่างจาก catalog ตัวอย่าง
- Shopping list ที่รวมวัตถุดิบจากทุกเมนู แยกหมวด แสดงปริมาณ ราคาโดยประมาณ จำนวนเมนูที่ใช้วัตถุดิบนั้น สถานะเช็กของ และความคืบหน้า
- Prop household size สำหรับปรับปริมาณวัตถุดิบและงบจากฐานสี่คน
- Prop plan mode สำหรับวางแผนทั้งมื้อกลางวันและมื้อเย็น หรือมื้อเย็นอย่างเดียว
- สลับภาษาไทยและอังกฤษ พร้อมบันทึกใน `localStorage`
- Mock LINE connection ที่จำลอง timeout error และ retry path
- Mock export ที่แสดง toast แต่ยังไม่สร้างไฟล์ดาวน์โหลดจริง
- ดีไซน์หลักและทิศทาง Ember อีกหนึ่งแบบ

## Data Model

แอปใช้ dish catalog, ingredient list, ราคาประเมิน และแผนรายสัปดาห์ตัวอย่างที่ฝังอยู่ในไฟล์ สถานะแผน ภาษา และรายการที่เช็กแล้วถูกบันทึกใน `localStorage` key `wk_state`

## Screenshots

![WeekKitchen design overview](screenshots/week-kitchen-design-overview-th.png)

| Home | Shopping list | Directions |
| --- | --- | --- |
| ![WeekKitchen home](screenshots/week-kitchen-home-th.png) | ![WeekKitchen shopping list](screenshots/week-kitchen-shopping-th.png) | ![WeekKitchen design directions](screenshots/week-kitchen-design-directions-th.png) |

## ไฟล์ในโปรเจกต์

- `WeekKitchen.dc.html` คือ Prototype ที่ใช้งานได้
- `WeekKitchen Ember.dc.html` คือ visual direction อีกแบบที่ใช้ flow หลักเดียวกัน
- `WeekKitchen Overview.dc.html` คือภาพรวมหลายหน้าจอ
- `WeekKitchen Directions.dc.html` คือไฟล์เปรียบเทียบทิศทางดีไซน์
- `support.js` คือ runtime ของ Design Component
- `screenshots/` เก็บภาพประกอบเอกสารโดยใช้ชื่อไฟล์ขึ้นต้นด้วย app name

## วิธีรัน

เปิด `WeekKitchen.dc.html` ในเบราว์เซอร์สมัยใหม่ได้ทันที ไม่ต้อง build

## Handoff Notes

- เปลี่ยน dish catalog และราคาตัวอย่างเป็น recipe และ market data จริงหากต้องการความแม่นยำระดับ production
- เปลี่ยน LINE flow แบบ mock เป็นการเชื่อม LINE Messaging API จริง
- เปลี่ยน export toast เป็นการ share, copy หรือดาวน์โหลด shopping list จริง
- เพิ่ม manifest และ service worker หากต้องการทำเป็น PWA ที่ติดตั้งได้

## ข้อจำกัด

- เมนู วัตถุดิบ ราคา และสัปดาห์ที่ seed มาเป็น sample data
- งบประมาณเป็นการประเมิน ไม่ใช่ราคาสด
- LINE connection เป็น flow จำลอง timeout
- Export เป็น mock แบบ toast เท่านั้น
