# รายงานผลการปฏิบัติ Workshop บทที่ 4 (CS34204 — Revised)

**รายวิชา**: CS34204 การเขียนโปรแกรมคอมพิวเตอร์ขั้นสูง  
**หัวข้อ**: จัดการและประมวลผลคะแนนด้วย Array, Collection และ String (W01–W16)  
**เอกสารอ้างอิง**: `CS34204_Ch04_Workshop_Revised.pdf`  
**สภาพแวดล้อมทดสอบ**: .NET SDK `10.0.405` (Target Framework `net8.0`), Python `3.15.2`

---

## 1. สรุปผลการตรวจสอบอัตโนมัติ (`verify.py`)
จากการรันคำสั่ง `python 04_TestCases/verify.py` เพื่อคอมไพล์และทดสอบทุกโปรเจกต์ตาม `ExpectedOutput.txt` และ `04_TestCases/TestCases.json`:
- **จำนวนการทดสอบทั้งหมด**: 34 รายการ
- **ผลการทดสอบ**: **PASS ทั้งหมด 34/34 รายการ** (`04_TestCases/runtime_report.json`)

| ขั้นตอน | โฟลเดอร์โปรเจกต์ | เนื้อหาหลัก | ผลรัน | ภาพหน้าจอ |
| :--- | :--- | :--- | :--- | :--- |
| W01 | `01_Starter` | ตรวจสอบ .NET SDK และรัน Starter | PASS | `screenshots/W01_Starter.png` |
| W02 | `02_StageCode/W02` | แก้ไขข้อความแสดงผลครั้งแรก (`Chapter 04 Workshop`) | PASS | `screenshots/W02.png` |
| W03 | `02_StageCode/W03` | ประกาศอาร์เรย์ 1 มิติ, `Length`, วนซ้ำด้วย `for` | PASS | `screenshots/W03.png` |
| W04 | `02_StageCode/W04` | แก้ไขค่าสมาชิกอาร์เรย์และวนซ้ำด้วย `foreach` | PASS | `screenshots/W04.png` |
| W05 | `02_StageCode/W05` | ตรวจอาร์เรย์ว่าง, คำนวณผลรวมและค่าเฉลี่ย (`F2`) | PASS | `screenshots/W05.png` |
| W06 | `02_StageCode/W06` | หาค่าสูงสุด (`Max`) และต่ำสุด (`Min`) | PASS | `screenshots/W06.png` |
| W07 | `02_StageCode/W07` | ค้นหาแบบ Linear Search, `Clone()`, `Array.Sort()` | PASS | `screenshots/W07.png` |
| W08 | `02_StageCode/W08` | อาร์เรย์ 2 มิติ (`int[,]`), `GetLength(0/1)`, Nested Loop | PASS | `screenshots/W08.png` |
| W09 | `02_StageCode/W09` | อาร์เรย์ซ้อน (`int[][]` Jagged Array) และตรวจแถวว่าง | PASS | `screenshots/W09.png` |
| W10 | `02_StageCode/W10` | `List<int>`, `Add()`, `AddRange()`, `Insert()` | PASS | `screenshots/W10.png` |
| W11 | `02_StageCode/W11` | `Remove()`, `RemoveAt()`, `Contains()`, `IndexOf()`, `Sort()` | PASS | `screenshots/W11.png` |
| W12 | `02_StageCode/W12` | แปลง `Array` เป็น `List` และกลับเป็น `ToArray()` | PASS | `screenshots/W12.png` |
| W13 | `02_StageCode/W13` | จัดรูปแบบสตริง (`Trim`, `Replace`, `ToUpper`, `Substring`, `Equals`) | PASS | `screenshots/W13.png` |
| W14 | `02_StageCode/W14` | `Split(',')`, `int.TryParse()`, `string.Join(" | ", ...)` | PASS | `screenshots/W14.png` |
| W15 | `02_StageCode/W15` | โปรแกรมประมวลผลคะแนนฉบับสมบูรณ์ (10 กรณี) | PASS (10/10) | `screenshots/W15.png` |
| W16 | `03_Completed` | ทดสอบกรณีปกติ, ขอบเขต และข้อมูลผิดพลาด | PASS (10/10) | `screenshots/W16_TestCases.png` |

---

## 2. ตารางผลการทดสอบกรณีศึกษา W16 (`03_Completed`)

| กรณี | ข้อมูลนำเข้า (`Scores`) | Valid / Invalid | Sum | Average | Max / Min | ผลลัพธ์ |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Case 01 | `75,82,68,90,79` | 5 / 0 | 394 | 78.80 | 90 / 68 | PASS |
| Case 02 | `80,90,abc,70` | 3 / 1 | 240 | 80.00 | 90 / 70 | PASS |
| Case 03 | `100,105,-5,50` | 2 / 2 | 150 | 75.00 | 100 / 50 | PASS |
| Case 04 | `0,100` | 2 / 0 | 100 | 50.00 | 100 / 0 | PASS |
| Case 05 | `abc,xyz` | 0 / 2 | — | No valid scores. | — | PASS |
| Case 06 | `75, 82, 90` | 3 / 0 | 247 | 82.33 | 90 / 75 | PASS |
| Case 07 | `80,,90` | 2 / 1 | 170 | 85.00 | 90 / 80 | PASS |
| Case 08 | `80,80,80` | 3 / 0 | 240 | 80.00 | 80 / 80 | PASS |
| Case 09 | `95` | 1 / 0 | 95 | 95.00 | 95 / 95 | PASS |
| Case 10 | *(empty)* | 0 / 1 | — | No valid scores. | — | PASS |

---

## 3. ข้อสังเกตสำคัญจาก Checkpoint
- **Array vs List**: อาร์เรย์มีขนาดคงที่ (`Length`) ส่วน `List<T>` สามารถเพิ่ม/ลบสมาชิกได้ตลอดเวลา (`Count`)
- **การหารค่าเฉลี่ย**: ต้องแปลงตัวตั้งเป็น `(double)sum` ก่อนหาร มิฉะนั้น C# จะหารแบบจำนวนเต็ม (เช่น `394 / 5` ได้ `78` แทน `78.80`)
- **การคัดลอกและเรียงลำดับ**: ใช้ `Clone()` หรือ `ToArray()` สร้างสำเนาก่อน `Array.Sort()` เพื่อไม่ให้กระทบข้อมูลต้นฉบับ
- **การตรวจสอบข้อมูล**: ใช้ `int.TryParse()` คู่กับช่วง `0–100` และตรวจสอบ `scores.Count == 0` ก่อนอ่าน `scores[0]` หรือคำนวณค่าเฉลี่ยเพื่อป้องกันข้อผิดพลาดขณะรัน
