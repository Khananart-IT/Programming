## บทที่ 2 คำสั่งพิมพ์ออกหน้าจอ (Console)
-เป็นคู่หูหลักที่เราจะใช้ในการแสดงผล มี 2 คำสั่งนี้:

### 1.Console.WriteLine("ข้อความ");

-เมื่อพิมพ์ข้อความเสร็จแล้ว "ปัดขึ้นบรรทัดใหม่" ให้ทันที (เหมือน print() ใน Python)

### 2.Console.Write("ข้อความ");

เมื่อพิมพ์ข้อความเสร็จแล้ว "แช่เคอร์เซอร์ไว้ที่เดิม" ไม่ขึ้นบรรทัดใหม่ (เหมือน print(..., end="") ใน Python)

### ตัวอย่างการทำงาน:

    Console.Write("Welcome ");
    Console.Write("to ");
    Console.WriteLine("My Arcade Game!");
    Console.WriteLine("Let's start!");

ผลลัพธ์ที่ได้ทางหน้าจอ:

    Welcome to My Arcade Game!
    Let's start!
