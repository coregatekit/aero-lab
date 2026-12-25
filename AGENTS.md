# Aero Lab
เว็บสอนการทำงานของเครื่องบินด้วย simulation 3D

## กติกา
- อ่าน docs/SPEC.md ก่อนเริ่มงาน สูตรต้องมาจากไฟล์นี้ ห้ามคิดเอง
- src/sim เป็น pure function ห้าม import React หรือ Three.js และต้องมี test
- ใช้หน่วย SI ภายในทั้งหมด แปลงหน่วยเฉพาะตอนแสดงผล
- ฝังฉาก 3D ในบทเรียนด้วย client:only="react"
- ห้าม setState ใน useFrame ให้แก้ค่าผ่าน ref
- ใช้ pnpm, R3F v9, TypeScript 6 ห้ามอัป major version เอง
- ทำทีละ milestone ห้ามทำเกินที่สั่ง

## งานเสร็จเมื่อ
pnpm lint && pnpm check && pnpm test && pnpm build ผ่านทั้งหมด

