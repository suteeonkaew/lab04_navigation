# Lab L4 · answers.md (TH)

ชื่อ-สกุล: สุธี อ่อนแก้ว
รหัสนักศึกษา: 67114264
ลิงก์ repo: https://github.com/suteeonkaew/lab04_navigation

## Q1 · Story สู่โค้ด
แต่ละหน้าจอและลูกศรตอบ User Story ดังนี้:
- HomeScreen (S1 – See my task list): เป็นหน้าเริ่มต้นและเป็นศูนย์กลาง (Hub) แสดงรายการงานทั้งหมดจาก _tasks
- HomeScreen -> AddScreen (S2 – Add a task): กดปุ่ม + เพื่อ push ไปหน้า AddScreen แล้วรอรับออบเจกต์ Task ที่ pop กลับมาเพิ่มลงในลิสต์
- HomeScreen -> DetailScreen (S3 – Open a task, mark it done): แตะแถวงานเพื่อ push(task) ส่งข้อมูลงานเข้าไปใน DetailScreen แล้วรอรับค่า true ที่ pop กลับมาเพื่ออัปเดตสถานะเป็น Done
- ปุ่มย้อนกลับ / Back arrow (S4 – Going back never loses my list): กดกลับจาก AddScreen หรือ DetailScreen จะเป็นการ pop(null) โดยที่ HomeScreen และข้อมูล _tasks เดิมยังอยู่ครบ

ตัวอย่างลูกศรที่เลือกชี้ในโค้ด (ลูกศร S2: HomeScreen -> AddScreen):
- ฝั่ง push (ใน lib/screens/home_screen.dart):
  final task = await Navigator.push(
    context,
    MaterialPageRoute<Task>(builder: (_) => const AddScreen()),
  );
- ฝั่ง pop (ใน lib/screens/add_screen.dart):
  Navigator.pop(context, Task(t));

## Q2 · การไหลของข้อมูล
- เหตุผลที่ส่งผ่าน constructor และใช้ await: เพื่อแยกความรับผิดชอบ (Separation of Concerns) และให้ข้อมูลไหลไปในทิศทางเดียวที่ควบคุมได้ง่าย โดยให้ HomeScreen เป็นเจ้าของข้อมูล _tasks เพียงแห่งเดียว หน้า AddScreen และ DetailScreen ไม่ควรไปแก้ไขลิสต์ของหน้า Home โดยตรง แต่ทำหน้าที่เพียงรับข้อมูลที่ต้องใช้ผ่าน constructor แล้วส่งผลลัพธ์กลับผ่าน Navigator.pop() เท่านั้น ทำให้ลดความซับซ้อนและป้องกันบั๊กจากหลายหน้าจอแก้ State เดียวกัน
- ถ้าผู้ใช้กด back: ค่าที่ส่งกลับมาจาก Navigator.push() จะเป็น null
- การรับมือในโค้ด: ใน HomeScreen มีการเช็กค่าก่อนเรียก setState() เสมอ เพื่อไม่ให้เกิด error หรือแก้ข้อมูลโดยไม่ตั้งใจ
  - ใน _openAdd(): ใช้ if (!mounted || task == null) return; ทำให้ไม่เพิ่มงานใหม่
  - ใน _openDetail(): ใช้ if (!mounted || done != true) return; ทำให้ไม่เปลี่ยนสถานะงานเป็น Done

## Q3 · Lifecycle
ลำดับ log ที่แสดงใน Debug Console (วาง log จริงจากเครื่องของคุณ):
  Detail: initState
  App: paused
  Detail: dispose

- เหตุผลที่เป็นลำดับนี้:
  1. initState() ทำงานทันทีที่เปิด (push) หน้า DetailScreen ครั้งแรกเพื่อเริ่มต้น State ของหน้าจอ
  2. App: paused (onPause) ทำงานเมื่อผู้ใช้กดปุ่ม Home ทำให้แอปถูกย่อไปทำงานอยู่เบื้องหลัง
  3. dispose() ทำงานครั้งเดียวตอนที่ผู้ใช้กด Back ปิด (pop) หน้า DetailScreen เพื่อทำลาย State และคืนทรัพยากร (_app.dispose())
- สิ่งที่แอปจริงควรบันทึกใน onPause: ควรบันทึกข้อมูลสำคัญหรือสถานะชั่วคราวที่อาจหายไปหากระบบปฏิบัติการปิดแอปในเบื้องหลัง เช่น ข้อมูลในฟอร์ม/ข้อความที่ผู้ใช้กำลังพิมพ์ค้างไว้ (draft), รายการงานลงฐานข้อมูลท้องถิ่น (local storage / SharedPreferences / SQLite), หรือตำแหน่งล่าสุดที่ผู้ใช้เปิดอ่านอยู่

## ตารางทดสอบ

+-----------+---------------------------------------------+----------------------------------------+------------------------------------------------------------------+
| ประเภท    | input หรือการกระทำ                          | ผลที่คาดหวัง                           | ผลจริง                                                           |
+-----------+---------------------------------------------+----------------------------------------+------------------------------------------------------------------+
| Normal    | + -> พิมพ์ “Lab report” -> Enter            | แถวใหม่ “Lab report” สถานะ Open        | ผ่าน — มีแถว “Lab report” เพิ่มขึ้นมาในหน้า Home สถานะ Open       |
| Boundary  | + -> พิมพ์แต่ช่องว่าง -> Enter              | อยู่หน้า Add ไม่มีอะไรเพิ่ม            | ผ่าน — ยังอยู่ที่หน้า Add และไม่มีรายการใหม่ถูกเพิ่ม             |
| Failure   | + -> กดลูกศร back โดยไม่พิมพ์               | กลับ Home ลิสต์ไม่เปลี่ยน ไม่ crash    | ผ่าน — กลับหน้า Home รายการเดิมอยู่ครบ แอปไม่ crash              |
| Normal    | แตะแถว -> Mark done                         | แถวนั้นแสดง Done                       | ผ่าน — กลับหน้า Home และสถานะใต้แถวนั้นเปลี่ยนเป็น Done          |
| Lifecycle | เปิดแถว -> ปุ่ม Home -> เปิดแอปอีกครั้ง -> back | initState -> paused -> dispose         | ผ่าน — Debug Console แสดงลำดับ initState -> paused -> dispose    |
+-----------+---------------------------------------------+----------------------------------------+------------------------------------------------------------------+

## การใช้ AI
ใช้ Gemini ช่วยตรวจสอบโค้ด Flutter และจัดเรียงแนวคำตอบสำหรับ answers.md

---

# Lab L4 · answers.md (EN)

Name: 
Student ID: 
Repo link: 

## Q1 · Story to code
Which story does each screen and arrow meet? Pick one arrow on your map and point at the matching push/pop line in your code.


## Q2 · Data flow
Why does Detail get the Task by constructor, and Home `await` a result, instead of the other screens changing Home’s list? What comes back when the user presses back, and how does your code handle it?


## Q3 · Lifecycle
What order does your log show (paste the real log), why, and what should a real app save in `onPause`?


## Test table

| Type | Input or action | Expected | Actual |
|---|---|---|---|
| Normal | + → type “Lab report” → Enter | new row “Lab report”, Open |  |
| Boundary | + → type only spaces → Enter | stays on Add, nothing added |  |
| Failure | + → back arrow, nothing typed | Home, list unchanged, no crash |  |
| Normal | tap a row → Mark done | that row shows Done |  |
| Lifecycle | open a row → Home button → reopen the app → back | initState → paused → dispose |  |

## AI use
(Did you use AI? Which tool, and for what? If not, write “none”.)
