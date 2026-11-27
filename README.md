# HR platform (3 repo) — พร้อมติดตั้งและใช้งาน

| Repo | หน้าที่ | Stack | Port (dev) |
|---|---|---|---|
| `hrplatformbackend` | API กลางที่เว็บและมือถือเรียกใช้ | Express + TypeScript + Prisma/PostgreSQL | 5001 |
| `people-harmony` | เว็บสำหรับ HR/ผู้ดูแลระบบ | Vite + React 18 + shadcn/ui | 5173 |
| `hrmobile` | แอปพนักงาน (iOS/Android/web) | Expo SDK 54 + React Native 0.81 | 8081 |

ดูวิธีติดตั้งแบบละเอียดที่ **[INSTALL.md](./INSTALL.md)** (Docker คำสั่งเดียว หรือติดตั้งเอง)

## ติดตั้งเร็ว (Docker)

```bash
cp .env.example .env      # ตั้ง POSTGRES_PASSWORD และ JWT_SECRET
docker compose up -d --build
docker compose exec api npm run seed
# เว็บ http://localhost:8080 · API http://localhost:5001
```

เข้าครั้งแรก `admin@takohr.com` / `password123` แล้วเปลี่ยนรหัสทันที


ทั้งสามตัวใช้ JWT ชุดเดียวกันจาก backend: เว็บเก็บที่ `localStorage.tako_token`, มือถือเก็บใน Redux store แล้วแนบเป็น `Authorization: Bearer`

## สิ่งที่ตั้งค่าไว้แล้วบนเครื่องนี้

- PostgreSQL 18 (service `postgresql-x64-18`) มี database `hr_platform` (ใช้งานจริง) และ `hr_platform_test` (ให้ jest)
- migrate ครบ 12 ไฟล์ + seed แล้ว — พนักงาน 17 คน, แผนก, กะ, คำขอลา/OT, ข่าว, สินทรัพย์
- `hrplatformbackend/.env` (DATABASE_URL, JWT_SECRET, CORS_ORIGIN) และ `.env.example` สำหรับเครื่องอื่น
- `people-harmony/.env` ชี้ `VITE_API_BASE_URL=http://localhost:5001/api`
- `hrmobile/.env.example` เป็นตัวอย่าง; ค่าเริ่มต้นใน `src/config.ts` เดา host เองได้
- Expo Go 54.0.8 ติดตั้งใน emulator `Medium_Phone_API_37.0` แล้ว

## วิธีรัน

```powershell
# 1) backend  → http://localhost:5001
cd hrplatformbackend
npm run dev

# 2) เว็บ HR  → http://localhost:5173
cd people-harmony
npm run dev

# 3) มือถือ
cd hrmobile
npm start                 # กด a = Android, i = iOS, w = web

# บน emulator ที่เปิดค้างไว้
adb reverse tcp:8081 tcp:8081
adb shell am start -a android.intent.action.VIEW -d "exp://127.0.0.1:8081"
```

ตรวจความพร้อม: `http://localhost:5001/health` และ `/health/detailed`

## บัญชีทดสอบ

รหัสผ่านทุกคนคือ `password123`

| อีเมล | Role |
|---|---|
| `admin@takohr.com` | HR_ADMIN |
| `ceo@takohr.com` | CEO |
| `malee@takohr.com` | MANAGER |
| `pim@takohr.com` | EMPLOYEE (เข้าได้เฉพาะ mobile — เว็บบล็อก role นี้โดยตั้งใจ) |

## ทดสอบ clock-in บน emulator

emulator เครื่องนี้ไม่ส่งพิกัด GPS ให้แอป (netsim ไม่รับ `adb emu geo fix`) จึงใช้พิกัด default ของ emulator แทน:

```powershell
cd hrplatformbackend
npm run office:emulator   # สลับพิกัดบริษัทไป 37.421998, -122.084
# เดโม clock-in เสร็จแล้วกลับมาเป็นกรุงเทพ
npm run office:bangkok
```

บนเครื่องจริงไม่ต้องทำอะไร ใช้พิกัดจริงได้เลย

## สิ่งที่แก้ให้สมบูรณ์รอบนี้

**Backend**
- เพิ่ม `GET/PUT /api/approvals` (inbox รวม Leave/OT/Expense + อนุมัติ/ปฏิเสธ) ให้ตรงกับ `hrmobile/src/api/approval.api.ts`
- `POST /api/leaves` รับคำขอที่ไม่มี `days` (มือถือไม่ได้ส่งมา) แล้วคำนวณจากช่วงวันที่เอง เดิมได้ `NaN` → 500
- `POST /api/ot` คำนวณชั่วโมงจาก start/end time เมื่อไม่ส่ง `hours`, กัน `undefined ชม.` ในข้อความแจ้งเตือน
- เพิ่ม validation คืน 400 แทน 500 เมื่อ field สำคัญขาด
- `authLimiter` อ่าน `AUTH_RATE_LIMIT_MAX` และใช้ 5 ในโหมด test ทำให้เทสต์ rate limit ผ่าน
- `jest.config.js` ไม่กวาด `setup.ts` เป็น test suite + ปิด Prisma connection หลังจบ suite
- `.gitignore` เพิ่ม `logs/`

**Mobile**
- `src/config.ts` เลิก hardcode IP, อ่าน `EXPO_PUBLIC_API_URL` → host ของ Metro → `10.0.2.2`
- `src/utils/location.ts` + `useLocation`: ขอพิกัดแบบมี timeout แล้ว fallback พิกัดล่าสุด และขอใหม่ตอนกดยืนยัน clock-in
- เลิกใช้ `expo-notifications` ใน Expo Go (SDK 53+ ตัด remote push ออก) ไม่ให้ LogBox แดงทับแอป
- `expo install --fix`: อัปแพ็กเกจให้ตรง SDK 54 (`expo` 54.0.37, `expo-constants` 18, `react-native-svg` 15.12.1)
- ถอด `expo-face-detector` ที่ SDK 54 ไม่รองรับ ใช้ photo-only mode ตามที่โค้ดรองรับอยู่แล้ว
- แก้ชื่อหมวดค่าใช้จ่ายที่ขึ้น `[missing "en.expense.cat.officesupplies" translation]`
- แก้ `BASE_URL` ที่ import จากโมดูลที่ไม่ได้ export ทำให้รูปใบเสร็จพัง
- แก้ type error ที่บล็อก `tsc`: `backdropFilter`, `Animated.Value._value`, style array, `faceDetectorSettings`

**Web**
- ย้าย `@import` ของฟอนต์ขึ้นบนสุด ตามที่ PostCSS เตือน

## ผลตรวจล่าสุด

| ตรวจ | ผล |
|---|---|
| `hrplatformbackend` `npm test` | 24/24 ผ่าน (session, audit, payroll ตามกฎหมายไทย, approval workflow) |
| `hrplatformbackend` `npm run build` | ผ่าน |
| `people-harmony` `npm run build` | ผ่าน (ไม่มี warning CSS) |
| `people-harmony` `npx vitest run` | 1/1 ผ่าน |
| `hrmobile` `npx tsc --noEmit` | ไม่มี error |
| `hrmobile` `npx expo export --platform android` | bundle ผ่าน |
| เว็บ 24 route หลัก | ไม่มี API error / console error |
| มือถือ | login, clock-in (สำเร็จ + บันทึก DB), leave submit, approval inbox, expense list |
| `/api/approvals` | อนุมัติ/ปฏิเสธได้จริง |
| Docker stack (`docker compose up`) | web 200, login ผ่าน proxy, payroll generate 17 คน, สลิป PDF 98KB |
| ติดตั้งใหม่บน DB ว่าง | wizard สร้าง admin → 6 ขั้น → ได้ 1 แผนก, 1 ตำแหน่ง, 4 ประเภทลา, 14 วันหยุด, ตั้งค่าเงินเดือน |
| กะ/กลุ่มเวลา | สร้าง–ลบผ่าน API และหน้าเว็บได้, GET ที่เคย 501 ใช้งานได้แล้ว |
| รายงาน | `/payroll/summary` (12 เดือน + ยอดรวมปี), `/attendance/export` (323 แถวในเดือน พ.ย.) |
| ลิงก์สลิป | share-link ออก URL อายุ 10 นาที → โหลด PDF ได้ 200, token ปลอมได้ 401 |
| มือถือ | สลิปเงินเดือน (รายการ + รายละเอียด) แสดงผลจริง |

## ตั้งค่าครั้งแรก (Setup Wizard)

ติดตั้งใหม่แล้วเปิดเว็บครั้งแรก ระบบจะพาเข้าหน้า `/setup` อัตโนมัติ:

1. **สร้างผู้ดูแลคนแรก** — ใช้ได้เฉพาะตอนที่ยังไม่มีผู้ใช้ในระบบ (กันคนอื่นแอบสร้าง)
2. **ข้อมูลบริษัท** — ชื่อ, เลขผู้เสียภาษี, ที่อยู่, เวลาทำงาน
3. **ที่ตั้งสำนักงาน** — พิกัด + รัศมี (มีปุ่มใช้ตำแหน่งปัจจุบัน)
4. **แผนก/ตำแหน่ง** — เพิ่มลดได้ในหน้าเดียว
5. **ประเภทการลา** — พร้อมโควตาและตัวเลือกลาจ่าย/ไม่จ่าย
6. **วันหยุด** — ติ๊กจากปฏิทินไทยมาตรฐาน หรือแก้ทีหลังที่ System Administration → Holidays
7. **ค่าเงินเดือน** — SSO, OT, วันทำงาน

กดเสร็จสิ้นแล้วเข้า Dashboard ได้ทันที ไม่ต้องแตะฐานข้อมูล

## ความถูกต้องตามกฎหมายไทย

| หัวข้อ | กติกาที่ใช้ |
|---|---|
| ค่าจ้างรายวัน | เงินเดือน ÷ 30 (พ.ร.บ.คุ้มครองแรงงาน) — ไม่ใช่ ÷ วันทำงาน |
| ค่าจ้างรายชั่วโมง | (เงินเดือน ÷ 30) ÷ 8 |
| OT วันทำงาน | 1.5 เท่า |
| OT วันหยุดพักผ่อน | 2 เท่า |
| OT วันหยุดนักขัตฤกษ์ | 3 เท่า (ตรวจจากตาราง Holidays + เสาร์–อาทิตย์) |
| หักขาดงาน/ลาไม่รับค่าจ้าง | 1 วัน = เงินเดือน ÷ 30 |
| ประกันสังคม (ม.33) | 5% ฐาน 1,650–15,000 (สูงสุด 750/เดือน) |
| กองทุนสำรองเลี้ยงชีพ | อัตราตั้งได้ หักจากเงินเดือน + ลดหย่อนภาษี (เพดาน 500,000/ปี) |
| ภาษีหัก ณ ที่จ่าย | ประมาณการรายปี ÷ 12 ตามขั้นบันได |
| ค่าลดหย่อน | ค่าใช้จ่าย 50% (ไม่เกิน 100,000), ส่วนตัว 60,000, คู่สมรส 60,000, บุตร 30,000/คน, บิดามารดา 30,000/คน (ไม่เกิน 4), ประกันชีวิต ≤100,000, ประกันสุขภาพ ≤25,000, ดอกเบี้ยบ้าน ≤100,000, SSO, PF |

**ไฟล์ยื่นราชการ**

```
GET /api/payroll/export/pnd1?month=&year=   ภ.ง.ด.1 (เงินได้ + ภาษีหัก + SSO + เลขผู้เสียภาษี)
GET /api/payroll/export/sso?month=&year=    สปส.1-10 (ค่าจ้าง + ลูกจ้าง 5% + นายจ้าง 5% + รัฐบาล 2.5%)
GET /api/payroll/export/50tawi?year=        หนังสือรับรองการหักภาษี 50 ทวิ (รายปี)
GET /api/payroll/export/bank?month=&year=   ไฟล์โอนเงิน
GET /api/payroll/severance/:userId?endDate= ค่าชดเชยตามมาตรา 118
```

**ภาษีแบบสะสม** — เดือนถัดไปหักภาษีตามยอดสะสมต้นปี (YTD) จริง ถ้ามีโบนัสหรือรายได้เปลี่ยน ภาษีจะปรับเอง
**นาทีสาย** — ดึงจากเวลาเข้างานจริงเทียบเวลาเริ่มกะ (หรือเวลาเริ่มงานบริษัท) แล้วคูณอัตราหักต่อนาที
**ค่าชดเชย (ม.118)** — 30/90/180/240/300/400 วันตามอายุงาน คำนวณได้ในหน้า Payroll

ข้อมูลลดหย่อนกรอกได้ที่ **Employee Management → แก้ไขพนักงาน → ข้อมูลภาษี (ภ.ง.ด.1)**
ค่าเริ่มต้นประเภทลาใน setup wizard ตรงตามกฎหมาย: ลาพักร้อน 6, ลาป่วย 30, ลากิจ 3, ลาคลอด 98, ลาอุปสมบท 15

## อนุมัติหลายขั้น + มอบอำนาจ

เมนู **System Administration → ขั้นตอนอนุมัติ**

```
GET/POST        /api/approvals/chains          ชุดอนุมัติ (LEAVE/OT/EXPENSE) + ลำดับขั้น
PUT/DELETE      /api/approvals/chains/:id
GET/POST        /api/approvals/delegations     มอบอำนาจอนุมัติ (ช่วงวันที่)
DELETE          /api/approvals/delegations/:id
GET             /api/approvals/delegated-to-me ผู้ที่มอบอำนาจให้ฉันตอนนี้
```

- ตั้งขั้นอนุมัติได้หลายลำดับ เช่น `หัวหน้างาน → HR → CEO`
- ถ้าไม่ได้ตั้งชุดไว้ ระบบใช้การอนุมัติชั้นเดียวแบบเดิม (ไม่กระทบข้อมูลเก่า)
- ผู้อนุมัติขั้นถัดไปเห็นเฉพาะคำขอที่รอขั้นตัวเอง (พร้อม `currentStep` / `totalSteps`)
- มอบอำนาจช่วงวันที่ได้ ผู้รับมอบอนุมัติแทนได้ และระบบบันทึกว่าใครอนุมัติ
- คำขอที่จบแล้วอนุมัติซ้ำไม่ได้ (409)

## ภาษีและกองทุนสำรองเลี้ยงชีพ

- ตั้ง `providentFundRate` ในหน้า Payroll → ตั้งค่า (เช่น 0.03 = 3%)
- เงินสะสมกองทุนหักจากเงินเดือนและใช้ลดหย่อนภาษีอัตโนมัติ
- พนักงานแจ้งค่าลดหย่อนเพิ่มได้ผ่านฟิลด์ `taxDeductionsYearly` (API) — ลดภาษีทั้งปี
- ตัวอย่าง: เงินเดือน 100,000 + PF 3% → ภาษีลดจาก 10,229.17 เหลือ 9,500, สุทธิ 86,750

## เงินเดือน (เพิ่มในรอบนี้)

หน้าจอ: เมนู **Payroll** ฝั่งเว็บ (HR_ADMIN / CEO)

```
POST   /api/payroll/generate        { month, year }        คำนวณทั้งบริษัท (DRAFT)
GET    /api/payroll?month=&year=                            รายการ + ยอดรวม
GET    /api/payroll/summary?year=                           สรุปต้นทุนบุคลากรทั้งปี
PATCH  /api/payroll/:id/approve                             อนุมัติ (พนักงานเห็นสลิป)
PATCH  /api/payroll/:id/pay                                 บันทึกว่าจ่ายแล้ว
GET    /api/payroll/:id/payslip.pdf                         สลิป PDF (พนักงานดาวน์โหลดของตัวเองได้)
POST   /api/payroll/:id/share-link                          ลิงก์ดาวน์โหลดอายุ 10 นาที (ใช้จากมือถือ)
GET    /api/payroll/export/bank?month=&year=                CSV สำหรับโอนเงิน
GET    /api/payroll/my                                      สลิปของตัวเอง
GET/PUT /api/payroll/settings                               อัตราประกันสังคม/OT/วันทำงาน
```

สูตรที่ใช้: เงินเดือนฐาน + OT (จาก OT ที่อนุมัติ) − วันลาไม่รับค่าจ้าง − วันขาดงาน − ประกันสังคม 5% (ฐาน 1,650–15,000) − ภาษีหัก ณ ที่จ่ายแบบประมาณการรายปี ÷ 12

## รายงานและไฟล์ส่งออก

| ไฟล์ | ที่มา |
|---|---|
| เงินเดือนรายเดือน | Payroll → ไฟล์โอนเงิน (CSV พร้อมโอน) |
| สลิปเงินเดือน | PDF ต่อคน (เว็บ) หรือเปิดจากมือถือผ่านลิงก์อายุ 10 นาที |
| สรุปต้นทุนบุคลากรทั้งปี | Payroll → การ์ดสรุปรายเดือน + ยอดรวมทั้งปี |
| Attendance รายเดือน (สรุปต่อคน) | Time & Attendance → Attendance List → ส่งออก CSV |
| Attendance รายละเอียดรายวัน | Attendance List → รายละเอียดรายวัน (จาก `/api/attendance/export`) |
| วันหยุดบริษัท | System Administration → Holidays |

## Session และ audit log (เพิ่มในรอบ SaaS foundation)

- login ตอบ `token` (อายุ 15 นาที) + `refreshToken` (30 วัน, หมุนทุกครั้งที่ใช้)
- `POST /api/auth/refresh` — ต่ออายุ, ใช้ token เก่าซ้ำจะถูกเพิกถอนทั้งสาย
- `POST /api/auth/logout` — เพิกถอน session นั้น
- ทุก request ที่เขียนข้อมูลสำเร็จจะถูกบันทึกในตาราง `AuditLog` (actor, action, entity, ip, ua)
- เว็บและมือถือต่ออายุ token เองแบบ single-flight ผู้ใช้ไม่ต้องล็อกอินใหม่ทุก 15 นาที

## Offline-first (มือถือ)

- เช็คอิน/เช็คเอ้าท์ตอนเน็ตขาดจะถูกเก็บเข้าคิวในเครื่อง (AsyncStorage)
- ระบบส่งซ้ำอัตโนมัติทุก 60 วินาที และเมื่อเปิดแอป/กลับมาที่หน้า Home
- หน้า Home แสดงแบนเนอร์ "มี N รายการลงเวลารอส่ง"
- ถ้าเซิร์ฟเวอร์ตอบกลับแล้วแต่ปฏิเสธ (เช่น เช็คอินซ้ำ) รายการนั้นจะถูกทิ้ง ไม่วนซ้ำ

## เรื่องที่รู้ไว้ (ยังไม่กระทบการใช้งาน)

- ภาษีที่คำนวณเป็นการประมาณการรายปี ÷ 12 (วิธีมาตรฐานของ SME) ยังไม่รองรับลดหย่อนส่วนตัว/กองทุนสำรองเลี้ยงชีพ/ค่าลดหย่อนอื่น
- OT คิดอัตราเดียวต่อคนต่อเดือน (ถ้ามี OT วันหยุดปน จะใช้อัตราวันหยุดทั้งก้อน) — รอแยกตามกติกาวันหยุด
- จำนวนนาทีสายต้องมาจากข้อมูลกะ (ตอนนี้ยังไม่หักอัตโนมัติถ้าไม่ได้ตั้ง `lateDeductionPerMinute`)
- `hrmobile` ยังไม่มีหน้าดูสลิป (API `/payroll/my` พร้อมแล้ว)

- `hrmobile/src/screens/auth/SignUpScreen.tsx` เรียก `POST /auth/register` ที่ backend ไม่มี แต่หน้านี้ไม่ถูก link จาก Login (ระบบใช้ invite) — ถ้าจะเปิดสมัครเองต้องทำ endpoint เพิ่ม
- หน้า `MyAssetsScreen` ไม่ถูกใช้ใน navigator แต่ตอนนี้ compile และชี้ API ถูกแล้ว
- `people-harmony` bundle 1.6 MB ยังไม่ code-split (แค่ warning)
- `npm audit` ฝั่ง mobile มี high/critical จาก dependency ของ Expo — แก้ด้วย `npm audit fix --force` จะพัง SDK ห้ามรันแบบ force
