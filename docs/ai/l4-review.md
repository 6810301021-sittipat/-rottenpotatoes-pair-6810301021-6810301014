# Review of docs/ai/l4-testcases.md
Reviewers: 6810301021-sittipat and 6810301014-lgtm. Checked against the contract in ReleasePolicy.java, its partitions and boundary values (worksheet 2.1).

| บรรทัดในร่าง | ปัญหา | ตัดสิน: แก้ ตัด เพิ่ม หรือเก็บ |
|---|---|---|
|22: TC-14|@return ของ isAllowed สัญญาเฉพาะกรณี true ร่างคาดเดา false|แก้ Contract แล้วเก็บ|
|24: TC-16|บรรทัด 24-27 ซ้ำ partition ที่มี rating|ตัด|
|34: TC-26|แม้มี rating ก็ต้อง throw NullPointerException|เก็บ|
|บรรทัดที่ 58 ถึง 77: ไม่มีกรณีนี้|@return ของ isAllowed สัญญาเฉพาะกรณี true จึงเป็นกรณีที่ contract ไม่ตัดสิน|เพิ่ม|

Kept: TC-26 ระบุว่าเมื่อ releaseDate เป็น null แม้จะมี rating ก็ต้องเกิด NullPointerException ซึ่งเป็นกรณีที่ควรเก็บไว้ เพราะทดสอบการจัดการค่า null ของวันที่ได้ถูกต้อง

Counts: แก้ 3 ตัด 23 เพิ่ม 21 เก็บ 1

Contract changed:  ที่เป็น if and only if แต่แรกเก็บ TC-14 จำนวนจึงต่าง
