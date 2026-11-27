# คู่มือติดตั้ง HR Platform

มีสองทาง: Docker (แนะนำ) และติดตั้งเองบนเครื่อง

---

## 1. ติดตั้งด้วย Docker (แนะนำ)

ต้องมี Docker Engine 20+ และ Docker Compose v2

```bash
# 1) เตรียมค่า environment
cp .env.example .env

# 2) แก้ค่าใน .env อย่างน้อยสองตัว
#    POSTGRES_PASSWORD  = รหัสฐานข้อมูลที่ต้องการ
#    JWT_SECRET         = สร้างด้วย: openssl rand -base64 32

# 3) build และเริ่มทั้งระบบ (postgres + api + web)
docker compose up -d --build

# 4) เปิดใช้งาน
#    เว็บ:     http://localhost:8080
#    API:      http://localhost:5001/health
```

เปิด `http://localhost:8080/setup` ครั้งแรกเพื่อสร้างผู้ดูแลระบบ (ยังไม่มีบัญชีในฐานข้อมูล)

1. สร้างผู้ดูแลระบบคนแรก (อีเมล + รหัสผ่าน)
2. กรอกข้อมูลบริษัท + ที่ตั้งสำนักงาน
3. ตั้งแผนก/ตำแหน่ง, ประเภทการลา, วันหยุด, ค่าเงินเดือน
4. กดเสร็จสิ้น → เข้าหน้า Dashboard และใช้งานได้ทันที

ไม่ต้องรัน seed และไม่ต้องแก้ฐานข้อมูลด้วยมือ

ถ้าต้องการข้อมูลตัวอย่างสำหรับเดโม (บริษัทสมมติ 17 พนักงาน):

```bash
docker compose exec api npm run seed
```

> seed จะล้างข้อมูลเดิมและสร้างบริษัทตัวอย่างทับ — ใช้เฉพาะเครื่องเดโมเท่านั้น

พอร์ตเปลี่ยนได้ใน `.env` (`API_PORT`, `WEB_PORT`, `DB_PORT`)

---

## 2. ติดตั้งเอง (ไม่ใช้ Docker)

ต้องมี Node.js 20+, PostgreSQL 16+

```bash
# ฐานข้อมูล
createdb hr_platform

# backend
cd hrplatformbackend
npm install
cp .env.example .env        # ตั้ง DATABASE_URL, JWT_SECRET, CORS_ORIGIN
npx prisma migrate deploy
npx prisma generate
npm run seed                # ไม่ใส่ก็ได้ ถ้าจะสร้างข้อมูลเอง
npm run build
npm start                   # http://localhost:5001

# เว็บ
cd ../people-harmony
npm install
echo "VITE_API_BASE_URL=http://localhost:5001/api" > .env
npm run build
npm run preview -- --port 8080
# หรือรัน dev: npm run dev

# มือถือ
cd ../hrmobile
npm install
# ตั้ง backend URL ใน .env: EXPO_PUBLIC_API_URL=http://<IP-เครื่อง>:5001/api
npx expo start
```

---

## 3. หลังติดตั้ง ต้องตั้งค่าอะไรบ้าง

ทำตามลำดับนี้ในเว็บ (เมนู System Administration / Time & Attendance)

1. **ข้อมูลบริษัท** — ชื่อ, ที่อยู่, เลขผู้เสียภาษี (ใช้บนสลิป)
2. **พิกัดสำนักงาน** — ละติจูด/ลองจิจูด + รัศมี (ใช้ตรวจการลงเวลา)
3. **แผนก / ตำแหน่ง** — อย่างน้อยหนึ่งแผนกก่อนเพิ่มพนักงาน
4. **ประเภทการลา** — โควตาต่อปี, ลาจ่าย/ไม่จ่าย (ตัวไม่จ่ายจะถูกหักเงินเดือน)
5. **กะทำงาน / เวลาทำงาน** — เวลาเข้า-ออก, ผ่อนผันสาย
6. **วันหยุดบริษัท** — ใช้คำนวณ OT วันหยุด
7. **ตั้งค่าเงินเดือน** — เมนู Payroll → ตั้งค่า (อัตรา SSO, OT, วันทำงาน, ค่าลดหย่อน)
8. **เพิ่มพนักงาน** — ผ่าน invite หรือ import Excel
9. **ทดลองคำนวณเงินเดือน** 1 งวด แล้วตรวจยอดกับบัญชีก่อนใช้จริง

---

## 4. สำรองข้อมูล

```bash
# ฐานข้อมูล
docker compose exec db pg_dump -U hr hr_platform > backup-$(date +%F).sql

# ไฟล์อัปโหลด (สลิป/เอกสาร)
docker run --rm -v hr-platform_uploads:/data -v %cd%:/backup alpine \
  tar czf /backup/uploads-$(date +%F).tar.gz -C /data .
```

กู้คืน: `psql` ไฟล์ .sql เข้า database ใหม่ แล้วแตกไฟล์ uploads กลับเข้า volume

## 5. อัปเดตเวอร์ชัน

```bash
git pull
docker compose build
docker compose up -d
# migration จะรันอัตโนมัติตอน container start
```

ควร backup ก่อนอัปเดตทุกครั้ง

---

## 6. แก้ปัญหา

| อาการ | สาเหตุ / วิธีแก้ |
|---|---|
| `JWT_SECRET is required` | ยังไม่ได้ตั้งใน `.env` |
| เว็บโหลดได้แต่ API 401 | token หมดอายุ — ระบบต่ออายุเอง ถ้ายังไม่หายให้ logout/login |
| สลิป PDF ภาษาไทยเป็นสี่เหลี่ยม | ฟอนต์ `src/assets/fonts` ไม่ถูก copy ไป `dist/assets` |
| `P1001 can't reach database` | container `db` ยังไม่พร้อม หรือ DATABASE_URL ผิด |
| รูป/ไฟล์อัปโหลด 404 | volume `uploads` ไม่ได้ผูก หรือ nginx ไม่ได้ proxy `/uploads` |
