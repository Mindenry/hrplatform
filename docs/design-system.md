# TakoHR Design System

ทิศทาง: **Obsidian / Electric Indigo**
บุคลิก: แม่นยำ ทันสมัย เป็นทางการ แต่ไม่แข็ง ใช้พื้นผิวสะอาด เส้นขอบบาง และ accent สีเดียว

## 1. หลักการ

1. ข้อมูลมาก่อน decoration ทุกหน้าต้องตอบได้ว่าต้องทำอะไรต่อ
2. สีหนึ่งสีทำหน้าที่ accent อีกสีทั้งหมดเป็นกลางหรือ semantic
3. ใช้เส้นขอบและลำดับชั้นแทนเงาหนัก
4. ตัวเลขการเงินใช้ tabular numerals และชิดขวา
5. ภาษาไทยเป็นภาษาแรก ภาษาอังกฤษต้องไม่ทำให้ layout แตก
6. ทุกปุ่มที่กดได้ต้องมีสถานะ hover, focus, active และ disabled
7. งานที่ใช้ทุกวันต้องถึงได้ในหนึ่งคลิก

## 2. Color tokens

| Token | ค่า | ใช้กับ |
|---|---|---|
| Canvas | `#F5F6FA` | พื้นหลังหน้า |
| Surface | `#FFFFFF` | การ์ด, panel, dialog |
| Surface muted | `#F0F1F6` | ช่องกรอก, พื้นรอง, segmented track |
| Border | `#E6E8F0` | เส้นขอบ 1px |
| Ink | `#171A2B` | ตัวอักษรหลัก |
| Secondary text | `#667085` | คำอธิบาย, label |
| Muted text | `#98A2B3` | metadata |
| Primary | `#635BFF` | ปุ่มหลัก, active nav, ลิงก์ |
| Primary hover | `#5148E5` | hover |
| Primary soft | `#EFEEFF` | ไอคอน, badge, พื้นอ่อน |
| Success | `#12A985` | อนุมัติ, ตรงเวลา, ใช้งาน |
| Warning | `#E9A23B` | รออนุมัติ, สาย |
| Danger | `#E25563` | ไม่อนุมัติ, ขาดงาน, ลบ |
| Info | `#3998E8` | ข้อมูลเพิ่มเติม |
| Graphite nav | `#111827` | sidebar |
| Nav muted | `#98A2B3` | เมนูที่ไม่ active |

ห้ามใช้สี primary กับทุกองค์ประกอบ ใช้เมื่อเป็น action หรือสถานะที่ต้องนำสายตาเท่านั้น

## 3. Typography

- ฟอนต์: `IBM Plex Sans Thai` สำหรับไทยและตัวเลข, `IBM Plex Sans` สำหรับละติน
- Body 15px, line-height 1.6
- ตาราง 13.5 ถึง 14px
- Label 11 ถึง 12px ตัวกลาง
- Page title 24px น้ำหนัก 600 tracking -0.02em
- Section title 15 ถึง 17px น้ำหนัก 600
- ตัวเลขใหญ่ 26 ถึง 40px น้ำหนัก 600 tabular
- ใช้ตัวหนาเพื่อลำดับชั้น ไม่ใช้กับทุกคำในประโยค

## 4. Spacing และ layout

สเกล: 4, 8, 12, 16, 20, 24, 32, 40, 48

- Web main padding 20 ถึง 32px, max width 1440
- Sidebar 248px, collapsed 76px
- Topbar 64px
- Nav row 40px
- Card padding 20px
- ระยะระหว่างการ์ด 16px
- ตาราง cell แนวตั้ง 12 ถึง 14px

## 5. Radius และ elevation

- ปุ่ม, input: 10px
- การ์ด, panel: 12px
- Dialog, bottom sheet: 16 ถึง 20px
- เงา: ใช้เพียง `0 1px 2px rgba(23,26,43,.04)` ถึง `0 8px 24px -12px rgba(23,26,43,.18)`
- ไม่ใส่เงากับทุกการ์ด

## 6. Components

| Component | กติกา |
|---|---|
| Button | สูง 40px, primary indigo, active scale 0.985, disabled opacity 55% |
| IconButton | 40×40px, ต้องมี `aria-label` |
| Input | สูง 40px, พื้นขาว, focus ring indigo 20% |
| Badge | 11.5px, radius 6px, ใช้สี semantic |
| Panel | หัว panel สูง 48px, title 13.5px, body 20px |
| Table | หัวตาราง 11px uppercase, แถว 52 ถึง 60px, ตัวเลขชิดขวา |
| StatCard | label 12.5px, ค่า 26px, hint 12px |
| EmptyState | ไอคอน 48px, title 14px, description 13px, action ถ้ามี |
| Command Menu | เปิดด้วย ⌘K/Ctrl+K, ค้นหาเมนู, ปิดด้วย Esc |
| Dialog | overlay เข้ม 55%, การ์ด radius 16px, ปุ่มหลักขวา |

## 7. Web application shell

- Sidebar graphite เข้มตลอด ไมสลับเป็นสีขาว
- โลโก้ indigo 32px และ wordmark สีขาว
- Active row พื้นขาว 8% + แถบ indigo 3px ด้านซ้าย
- กลุ่มเมนูพับได้ มี chevron และจำสถานะตาม route
- Topbar มี breadcrumb, ช่องค้นหา, สลับภาษา และบัญชีผู้ใช้
- ไม่มี page title ซ้ำใน Topbar และเนื้อหา: Topbar เป็น breadcrumb, เนื้อหาเป็น H1
- ที่ความกว้างน้อยกว่า 1120px sidebar ย่ออัตโนมัติ

## 8. Mobile

- พื้นหลัง `#F5F6FA`, การ์ดขาว, ขอบ `#E6E8F0`
- Primary `#635BFF`, graphite `#111827` สำหรับ hero และ header เดี่ยว
- ใช้ header แบบเดียวกันทุกหน้า: พื้นขาว, ปุ่มย้อนกลับ 36px, ชื่อกลาง, action ขวา
- Bottom tab 4 แท็บ พื้นขาว, active indigo, สูง 72px
- ปุ่มหลักสูง 52 ถึง 54px
- การ์ด radius 16px, เงาบาง
- หน้าแรกใช้การ์ดลงเวลาสี graphite หนึ่งใบ เป็นจุดนำสายตา
- หลีกเลี่ยงการ์ดซ้อนการ์ดและ gradient หลายสี

## 9. Motion

- ระยะเวลา 120 ถึง 200ms สำหรับ UI
- ใช้ `ease-out` กับสิ่งที่เข้ามา และ `ease-in-out` กับการเคลื่อนที่
- ปุ่มยุบ 0.985 ตอนกด
- Sidebar เปลี่ยนความกว้าง 200ms
- Dialog/sheet ไม่เกิน 300ms
- รองรับ `prefers-reduced-motion`

## 10. Accessibility

- Focus ring 2px สี primary ทุก interactive element
- ขนาดเป้าหมายขั้นต่ำ 40px บนเว็บ และ 44px บนมือถือ
- ห้ามใช้สีอย่างเดียวบอกสถานะ ต้องมีข้อความหรือไอคอน
- Dialog ต้องมีชื่อ, focus trap และปิดด้วย Esc
- ตารางต้องมีหัวคอลัมน์ที่อ่านออก
- Form ต้องมี label และข้อความ error ใกล้ช่อง

## 11. Localization

- วันที่ไทยใช้ พ.ศ. และเดือนไทย
- วันที่อังกฤษใช้ ค.ศ.
- เงินบาทใช้ `th-TH` และทศนิยม 2 ตำแหน่งในตารางเงินเดือน
- ข้อความทุกคำต้องผ่าน i18n ยกเว้นข้อความในหน้า setup ที่เป็นภาษาไทยเท่านั้น

## 12. Visual QA

ภาพหน้าจอจริงที่ใช้ตรวจงานอยู่ใน `docs/screenshots/`:

- `web-dashboard.png`
- `web-employees.png`
- `web-payroll.png`
- `web-payroll-steps.png`
- `web-attendance.png`
- `web-leave.png`
- `mobile-home.jpg`
- `mobile-leave.jpg`
- `mobile-leave-request.jpg`
- `mobile-leave-form.png`
- `mobile-leave-validation.png`
- `mobile-approvals.png`
- `mobile-approval-detail.png`
- `mobile-attendance.jpg`
