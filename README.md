# Rotten Potatoes (310-2205 วิศวกรรมซอฟต์แวร์ 2/2569)

Template repository for Lab L2 (310-2205 Software Engineering, semester 2/2569).

![ci](https://github.com/6810301021-sittipat/-rottenpotatoes-pair-6810301021-6810301014/actions/workflows/ci.yml/badge.svg)

# lab kit ของ Lab L3 (6 ไฟล์)

แตก `L3_lab-kit.zip` ไว้ในโฟลเดอร์ Downloads จะได้ `~/Downloads/L3_lab-kit` ซึ่งคำสั่งในกล่องดำของสไลด์ใช้ ถ้าแตกไว้ที่อื่นให้แก้ path
ในคำสั่ง หรือใช้วิธีคลิกใน IntelliJ ท้ายไฟล์นี้ (ผู้สอนสร้าง zip ในโฟลเดอร์ W03 ด้วย `cp -R <โฟลเดอร์ kit> L3_lab-kit && zip -r L3_lab-kit.zip L3_lab-kit`)

| ไฟล์ | ใช้ในโจทย์ | คืออะไร | ไปอยู่ที่ไหน |
|---|---|---|---|
| `L3_worksheet.md` | ทุกข้อ | ใบงาน: ทุกโจทย์ ทุกช่องที่ต้องเติม และกล่องข้อความที่คัดลอกไปเป็นไฟล์ | เปิดอ่านใน IntelliJ ไม่ต้องคัดลอกทั้งไฟล์ |
| `pom_cucumber.xml` | เตรียม | `pom.xml` ของ template ที่เพิ่ม Cucumber 8.0.4 แล้ว | แทน `pom.xml` ทั้งไฟล์ |
| `l3-draft_sample.md` | 2 | ร่างจริงของ Claude Haiku 5.5 (24 พฤศจิกายน 2569 รันครั้งเดียว ไม่แก้ เพิ่มเพียง header สามบรรทัดและการขึ้นบรรทัดใหม่ท้ายไฟล์) ต่อ prompt ข้อ 2.1 กับ intent ตัวอย่างของรายวิชา | `docs/ai/l3-draft.md` เฉพาะคู่ที่ไม่มีผู้ช่วย |
| `movie_filter.feature` | 5 | feature ของบัตรใบที่ 1 ที่มีช่อง `# TODO 5.k` ห้าบรรทัด | `src/test/resources/features/` |
| `MovieSteps.java` | 6 | step definitions ที่มีช่อง `PendingException("TODO 6.k ...")` ห้าบรรทัด | `src/test/java/th/ac/cdti/rottenpotatoes/acceptance/` |
| `README_kit.md` | ทุกข้อ | ไฟล์นี้: คำสั่งวางไฟล์ วิธีคลิก และวิธีแก้ปัญหา | ไม่ต้องคัดลอก |

## คำสั่งที่วางไฟล์ของ kit ลงใน repository

แต่ละไฟล์วางในโจทย์ที่ใช้ ไม่วางพร้อมกันตอนเริ่ม เพราะถ้ามี `MovieSteps.java` ก่อนโจทย์ 5 ผลของ red จะเป็น pending แทน undefined
และไฟล์นั้นจะติดไปใน commit ของ red

```bash
cp ~/Downloads/L3_lab-kit/pom_cucumber.xml pom.xml                                   # เตรียม
mkdir -p docs/ai
cp ~/Downloads/L3_lab-kit/l3-draft_sample.md docs/ai/l3-draft.md                     # โจทย์ 2 เฉพาะคู่ที่ไม่มีผู้ช่วย
mkdir -p src/test/resources/features
cp ~/Downloads/L3_lab-kit/movie_filter.feature src/test/resources/features/          # โจทย์ 5
cp ~/Downloads/L3_lab-kit/MovieSteps.java src/test/java/th/ac/cdti/rottenpotatoes/acceptance/   # โจทย์ 6
```

ไฟล์อื่นสร้างใน IntelliJ จากกล่องในใบงาน: `src/test/resources/junit-platform.properties` (ข้อ 0.1), `docs/intent/movie-filter.md` (ข้อ 1),
`docs/ai/l3-prompt.txt` (ข้อ 2.1 ตามด้วย intent), header ของ `docs/ai/l3-draft.md` (ข้อ 2.2), `docs/ai/l3-review.md` (ข้อ 2.3),
`RunCucumberTest.java` (ข้อ 5) และ `docs/L3.md` (ข้อ 10) ส่วน `movie_sort.feature` และ step ของบัตรใบที่ 2 คู่เขียนเอง (ข้อ 7)

## ช่องที่ต้องเติม

- ในใบงาน: `[[เติม n.k: ...]]` แทนทั้งวงเล็บด้วยคำตอบ ส่วน `<A>`, `<B>`, `<issue>` และ `<...>` อื่นคือข้อมูลของคู่เอง
- ใน `movie_filter.feature`: บรรทัด `# TODO 5.k ...` แทนทั้งบรรทัดด้วย step หนึ่งบรรทัด ย่อหน้า 4 ช่องเท่าเดิม
- ใน `MovieSteps.java`: บรรทัด `throw new io.cucumber.java.PendingException("TODO 6.k ...");` แทนทั้งบรรทัดด้วยโค้ดของ method นั้น
- ตรวจว่าไม่เหลือช่อง: IntelliJ เมนู Edit, Find, Find in Files ค้นคำว่า `TODO` และ `[[เติม` ใน docs และ src ต้องไม่พบ

## ข้อควรรู้

- คัดลอกโค้ดจากใบงานหรือจากไฟล์ของ kit เท่านั้น ช่องว่างหน้าบรรทัดในกล่องโค้ดของสไลด์เป็น non-breaking space javac จึงแจ้ง
  `illegal character: '\u00a0'`
- พิมพ์หรือคัดลอกเฉพาะข้อความหลัง `$ ` ในกล่องดำ อย่าคัดลอกบรรทัดผลลัพธ์ และแทน `<issue>` ด้วยเลขจริงก่อนกด Enter
- บน Windows พิมพ์ `.\mvnw.cmd` แทน `./mvnw` ทุกครั้ง คำสั่งที่มี `&&` ให้แยกเป็นสองคำสั่ง หรือใช้หน้าต่าง Commit ของ IntelliJ
- `pom_cucumber.xml` ต่างจาก `pom.xml` ของ template 18 บรรทัด: บรรทัด 16 (`cucumber.version`) และบรรทัด 24 ถึง 40 (dependency
  `cucumber-java`, `cucumber-junit-platform-engine` และ `junit-platform-suite` ขอบเขต test) ถ้าคู่เคยแก้ `pom.xml` เอง ให้วางเฉพาะบรรทัดเหล่านี้
  ในตำแหน่งเดียวกัน แล้วกด Load the changes ของ IntelliJ
- บรรทัด `Prompt: kit s19 prompt + kit s17 intent` ใน `l3-draft_sample.md` อ้างชื่อไฟล์ของ kit ฉบับก่อน: s19 คือ prompt ข้อ 2.1 ของใบงาน
  และ s17 คือ intent ตัวอย่างในเฉลยโจทย์ 1 ไฟล์ไม่ได้แก้ เพราะต้องตรงกับร่างในเฉลยทุกไบต์ ร่างนี้ตอบ intent ตัวอย่าง จึงตรวจเทียบทั้งสองฉบับ

## วิธีคลิกใน IntelliJ IDEA และ GitHub

ชื่อเมนูตาม IntelliJ IDEA Help 2026.3 และ GitHub Docs ที่อ่านเมื่อ 16 พฤศจิกายน 2569 ขั้นตอนบน GitHub ยังไม่ได้รันจริง

| ขั้น | วิธีคลิก |
|---|---|
| Issue (เตรียม) | repository คู่ แท็บ Issues, New issue (ถ้ามีหน้าเลือก template กด Open a blank issue), Title คือ `Filter movies by rating`, Submit new issue จดเลขหลัง # |
| branch (เตรียม) | widget ชื่อ branch บนหัวหน้าต่าง เลือก main แล้ว Checkout, Git แล้ว Pull, widget อีกครั้ง New Branch พิมพ์ `story/<issue>-movie-filter` ติ๊ก Checkout branch แล้ว Create |
| ไฟล์ใหม่ | คลิกขวาโฟลเดอร์ เลือก New, File (พิมพ์ path ที่มี / ได้ เช่น `docs/intent/movie-filter.md`) หรือ New, Directory และ New, Package |
| class ใหม่ | คลิกขวา package `acceptance` เลือก New, Java Class ลบบรรทัดที่ IntelliJ สร้าง แล้ววาง |
| commit | หน้าต่าง Commit แถบซ้าย ติ๊กเฉพาะไฟล์ของ commit นั้น พิมพ์ข้อความตามสไลด์ แล้วกด Commit (ยังไม่ Push) |
| push (โจทย์ 7) | Git, Push กด Push ครั้งแรกของ branch IntelliJ ตั้ง upstream ให้เอง |
| B ดึง branch (โจทย์ 7) | widget ชื่อ branch กดไอคอน Fetch ใน Remote Branches เลือก `origin/story/<issue>-movie-filter` แล้ว Checkout |
| แก้คำอธิบาย Issue (โจทย์ 3) | เปิด Issue เมนูสามจุดของคำอธิบาย Edit วางสามบรรทัด Connextra ของใบที่ 1 แล้ว Update comment |
| pull request (โจทย์ 8) | แถบเหลือง had recent pushes กด Compare & pull request ตรวจ base เป็น main ใส่ title และคำอธิบายจากใบงานข้อ 8 แล้ว Create pull request |
| review (โจทย์ 8) | A แท็บ Files changed กดเครื่องหมายบวกที่บรรทัด พิมพ์ความเห็น Start a review แล้ว Review changes, Approve, Submit review |
| merge (โจทย์ 8) | เมื่อ All checks have passed B กด Merge pull request, Confirm merge, Delete branch แล้วทั้งสองเครื่อง Checkout main และ Pull |

## วิธีแก้ปัญหา

| อาการ | สาเหตุ | วิธีแก้ |
|---|---|---|
| Tests run: 15 และไม่มีบรรทัด Running ...RunCucumberTest | อยู่บน main หรือชื่อ class ไม่ลงท้ายด้วย Test | `git branch --show-current` ต้องแสดง branch ของ story และชื่อ class ต้องเป็น RunCucumberTest |
| Fatal error compiling: error: release version 25 not supported | Maven ใช้ JDK ที่เก่ากว่า 25 | ตั้ง JDK 25 แล้วตรวจด้วย `java -version` ตามใบงานข้อ 0 |
| TestEngine with ID 'junit-platform-suite' failed to discover tests และ Tests run: 0 | ขาด cucumber-junit-platform-engine | ใช้ `pom_cucumber.xml` |
| package org.junit.platform.suite.api does not exist | ขาด junit-platform-suite | ใช้ `pom_cucumber.xml` |
| NoTestsDiscoveredException: Suite [...RunCucumberTest] did not discover any tests | โฟลเดอร์ไม่ชื่อ features หรืออยู่นอก src/test/resources | ย้ายไฟล์ไป `src/test/resources/features` |
| UndefinedStepException ทั้งที่มี MovieSteps แล้ว | cucumber.glue สะกดผิด หรือ package ของ MovieSteps ไม่ตรง cucumber.glue | ตรวจว่า `src/test/resources/junit-platform.properties` มีบรรทัด `cucumber.glue=th.ac.cdti.rottenpotatoes.acceptance` ตรงตามใบงานข้อ 0.1 และ MovieSteps อยู่ใน package `th.ac.cdti.rottenpotatoes.acceptance` |
| ผลการรันไม่มีบรรทัด ✔ หรือ ■ เลย แม้ build เขียว | ไม่มี `junit-platform.properties` หรือไม่มีบรรทัด `cucumber.plugin=pretty` | สร้างไฟล์ตามใบงานข้อ 0.1 |
| DuplicateStepDefinitionException: Duplicate step definitions in ... | วาง method ที่มี expression เดียวกันสองครั้ง | ลบ method ที่ซ้ำ |
| step บางบรรทัด ■ แม้มี method แล้ว | ถ้อยคำใน feature กับใน annotation ต่างกันแม้ตัวเดียว | แก้ถ้อยคำใน feature ตามเฉลย |
| ■ พร้อมข้อความ TODO 6.1 และ Pending ในผลการรัน | ยังมีบรรทัด PendingException ที่ไม่ได้เติม | เติมทุกบรรทัด TODO 6.k |
| ✘ พร้อม Multiple matching step definitions found | ประโยคตรงกับ step definition มากกว่าหนึ่งตัว | ลบหรือแก้ expression ที่ซ้อนกัน |
| IllegalArgumentException: unknown rating: PG13 | label ต้องตรงกับที่พิมพ์บนโปสเตอร์ | ใช้ "PG-13" และ "NC-17" |
| Method name 'a_movie_...' must match pattern '^[a-z][a-z0-9][a-zA-Z0-9_]*$'. [MethodName] | ใช้ชื่อ method จาก snippet | ใช้ชื่อแบบ camelCase เช่น addMovieToTheCatalog |
| illegal character: '\u00a0' | คัดลอกโค้ดจากสไลด์ | ลบแล้ววางใหม่จากใบงานหรือไฟล์ของ kit |
| เปลี่ยนชื่อไฟล์ .feature แล้ว scenario ขึ้นซ้ำ และ Tests run เกิน 19 | Maven ไม่ลบ resource เก่าใน target/test-classes | `./mvnw -B clean test` |
| push แล้วขึ้น has no upstream branch | push ครั้งแรกโดยไม่มี -u | `git push -u origin story/<issue>-movie-filter` |
| B push แล้ว 403 | B ยังไม่ได้ Accept invitation ของ repository คู่ | เปิดอีเมลเชิญ หรือ github.com/<ผู้ใช้ของ A>/<repository>/invitations |
| ไม่มีบัญชีผู้ช่วย หรือเข้าใช้ไม่ได้ | ยังไม่ได้รับสิทธิ์ หรือเครือข่ายปิด | ใช้ `l3-draft_sample.md` ตามคำสั่งของโจทย์ 2 |
| ผู้ช่วยตอบเป็นไฟล์แนบ หรือถามกลับแทนที่จะร่าง | หน้าจอแปลงคำตอบ หรือ intent สั้นเกิน | เปิดไฟล์แล้วคัดลอกทั้งหมด หรือแก้ intent แล้ว commit ส่งใหม่ เก็บทั้งสองรอบ |
| intent มีชื่อจริงหรือข้อมูลส่วนบุคคล | จดจากการสัมภาษณ์ตรง ๆ | แทนด้วยบทบาท เช่น a parent ก่อนส่ง prompt |

ลำดับ commit ผิด (แก้ได้เฉพาะก่อน push ถ้า push แล้ว ห้ามแก้ประวัติ ให้เขียนใน `docs/L3.md` ว่าเกิดอะไรขึ้น):

```bash
# intent กับร่างอยู่ใน commit เดียวกัน
git reset --soft HEAD~1
git restore --staged docs/ai
# ร่าง commit ก่อน intent ในสอง commit ที่เป็นสอง commit ล่าสุดของ branch
git reset --soft HEAD~2
git restore --staged docs/ai
# จากนั้น commit intent ตามเฉลยโจทย์ 1 แล้ว commit docs/ai ตามเฉลยโจทย์ 3
```

## งานนอกคาบ

ทีม (product owner ทำข้อ 1 ถึง 6 ทุกคนในทีมทำข้อ 7 และ 8):
1. repository `rottenpotatoes-spring` ขององค์กรรายวิชา (ลิงก์ใน Moodle) กด Use this template แล้ว Create a new repository ตั้งชื่อ
   `se-team-<เลขทีมสองหลัก>` เลือก Public แล้ว Create repository from template
2. Settings, Collaborators, Add people เพิ่มสมาชิกทีละคน สมาชิกกด Accept invitation จากอีเมล
3. รูปโปรไฟล์, Your profile, Projects, New project แบบ Table ตั้งชื่อ `SE-<ชื่อทีม>`
4. ใน table view กด + ที่หัวคอลัมน์ขวาสุด New field ชื่อ Stage แบบ Single select option Icebox, Backlog, Started, Finished, Delivered,
   Accepted แล้ว New field ชื่อ Iteration แบบ Iteration เริ่มวันที่มีคาบสัปดาห์ที่ 3 ยาว 3 weeks เปลี่ยนชื่อรอบแรกเป็น It-0 ใน Settings ของ project
5. New view, Layout เป็น Board, Column field เป็น Stage แล้ว Settings, Manage access เชิญสมาชิก role Write และผู้สอน role Read
6. ใน repository ของทีม Issues, Labels, New label สร้าง points:1, points:2, points:3 และ points:5
7. สัมภาษณ์ customer proxy จดคำถามและคำตอบเป็นตารางแบบโจทย์ 1 ไม่จดชื่อจริงหรือข้อมูลส่วนบุคคล แล้วเขียน
   `docs/intent/product.md` จากกล่องข้อ 1 ของใบงาน commit ก่อนร่างด้วยข้อความ `docs: product intent, written before any draft`
   ถ้าให้ผู้ช่วยร่าง ใช้ prompt ข้อ 9.1 เก็บ `docs/ai/backlog-prompt.txt`, `docs/ai/backlog-draft.md` และตรวจลง `docs/ai/backlog-review.md`
8. แต่ละเรื่องที่ customer proxy ยืนยันเป็น Issue ตามกล่องข้อ 9.2 ติด label points:n เพิ่มเข้า project ตั้ง Stage และ Iteration แล้วลากเรียงตามคุณค่า

คู่ ส่งภาพและ `docs/L3.md` (B ทำบนเครื่อง B):

```bash
git switch main
git pull
git switch -c docs/l3
mkdir -p docs/lofi
# วางภาพ 4 ไฟล์ใน docs/lofi/ และสร้าง docs/L3.md จากกล่องข้อ 10 ของใบงานแล้ว
git add docs
git commit -m "docs: L3 photos and passport"
git push -u origin docs/l3
```

แล้วเปิด pull request ชื่อ `L3 photos and passport` ให้ A review และ Approve แล้ว B merge และทั้งสองเครื่อง pull main

## สำหรับผู้สอนและผู้ช่วยสอน

- เฉลยอยู่ใน `W03/instructor/l3-solution` ไม่แจกนักศึกษา ทั้งไฟล์ ผลการรัน และการตรวจร่างทั้ง 27 แถว
- Tests run ที่ต้องเห็น: เตรียม 15 เขียว, โจทย์ 5 red 17 (Errors 2), โจทย์ 6 pending 17 (Errors 2) แล้ว green 17,
  โจทย์ 7 red 19 (Errors 2) แล้ว green 19, โจทย์ 8 `./mvnw -B verify` บน main ทั้งสองเครื่อง 19 และ 0 Checkstyle violations
- คำตอบของ customer proxy ต่อคำถามที่ค้าง (rating ที่เลือก, เมื่อไม่มีหนัง, ความหมายของ newest, การเรียงอื่น) อยู่ในบันทึกของสไลด์
  โจทย์ 1 และเฉลยโจทย์ 3 ผู้สอนหรือผู้ช่วยสอนตอบในบทบาท customer proxy ตามบันทึกนั้น
- ถ้าเวลาไม่พอ ให้คู่ทำโจทย์ 8 ให้เสร็จก่อนออกจากห้อง เพราะ review และ merge ต้องทำพร้อมกันสองคน

ทุกไฟล์ของ kit ใช้ช่องว่างธรรมดาและขึ้นบรรทัดแบบ Unix ตรวจด้วย `build-src/check_lab_kit.py` ของผู้สอน
