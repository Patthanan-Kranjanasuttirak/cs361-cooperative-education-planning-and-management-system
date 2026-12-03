# loadtest/ — Load Test ด้วย Locust

ชุด load test สร้างจาก **template เดียวกับระบบอื่น** (`infra/`) ค่าเริ่มต้นตรงกับระบบจริง (Lambda arm64 256 MB, nodejs24.x, PostgreSQL 18, `DB_POOL_MAX=1`) ผลที่วัดได้จึงใช้แทนระบบจริงได้ วิธีสร้าง ลบ และพารามิเตอร์ทั้งหมดอยู่ใน [AUTOMATION.md ข้อ A12](../AUTOMATION.md#a12-load-test)

> **ห้ามยิงระบบจริง** ใช้กับชุดที่สร้างด้วย `deploy.ps1 -LoadTest` เท่านั้น และควรยิงช่วงที่ไม่มีคนใช้ระบบจริง เพราะโควตา Lambda ของบัญชี (ตอนนี้ 10) ใช้ร่วมกันทุกชุด

| ไฟล์ | หน้าที่ |
|---|---|
| `locustfile.py` | ยิง 3 การกระทำ สัดส่วน 4:4:2 (บันทึกข้อมูล 20%) และเพิ่มผู้ใช้เป็นขั้น 10 → 20 → 40 → 80 รวม 12 นาที |
| `seed.sql` | สร้างบัญชีและข้อมูลทดสอบ (ไม่รันซ้ำถ้ามีข้อมูลอยู่แล้ว) |
| `cleanup.sql` | ลบข้อมูลทดสอบทั้งหมด รวมข้อมูลที่เกิดระหว่างทดสอบ (รันซ้ำได้) |

## การกระทำที่ยิง

| สัดส่วน | ประเภท | Endpoint | สิทธิ์ |
|---|---|---|---|
| 40% | หน้ารายการ | `GET /api/companies` | สาธารณะ |
| 40% | หน้ารายละเอียด | `GET /api/companies/{id}` (สุ่มเฉพาะบริษัท `[LOADTEST]`) | สาธารณะ |
| 20% | บันทึกข้อมูล | `PUT /api/students/me` (ยื่นสมัครแผนสหกิจ) | นักศึกษา (login ผ่าน Cognito CUSTOM_AUTH) |

## ข้อมูลทดสอบ (`seed.sql`)

ข้อมูลสมมติทั้งหมด ไม่มีข้อมูลผู้ใช้จริง: บัญชี login 18 บัญชี (`lt.plan01–08`, `lt.student01–08`, `lt.staff`, `lt.company` อีเมล `@loadtest.example.test`), นักศึกษา background 300 คน, บริษัท `[LOADTEST]` 60 แห่ง × 5 ตำแหน่ง, ใบสมัคร 600 ใบพร้อม history

`seed.sql` และ `cleanup.sql` ถูกใส่ไว้ใน zip ของ backend และรันผ่าน Lambda (`{"action":"loadtest","step":"seed"|"cleanup"}`) เพราะ RDS อยู่ใน private subnet มีตัวกัน 3 ชั้นไม่ให้รันกับระบบจริง:
1. Lambda ต้องมี env `ALLOW_LOADTEST_DATA=true` ซึ่ง template ตั้งให้เฉพาะชุดที่สร้างด้วย `-LoadTest`
2. ไฟล์ต้องอยู่ใน zip ซึ่ง `deploy.ps1` ใส่ให้ แต่ CI/CD ของระบบจริงไม่ใส่
3. `seed.sql` ตรวจ `loadtest.target = 'non-production'` และไม่ยอมรันซ้ำ

**ห้ามย้ายไฟล์นี้ไปไว้ใน `database/seeds/`** เพราะ migrate `{"seeds":true}` รันทุก seed ในทุกระบบ

## ยิง

ติดตั้งครั้งแรก: `pip install locust` แล้ว `locust --version`

คำสั่งพร้อมค่าจริงจะถูกพิมพ์ให้ตอน `deploy.ps1 -LoadTest` จบ (ตามเครื่องที่รัน)

Windows (PowerShell):

```powershell
$env:COGNITO_REGION = 'ap-southeast-2'; $env:COGNITO_CLIENT_ID = '<UserPoolClientId>'
$env:LOADTEST_PASSWORD = '<MOCK_PASSWORD ที่ใช้ตอน deploy>'
locust -f loadtest/locustfile.py --host https://<api-id>.execute-api.ap-southeast-2.amazonaws.com/prod
```

macOS (Terminal):

```bash
export COGNITO_REGION='ap-southeast-2' COGNITO_CLIENT_ID='<UserPoolClientId>'
export LOADTEST_PASSWORD='<MOCK_PASSWORD ที่ใช้ตอน deploy>'
locust -f loadtest/locustfile.py --host https://<api-id>.execute-api.ap-southeast-2.amazonaws.com/prod
```

เปิด http://localhost:8089 แล้วกด Start ระหว่างยิงดูกราฟที่ dashboard `<prefix>-monitoring` ใน CloudWatch (ลิงก์พิมพ์ให้ตอน deploy จบ)

## ระหว่างรอบ

เริ่มรอบใหม่จากข้อมูลชุดเดิม (สำคัญเมื่อต้องการเทียบผลระหว่างรอบ):

```powershell
powershell -ExecutionPolicy Bypass -File infra\deploy.ps1 -Prefix cs361-coop-lt -LoadTestData cleanup
powershell -ExecutionPolicy Bypass -File infra\deploy.ps1 -Prefix cs361-coop-lt -LoadTestData seed
```

บน Mac: `pwsh infra/deploy.ps1 -Prefix cs361-coop-lt -LoadTestData cleanup` (และ `seed`)

ปรับค่าที่กำลังทดลอง (ครั้งละหนึ่งค่า แล้วยิงรูปแบบเดิม) ด้วยการรัน `-LoadTest` ซ้ำพร้อมพารามิเตอร์ เช่น `-ApiThrottleRate 150 -ApiThrottleBurst 300` หรือ `-BackendMemory 512` จดค่าที่ใช้ไว้คู่กับรายงาน Locust และภาพ CloudWatch ของแต่ละรอบ

## หลังทดสอบเสร็จ

ลบทั้งชุด (ข้อมูล บัญชี Cognito และ log ไปพร้อมกัน): `deploy.ps1 -Prefix cs361-coop-lt -Destroy`
