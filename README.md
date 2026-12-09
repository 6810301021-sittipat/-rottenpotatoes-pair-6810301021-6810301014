# Rotten Potatoes (310-2205 วิศวกรรมซอฟต์แวร์ 2/2569)

Template repository for Lab L2 (310-2205 Software Engineering, semester 2/2569).

![ci](https://github.com/6810301021-sittipat/-rottenpotatoes-pair-6810301021-6810301014/actions/workflows/ci.yml/badge.svg)

# lab kit ของ Lab L4

แตกไฟล์ `L4_lab-kit.zip` (ดาวน์โหลดจากหน้าแรกของเว็บรายวิชา) ไว้ที่ `~/Downloads` จะได้โฟลเดอร์ `~/Downloads/L4_lab-kit` ซึ่งคำสั่งในกล่องดำของสไลด์ใช้ ถ้าแตกไว้ที่อื่น ให้แก้ไข path
ในคำสั่ง หรือใช้วิธีคลิกในใบงาน อย่าวางโฟลเดอร์ของ kit ใน repository

| ไฟล์ | ใช้ในโจทย์ | เนื้อหา | ตำแหน่งที่วาง |
|---|---|---|---|
| `README_kit.md` | ทุกข้อ | ไฟล์นี้: ไฟล์ของ kit และหัวข้อในใบงานที่ต้องเปิด | ไม่ต้องคัดลอก |
| `L4_worksheet.md` | ทุกข้อ | ใบงาน: ทุกโจทย์ ทุกช่องที่ต้องเติม กล่องข้อความที่คัดลอกไปเป็นไฟล์ คำสั่ง วิธีคลิก และวิธีแก้ปัญหา | เปิดอ่านใน IntelliJ ไม่ต้องคัดลอกทั้งไฟล์ |
| `ReleasePolicy.java` | 1 | class ที่มี Javadoc ครบยกเว้นช่อง `TODO 1.k` ห้าบรรทัด และ body แบบ stub ที่ compile ได้ | `src/main/java/th/ac/cdti/rottenpotatoes/domain/` |
| `l4-testcases_sample.md` | 2b | ร่างจริงของ Claude Haiku 5.5 ต่อ prompt ข้อ 2.2 รันครั้งเดียว ไม่แก้ไข เพิ่มเพียง header สามบรรทัด บรรทัดว่าง และการขึ้นบรรทัดใหม่ท้ายไฟล์ | `docs/ai/l4-testcases.md` เฉพาะเมื่อไม่มีผู้ช่วย |
| `ReleasePolicyTest.java` | 3a | test 5 ข้อ สองข้อแรกครบ ช่อง `fail("TODO 3.k ...")` สามบรรทัด | `src/test/java/th/ac/cdti/rottenpotatoes/domain/` |
| `StringCalculatorTest.java` | 5a | test ของกฎที่ 1 ครบ กฎที่ 2 ถึง 6 เป็นบรรทัด `// TODO 5.k` | `src/test/java/th/ac/cdti/rottenpotatoes/kata/` |

## หัวข้อในใบงาน `L4_worksheet.md`

| เรื่อง | หัวข้อ |
|---|---|
| กติกาการใช้ผู้ช่วย artificial intelligence (AI) | กติกา AI ของสัปดาห์นี้ |
| คำสั่งวางไฟล์ของ kit ลงใน repository, ช่องที่ต้องเติม, ข้อควรรู้ | ข้อ 0 เตรียม |
| คำสั่งของงานทั้งหมดของ Assignment | ท้ายข้อ 10 Assignment |
| วิธีคลิกใน IntelliJ IDEA และ GitHub | วิธีคลิกใน IntelliJ IDEA และ GitHub (ท้ายใบงาน) |
| อาการ สาเหตุ และวิธีแก้ไข | วิธีแก้ปัญหา (ท้ายใบงาน) |

ทุกไฟล์ของ kit ใช้ช่องว่างธรรมดาและขึ้นบรรทัดแบบ Unix

