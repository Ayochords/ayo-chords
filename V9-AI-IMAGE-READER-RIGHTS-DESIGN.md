# AYO CHORDS V9 — AI Image Reader & Rights-Aware Song Library

เอกสารนี้เป็นข้อกำหนดการออกแบบสำหรับ V9 เท่านั้น ไม่ใช่การยืนยันว่าฟีเจอร์ถูกพัฒนา ติดตั้ง หรือเปิดใช้งานแล้ว

## 1. เป้าหมาย

ให้สมาชิกอัปโหลดภาพคอร์ด/ชีตเพลงจากแหล่งที่ตนมีสิทธิ์ใช้ แล้วให้ AYO AI อ่านข้อมูลที่ตรวจจับได้และจัดรูปแบบเป็น Chord Sheet ของ AYO ที่อ่านง่าย แก้ไขได้ และค้นหาได้

ระบบมีคลัง 2 ประเภท:
- **Private Library:** เจ้าของบัญชีเห็นได้เท่านั้น
- **Public Library:** สมาชิกอื่นค้นหาและดูได้ เฉพาะรายการที่ผ่านการตรวจสอบสิทธิ์เผยแพร่แล้ว

การเปลี่ยนภาพต้นฉบับเป็นหน้าตาใหม่ไม่ได้ทำให้เนื้อหาปลอดลิขสิทธิ์โดยอัตโนมัติ และการเก็บเป็นส่วนตัวก็ไม่ได้รับยกเว้นจากกฎหมายทุกกรณี

## 2. หลักการที่ห้ามละเมิด

1. ห้ามออกแบบระบบโดยมีเป้าหมายเพื่อหลบเลี่ยงลิขสิทธิ์หรือซ่อนแหล่งที่มาของผลงาน
2. ห้ามถือว่าการอัปโหลดโดยสมาชิก การให้เครดิต การไม่แสดงภาพต้นฉบับ หรือการใช้ OCR ทำให้มีสิทธิ์เผยแพร่
3. สมาชิกต้องยืนยันสิทธิ์หรือฐานการใช้งานก่อนอัปโหลด และต้องยืนยันสิทธิ์เผยแพร่แยกต่างหากก่อนส่งเข้าคลังสาธารณะ
4. ถ้าสิทธิ์ไม่ชัดเจน ให้เก็บเป็น Draft/Private ที่ยังไม่เผยแพร่ หรือปฏิเสธ/ระงับการประมวลผลตามนโยบายที่ผ่านการตรวจทางกฎหมาย
5. ห้ามใช้รูปหรือข้อความที่ถูกนำออกเพราะการแจ้งละเมิดมาสร้างรายการใหม่ซ้ำ
6. ห้ามแสดงข้อความว่า “ปลอดลิขสิทธิ์” หรือ “ได้รับอนุญาต” จากผล OCR หรือคะแนน AI เพียงอย่างเดียว
7. ก่อนเปิดให้บริการสาธารณะ ต้องให้ผู้เชี่ยวชาญด้านทรัพย์สินทางปัญญาตรวจ Terms, Privacy, Community Guidelines, ขั้นตอน notice-and-action และนโยบายการเก็บข้อมูล โดยคำนึงถึงฝรั่งเศส/EU และประเทศที่ให้บริการ

## 3. ประเภทสิทธิ์และข้อมูล

เก็บสิทธิ์แยกตามองค์ประกอบ เพราะสิทธิ์ในภาพต้นฉบับอาจต่างจากสิทธิ์ในเพลง:
- ภาพ/เอกสารต้นฉบับและการจัดหน้า
- เนื้อเพลง
- คอร์ด การเรียบเรียง แท็บ โน้ต และอินโทร/โซโล
- ภาพจับคอร์ดที่ AYO สร้างจากข้อมูลทั่วไป
- ไฟล์เสียงหรือแหล่งเสียงที่ใช้ตรวจสอบ

ข้อมูลชื่อเพลง ชื่อศิลปิน และสัญลักษณ์คอร์ดพื้นฐานอาจมีสถานะต่างจากเนื้อเพลงหรือการเรียบเรียงที่สร้างสรรค์ แต่ต้องประเมินตามเนื้อหาและกฎหมายที่ใช้บังคับ ไม่เหมารวมว่าทุกอย่างใช้ได้หรือใช้ไม่ได้

## 4. User flow — อัปโหลดและอ่านภาพ

1. สมาชิกเลือก “เพิ่มเพลงจากรูป”
2. เลือกภาพจากอุปกรณ์ และระบุชื่อเพลง/ศิลปิน (ถ้าทราบ)
3. ระบบแสดงคำประกาศสิทธิ์: ผู้ใช้เป็นเจ้าของ มีใบอนุญาต หรือมีฐานสิทธิ์ที่อนุญาตการอัปโหลด/ประมวลผลตามขอบเขตที่เลือก
4. ผู้ใช้เลือกปลายทางเริ่มต้นเป็น **Private**; การแชร์สาธารณะเป็นขั้นตอนแยก ไม่เลือกไว้ล่วงหน้า
5. ไฟล์เข้าสู่พื้นที่ quarantine/private staging ที่ไม่เปิดให้สมาชิกอื่นเข้าถึง
6. AI ตรวจคุณภาพภาพและ OCR:
   - ชื่อเพลง/ศิลปิน/คีย์/tempo หากอ่านได้
   - เนื้อเพลง (เฉพาะเมื่อมีสิทธิ์ประมวลผล); ต้องติดป้ายเป็นเนื้อหาที่ต้องตรวจสอบสิทธิ์ และไม่แสดงสาธารณะอัตโนมัติ
   - สัญลักษณ์คอร์ดและตำแหน่งในบรรทัด
   - Intro, solo, tab, notation และคำอธิบายการเล่น แยกชนิดข้อมูล
7. แสดงผลเป็น Draft ให้สมาชิกตรวจแก้ OCR และคอร์ดที่อ่านผิด
8. สร้าง AYO Chord Sheet จากข้อมูลที่ได้รับอนุญาต พร้อมภาพจับคอร์ดที่สร้างใหม่ได้
9. บันทึกเวอร์ชันส่วนตัว และเก็บ provenance/สิทธิ์/บันทึกการประมวลผล
10. หากสมาชิกต้องการเผยแพร่ ให้เริ่ม Public Rights Review แยกต่างหาก

หากผู้ใช้ไม่สามารถยืนยันสิทธิ์ที่จำเป็น ระบบต้องไม่เผยแพร่ และอาจปิดการอ่าน/เก็บต้นฉบับตามนโยบายที่ฝ่ายกฎหมายอนุมัติ

## 5. Public publishing gate

รายการจะเปลี่ยนเป็น Public ได้ต่อเมื่อครบทุกข้อ:
- สมาชิกยืนยันว่ามีสิทธิ์เผยแพร่เนื้อหาทุกส่วนที่ส่งออกสู่สาธารณะ
- ระบุประเภทสิทธิ์/ใบอนุญาตและผู้ให้สิทธิ์ พร้อมหลักฐานหรือ URL อ้างอิงเมื่อจำเป็น
- ขอบเขตใบอนุญาตครอบคลุมการจัดเก็บ การแปลงรูปแบบ การแสดงผล และการแจกจ่ายผ่านบริการ AYO
- ตรวจเงื่อนไข attribution, commercial use, share-alike, no-derivatives, territory และระยะเวลาแล้ว
- ไม่มีสถานะ report, takedown, dispute หรือ review pending
- ผ่านการตรวจของ moderation ตามระดับความเสี่ยง

สถานะที่ใช้:
- `private_draft`: รอแก้ไข/ตรวจสิทธิ์
- `private_published`: เผยแพร่ในคลังส่วนตัวของเจ้าของ
- `public_review`: ส่งตรวจสิทธิ์เพื่อแชร์
- `public_published`: ผ่านเกณฑ์และแสดงในคลังสาธารณะ
- `blocked_rights`: ไม่ผ่านหรือข้อมูลสิทธิ์ไม่เพียงพอ
- `reported`: มีการแจ้งปัญหาและจำกัดการมองเห็นตามนโยบาย
- `takedown`: ถูกนำออกจากการเผยแพร่
- `appeal_review`: อยู่ระหว่างตรวจคำคัดค้าน

การยืนยันของสมาชิกเป็นข้อมูลประกอบ ไม่ใช่หลักฐานเด็ดขาดและไม่แทนการตรวจสอบเมื่อมีข้อสงสัย

## 6. AI/OCR processing pipeline

แยกงานเป็นขั้นตอนที่ตรวจสอบย้อนกลับได้:
1. Validate file type, size, malware scan, image dimensions และ hash
2. Store original ใน private quarantine; ไม่ให้ public URL
3. Pre-process ภาพ (rotate, crop, contrast) โดยไม่ลบ watermark หรือข้อมูล attribution
4. OCR อ่านข้อความและตำแหน่งบนภาพ
5. Music-layout parser จัดกลุ่มบรรทัด เนื้อร้อง คอร์ด section และ annotations
6. Chord parser normalize รูปแบบ เช่น C, Cm, C7, C/E โดยเก็บ raw OCR text คู่กับ normalized value
7. Confidence scoring แยกต่อ field/line/chord ไม่ใช่คะแนนเดียวทั้งเพลง
8. User review/edit และบันทึกการแก้ไข
9. Rights gate ตรวจสถานะสิทธิ์ก่อน export หรือ publish
10. Renderer สร้าง Chord Sheet ด้วย AYO template

ข้อกำหนด:
- ห้าม AI เติมเนื้อเพลงหรือแท็บที่อ่านไม่ชัดจากการคาดเดา
- แสดง “อ่านไม่แน่ใจ” และให้สมาชิกแก้เอง
- เก็บ raw OCR, normalized data, model/version, timestamps และ correction history ตามระยะเวลาที่กำหนด
- Confidence score วัดความมั่นใจในการอ่าน ไม่ได้วัดความถูกต้องทางกฎหมาย
- ไม่ส่งไฟล์ไปยังผู้ให้บริการ AI ภายนอกจนกว่าจะตรวจสัญญา การใช้ข้อมูล การเก็บรักษา และการประมวลผลข้ามประเทศแล้ว

## 7. หน้าจอหลัก

### Upload
- เลือกรูป/ถ่ายภาพ
- ชื่อเพลงและศิลปิน
- แหล่งที่มา (ชื่อเว็บ/URL หรือ “สร้างเอง”)
- ประกาศสิทธิ์และวัตถุประสงค์การใช้
- ปลายทางเริ่มต้น: Private

### AI Review
- แสดงภาพต้นฉบับให้เจ้าของดูเท่านั้น
- แสดงข้อความ OCR และ chord timeline แบบแก้ไขได้
- เน้นส่วนที่ confidence ต่ำ
- แยก Lyrics / Chords / Tab / Intro / Notes
- ปุ่มบันทึก Draft และยกเลิกการประมวลผล

### Song Library
- แท็บ Private และ Public
- ค้นหาชื่อเพลง/ศิลปิน
- แสดง badge สถานะ เช่น Draft, Rights Review, Public, Reported
- รายการที่ถูกจำกัดไม่ควรปรากฏในผลค้นหาสาธารณะ

### Rights & Sharing
- แสดงสิทธิ์ที่ผู้ใช้อ้างและหลักฐานที่แนบ
- แสดงขอบเขตการแชร์
- ยืนยันแยกก่อนเผยแพร่
- แสดงประวัติการเปลี่ยนสถานะและการแจ้งเตือน

## 8. Data model (ข้อเสนอ; ต้องตรวจ schema เดิมก่อน implement)

ใช้ Firebase Auth UID เป็นเจ้าของข้อมูล ห้ามเชื่อ ownerId จาก client โดยไม่ตรวจ token

- `users/{uid}/song_uploads/{uploadId}`
  - `sourceFilePath`, `fileHash`, `mimeType`, `createdAt`
  - `sourceName`, `sourceUrl` (optional)
  - `rightsDeclarationType`, `rightsStatus`, `rightsEvidencePath`
  - `processingStatus`, `visibility`, `retentionState`

- `users/{uid}/songs/{songId}`
  - `title`, `artist`, `key`, `tempo`
  - `sections[]`, `chords[]`, `lyricsRef` (only if rights permit)
  - `sourceUploadId`, `createdAt`, `updatedAt`
  - `visibility`, `publicationStatus`, `rightsReviewId`

- `rights_reviews/{reviewId}` (server/moderator controlled)
  - `uid`, `songId`, `claimedRights`, `evidenceRefs[]`
  - `decision`, `reviewerId`, `decisionAt`, `notes`

- `copyright_reports/{reportId}`
  - `targetType`, `targetId`, `reporterContact`, `claimType`
  - `receivedAt`, `status`, `actionAt`, `resolution`

- `public_songs/{songId}`
  - เฉพาะ public projection ที่ผ่าน gate แล้ว
  - ห้ามเก็บ source image, private notes, email, หรือหลักฐานสิทธิ์ส่วนบุคคลใน public document

อย่าใช้ collection/path เหล่านี้โดยตรงจนกว่าจะตรวจ schema, Firestore rules, Storage rules และการใช้ public_songs ใน V8/V9 เพื่อไม่ให้กระทบเพลงเดิม

## 9. Security and privacy

- Firebase Storage original uploads เป็น private; path ผูกกับ UID และตรวจ ownership ใน Storage Rules
- Firestore client ห้ามเขียน rights review decision, public status, takedown status, moderation fields หรือ public projection โดยตรง
- ใช้ trusted backend/Cloud Functions สำหรับ OCR orchestration, status transitions, public publishing, takedown และ audit log
- ตรวจ MIME จริง, file size, extension, malware และ rate limits
- จำกัดขนาด/จำนวนภาพต่อผู้ใช้และป้องกัน spam
- แยกสิทธิ์ moderator/admin ออกจาก member role
- ห้ามเปิด public read สำหรับ quarantine หรือ private source files
- ห้ามใช้ URL เดาง่าย; ใช้ signed URL ระยะสั้นเมื่อจำเป็น
- กำหนด retention/deletion policy สำหรับต้นฉบับ, OCR output, report evidence และ backups
- ให้ผู้ใช้นำเพลงส่วนตัวและไฟล์ต้นฉบับออกได้ตามนโยบาย แต่เก็บข้อมูลที่จำเป็นต่อข้อพิพาทตามคำแนะนำทางกฎหมาย

## 10. Notice, takedown, dispute

1. มีปุ่ม Report บนรายการสาธารณะทุกเพลง
2. รับข้อมูลผู้แจ้ง, ผลงานที่อ้างสิทธิ์, URL/ตำแหน่งรายการ, คำประกาศโดยสุจริต และช่องทางติดต่อ
3. สร้าง case ID และ timestamp
4. จำกัดการมองเห็น/ระงับรายการเมื่อเข้าเกณฑ์ตามกระบวนการที่ที่ปรึกษากฎหมายกำหนด
5. แจ้ง uploader พร้อมเหตุผลและช่องทางคัดค้าน
6. เก็บหลักฐานและ audit log แบบจำกัดสิทธิ์
7. ตรวจคำคัดค้านและคืนรายการได้เมื่อมีเหตุผล/หลักฐานเพียงพอ
8. ใช้นโยบาย repeat infringer ที่เป็นธรรมและผ่านการตรวจทางกฎหมาย

ห้ามสัญญาว่าระบบจะตัดสินลิขสิทธิ์ได้เองโดยอัตโนมัติ

## 11. Rollout plan

### Phase 0 — Legal & product decisions
- ตรวจสิทธิ์การใช้ OCR/AI vendor และ data processing terms
- ให้ที่ปรึกษากฎหมายตรวจสิทธิ์การอัปโหลด การทำสำเนา การแปลง และการเผยแพร่
- ระบุประเทศเปิดให้บริการและขั้นตอน notice-and-action
- กำหนดรายการข้อมูลที่ AI จะอ่าน/ไม่อ่าน และ retention period

### Phase 1 — Private-only MVP
- Upload → quarantine → OCR → user review → AYO render → private save
- ยังไม่มี public sharing
- จำกัดชนิด/ขนาดไฟล์และบันทึก source provenance
- ทดสอบความถูกต้อง OCR ภาษาไทยและภาษาอื่น

### Phase 2 — Rights management
- Rights declaration, evidence upload, rights status, audit trail
- Report/takedown/dispute tools และ moderator console
- Firestore/Storage rules และ trusted backend ผ่าน security review

### Phase 3 — Public library
- เปิดเฉพาะรายการที่ผ่าน rights review
- Public projection แยกจาก private source
- Search/index เฉพาะ public_published
- Monitoring, abuse controls, appeals และ incident response พร้อมใช้งาน

## 12. Acceptance criteria

- สมาชิก A ไม่สามารถอ่านไฟล์ต้นฉบับหรือ Draft ของสมาชิก B ได้
- Public search ไม่แสดง Draft, private, blocked, reported หรือ takedown records
- Client ไม่สามารถเปลี่ยน rightsStatus หรือ publicationStatus เป็น approved/public ได้
- ทุกการเผยแพร่มีสิทธิ์และ audit record ที่ตรวจสอบย้อนหลังได้
- OCR ไม่เติมข้อมูลที่ไม่แน่ใจโดยไม่มีการระบุ
- แก้ไข OCR แล้วคงประวัติการแก้ไขตามนโยบาย
- Report ทำให้เกิด case ที่ติดตามได้และมีผู้รับผิดชอบ
- Takedown ทำให้ public projection และ cache/search index ถูกจำกัดตามขั้นตอน
- ทดสอบ Firebase Auth, Storage Rules, Firestore Rules, concurrent upload, duplicate files, offline retry, deletion, backup/restore และ mobile browsers
- ไม่กระทบเพลง, Setlists, login และ cloud sync ที่มีอยู่เดิม

## 13. สถานะการพัฒนา

- เอกสารนี้เป็น design specification เท่านั้น
- ยังไม่ได้เพิ่ม upload UI, OCR pipeline, backend, Firestore/Storage rules, moderation console หรือ public library code
- ยังไม่ได้ทดสอบกับภาพเพลงจริงหรืออุปกรณ์
- ทำงานใน branch `v9-development` เท่านั้น; ห้าม deploy หรือ merge ไป `main` จนกว่าจะผ่าน release gates
