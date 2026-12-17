# AI_LOG

| Date | Who | Tool | What it produced | How it was verified | Kept or rejected |
|---|---|---|---|---|---|
|2026-11-21|Student|ChatGPT|ช่วยจัดทำ/ปรับเอกสาร README.md และเพิ่มข้อความนโยบาย AI ขั้น R0 กับ checklist|ตรวจสอบเนื้อหาและรูปแบบ Markdown ในไฟล์ README.md ด้วยตนเองก่อนนำไปใช้ ไม่ได้ใช้ผลนี้เป็นหลักฐานว่าโค้ดหรือการทดสอบผ่าน|Kept (ใช้เป็นร่างเอกสารและตรวจแก้ต่อ)|
|2026-12-01|Student|ChatGPT|ช่วยแนะนำการตรวจสอบและลบไฟล์ที่ไม่ต้องการ (Untracked files) ใน Git Repository โดยใช้คำสั่ง git clean|ตรวจสอบรายการไฟล์ด้วย git status และ git clean -n ก่อนลบ จากนั้นใช้ git clean -f และตรวจสอบผลลัพธ์อีกครั้งด้วย git status|Kept (ใช้คำแนะนำในการจัดการไฟล์ที่ไม่ต้องการ แต่ยังต้องตรวจสอบไฟล์ที่เหลือ)|
|2026-12-17|Student|claude|ร่างเมธอด findByRating และ test 2 ข้อที่ผู้สอนเขียนเลียนแบบผู้ช่วย AI|เขียน test 4 ข้อจาก Javadoc พบแดง 3 ข้อบนร่าง, ลอง mutant แล้ว <ตรวจพบ หรือ รอด>, ./mvnw -B verify เขียว|Rejected (ไม่ใช้เนื้อเมธอดและ test ที่รับรอง null) Kept (test 1 ข้อ และแนวคิด @see)|
|2026-12-17|Student|Claude|ช่วยตรวจความคืบหน้า A1 เทียบกับเอกสารผู้สอน แนะนำการแก้ git และ docs/A1.md และยกตัวอย่างแถว AI_LOG|เทียบคำแนะนำกับ PDF ของผู้สอน, ตรวจ commit ด้วย git log, รัน ./mvnw -B verify|Kept: ลำดับขั้นตอน การแก้ commit wip และรูปแบบแถว AI_LOG|
