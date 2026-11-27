# SaaS foundation — design

วันที่: 2026-11-27
สถานะ: ปรับทิศทางเป็น “ขาย source code” (single-tenant) — เฟส 1 (session/audit) และ payroll engine เสร็จแล้ว

## บริบท

โค้ดปัจจุบันคือ HR platform 3 repo (`hrplatformbackend`, `people-harmony`, `hrmobile`) ที่ใช้งานได้แล้ว
แต่ถูกออกแบบมาเพื่อบริษัทเดียว: `Company` เป็นแถวเดียว, ไม่มีแนวคิด tenant, auth เป็น JWT อายุ 30 วัน
ที่ยกเลิกไม่ได้, ไม่มี audit log, และ payroll ถูกถอดออกทั้งที่ตารางยังอยู่

เป้าหมายรอบนี้: **ปรับรากฐานให้พร้อมขายเป็น SaaS** ไม่ใช่เพิ่มฟีเจอร์ธุรกิจ

## เป้าหมาย

- แต่ละบริษัท (tenant) แยกข้อมูลจากกันจริง ไม่ใช่แค่ซ่อนใน UI
- auth ที่ยกเลิก session ได้, token อายุสั้น, มี refresh rotation
- ตรวจย้อนหลังได้ว่าใครแก้อะไร (audit log)
- โครงสร้างโค้ดที่เพิ่มโมดูลใหม่ได้โดยไม่ต้องแก้ไฟล์กลาง
- ผู้ใช้เดิม (เว็บ + มือถือ) ใช้งานต่อได้ระหว่างการย้าย

## ไม่ใช่เป้าหมายรอบนี้

- payroll engine, ภาษี, ประกันสังคม
- approval workflow หลายขั้น
- offline-first
- billing / subscription / หน้า onboarding ลูกค้าใหม่

สี่ข้อบนเป็นเฟสถัดไป ไม่ใช่ส่วนหนึ่งของรากฐาน

## ทิศทางที่เลือก (อัปเดต)

ไม่มีลูกค้ารายแรก และจะ **ขายเป็น source code** ให้บริษัท/agency นำไป deploy เอง
จึงไม่ทำ multi-tenant — แต่ละลูกค้าคือหนึ่งบริษัท หนึ่งฐานข้อมูล

สิ่งที่เปลี่ยนจากแผนเดิม:

- ตัดเฟส tenant/RLS ออก (ลดความซับซ้อนที่ buyer ไม่ได้ใช้)
- เปลี่ยนเฟส 2 เป็น **productization**: ตัวติดตั้ง, หน้าตั้งค่าบริษัท, white-label, เอกสาร, license
- ยังคง session + audit ไว้ เพราะเป็นสิ่งที่ buyer ใช้ตรวจสอบได้จริง

## ทางเลือกสถาปัตยกรรม tenancy (ไม่ใช้แล้ว — เก็บไว้เป็นบันทึก)

### A. Shared DB + `tenant_id` ทุกตาราง (แนะนำ)

ทุกบริษัทอยู่ในฐานข้อมูลเดียว แยกด้วย `tenant_id` และบังคับที่ชั้นข้อมูล (Prisma extension)
บวก Postgres RLS เป็นตาข่ายชั้นสอง

- ข้อดี: onboarding เร็ว, ดูแลฐานข้อมูลชุดเดียว, ทำ dashboard ข้ามลูกค้าและ billing ได้, ต้นทุนต่ำ
- ข้อเสีย: ต้องมีวินัยสูงเรื่อง scope, query ที่ลืม scope = ข้อมูลรั่ว, ต้องมีเทสต์ isolation
- เหมาะกับ: SaaS ราคา SME หลายร้อยบริษัท

### B. แยก schema/ฐานข้อมูลต่อลูกค้า

โค้ดชุดเดียว แต่ Provision DB ใหม่ต่อลูกค้า

- ข้อดี: isolation แข็งแรงที่สุด, ลูกค้า enterprise ยอมรับง่าย, ไม่ต้องแก้ query เดิม
- ข้อเสีย: ดูแล migration หลายร้อย DB, cross-tenant analytics ยาก, ต้นทุน ops สูง, self-serve onboarding ช้า
- เหมาะกับ: ขาย enterprise ไม่กี่ราย ราคาสูง

### C. Rebuild v2 ข้าง ๆ แล้ว cut over

สร้าง monorepo ใหม่ (`apps/api`, `apps/web`, `apps/mobile`, `packages/contracts`) แล้วย้ายทีละโมดูล

- ข้อดี: สะอาดที่สุด, ไม่มีหนี้เก่าติดมา
- ข้อเสีย: ใช้เวลานาน, เสี่ยงสร้างไม่เสร็จ, ต้องดูแลสองระบบระหว่างทาง

**ข้อสรุป:** ใช้ A — refactor in place แต่จัดโครงสร้างใหม่เป็น modular monolith
เพราะระบบเดิมใช้งานได้และมีโมดูลครบ (attendance/leave/OT/document/asset/contract/KPI) การรื้อทิ้งทั้งหมด
ไม่ได้ผลตอบแทนคุ้มกับเวลา

## รากฐานที่ต้องมีก่อน tenancy

งานสี่อย่างนี้ต้องมีไม่ว่าจะเลือกทางไหน จึงเริ่มก่อนได้เลย

1. **Refresh token + revocation** — access token อายุ 15 นาที, refresh 30 วันแบบ rotate, เก็บ hash ใน DB, logout เพิกถอนได้
2. **Audit log** — บันทึก actor, action, entity, entityId, ก่อน/หลัง, ip, ua สำหรับ request ที่เขียนข้อมูล
3. **Validation layer** — zod schema ต่อ endpoint แทนการเช็คมือใน controller
4. **Timezone ต่อบริษัท** — เก็บ UTC แต่ตัดวัน/กะ/OT ด้วย timezone ของ tenant

## โครงสร้างเป้าหมาย (backend)

```
src/
  config/        env ที่ validate แล้ว
  lib/           prisma, errors, tokens, audit, tenant-context
  modules/
    auth/        routes, controller, service, schema
    users/
    attendance/
    leave/
    ...
  middlewares/   auth, tenant, validate, error
  app.ts
```

กฎ: route บาง, controller ไม่แตะ Prisma ตรง ๆ, service ถือ logic, schema ถือ validation

## แผนดำเนินการ

| เฟส | งาน | ผลลัพธ์ |
|---|---|---|
| 1 ✅ | refresh token, audit log | auth ยกเลิกได้, ตรวจย้อนหลังได้ |
| 1.5 ✅ | payroll engine (คำนวณ, อนุมัติ, สลิป PDF, ไฟล์โอน) | ระบบเงินเดือนใช้งานได้จริง |
| 2 ✅ | productization: Docker, setup wizard, วันหยุด, เอกสารติดตั้ง, license | buyer ติดตั้งเองได้ใน 30 นาที |
| 3 ✅ | จัดโครงสร้างโมดูล + เทสต์ (approval engine, payroll, session) | แก้ต่อได้ปลอดภัย |
| 4 | frontend foundation: design system, query layer | UI ใหม่ทั้งชุด |
| 5 | i18n ครบทุกหน้า, offline-first เต็มรูปแบบ, รายงานขั้นสูง | ฟีเจอร์ที่ขายเพิ่มได้ |

## สิ่งที่ทำเสร็จแล้ว (เฟส 1)

- `RefreshToken` + `AuditLog` model พร้อม migration `20261127145710_add_refresh_token_and_audit_log`
- login ตอบ `token` (อายุ 15 นาที) + `refreshToken` (30 วัน) และยังคงชื่อ `token` เดิมให้ client เก่าใช้ได้
- `POST /api/auth/refresh` หมุน token แบบ atomic, ตรวจการนำ token เก่าไปใช้ซ้ำ แล้วเพิกถอนทั้งสาย
- `POST /api/auth/logout` เพิกถอน refresh token ของ session นั้น
- audit log อัตโนมัติทุก request ที่เขียนข้อมูลสำเร็จ + บันทึก `auth.login` / `auth.logout` พร้อม actor
- เว็บและมือถือต่ออายุ token เองแบบ single-flight (กัน refresh ซ้อนจน token ถูกใช้ซ้ำ)
- เทสต์ `session.test.ts` ครอบคลุม rotate, reuse, logout, audit

## สิ่งที่ยังต้องตัดสินใจ

- ขอบเขตการขาย: ขายโค้ดเปล่า / ขายพร้อมติดตั้ง / ขายพร้อมดูแลรายปี (กระทบเอกสารและ license)
- ลูกค้าเป้าหมายขนาดบริษัทเท่าไร (กระทบ pagination, performance budget, และชุดรายงาน)
