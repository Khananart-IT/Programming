## บทที่ 7 loop

 ### 1.loop for (นับจำนวนรอบที่แน่นอน)

 loop for นิยมใช้บ่อยที่สุดสามารถรู้ได้ว่าจะให้ทำกี่รอบ

 ### โครงสร้างของ for ใน C#

    for (จุดเริ่มต้น; เงื่อนไข; การปรับค่า)
    {
        // คำสั่งที่ต้องการให้ทำซ้ำ
    }

### ตัวอย่างการนับ 1 ถึง 5 โดยใช้ for loop:

    for (int i = 1; i <= 5; i++)
    {
        Console.WriteLine("Round: " + i);
    }

ความหมายของส่วนประกอบ:

int i = 1; --> สร้างตัวนับชื่อ i เริ่มต้นที่ 1

i <= 5; --> ทำซ้ำตราบใดที่ i ยังน้อยกว่าหรือเท่ากับ 5

i++ --> ทำเสร็จแต่ละรอบ ให้เพิ่มค่า i ขึ้นทีละ 1 (เหมือน i += 1 หรือ i = i + 1)

### 2.loop while (ทำไปเรื่อยๆ จนกว่าเงื่อนไขจะเท็จ)

-ลูป while เหมาะกับงานที่เราไม่รู้จำนวนรอบที่แน่นอน เช่น ให้ผู้เล่นเล่นเกมไปเรื่อยๆ จนกว่า HP จะเหลือ 0

### โครงสร้างของ while ใน C#

    while (เงื่อนไข)
    {
        // คำสั่งที่ต้องการให้ทำซ้ำ
    }

### ตัวอย่างการใช้ while loop:

    int hp = 3;
    while (hp > 0)
    {
        Console.WriteLine("Fighting... HP left: " + hp);
        hp--; // ลดค่า hp ทีละ 1 (เท่ากับ hp = hp - 1)
    }
    Console.WriteLine("Game Over!");

### 3.loop foreach (for - each)

เวลาเราเก็บของไว้ใน Array หรือ List การจะเอาของทุกชิ้นออกมาแสดงทีละอัน ถ้าใช้ลูป for แบบเดิม เราต้องเขียนนับ

for (int i = 0; i < inventory.Count; i++) ซึ่งแอบพิมพ์ยาวและสับสนเลข Index

C# เลยมีลูป foreach มา โดยจะเดินไปหยิบของจากกระเป๋าทีละชิ้นๆ ตั้งแต่ชิ้นแรกจนถึงชิ้นสุดท้ายให้เองอัตโนมัติ

โครงสร้างของ foreach:

    foreach ([ประเภทข้อมูล] [ชื่อตัวแปรชั่วคราว] in [ชื่อ Array หรือ List])
    {
        // ทำอะไรกับตัวแปรชั่วคราวนั้น
    }

ตัวอย่างการใช้งาน foreach:

    using System;
    using System.Collections.Generic;

    class Program
    {
        static void Main()
        {
            List<string> skillList = new List<string>();
            skillList.Add("Fireball");
            skillList.Add("Ice Blast");
            skillList.Add("Heal");

            Console.WriteLine("=== Skill Book ===");

            // อ่านว่า: สำหรับ skill (string) แต่ละอันที่อยู่ใน skillList
            foreach (string skill in skillList)
            {
                Console.WriteLine("- Learned: " + skill);
            }
        }
    }

ผลลัพธ์บนหน้าจอ:

    === Skill Book ===
    - Learned: Fireball
    - Learned: Ice Blast
    - Learned: Heal
