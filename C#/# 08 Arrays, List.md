## บทที่ 8 อาร์เรย์ (Arrays) และ ลิสต์ (Lists)

ปกติถ้าเรามีตัวแปรธรรมดา 1 ตัว มันเก็บค่าได้แค่ 1 ค่า เหมือนกล่องเล็กๆ ใส่ของได้ชิ้นเดียว:

    int hp = 100; // เก็บได้แค่เลขเดียว

แต่ถ้าต้องการตัวกล่องที่ใหญ่ขึ้น เราไม่จำเป็นต้องเขียนโค้ดหลายบรรทัดเพื่อให้โค้ดรก เราสามารถใช้ตัวแปรชุดอย่าง Array หรือ List มาช่วยได้

### 1.Array (อาร์เรย์) — กล่องล็อกขนาด fixed

แนวคิด: เหมือนถาดใส่ไข่ที่มีจำนวนช่องแน่ชัดตั้งแต่แรก เช่น ถาด 6 ช่อง คุณจะแอบเอาไข่ฟองที่ 7 ยัดใส่เพิ่มเข้าไปไม่ได้!

จุดเด่น: ทำงานเร็วมาก ประหยัดพื้นที่ความจำ

ข้อจำกัด: สร้างแล้ว เพิ่ม/ลด ขนาดไม่ได้

**$\color{red}{\text{การนับ Index (ดัชนี): ในทางโปรแกรมมิ่งเราจะเริ่มนับช่องแรกที่ 0 เสมอ (0, 1, 2, 3...)}}$**

ตัวอย่างการเขียน Array:

    // การสร้าง Array เก็บข้อความ 3 ช่อง
    string[] weapons = new string[3];

    // การใส่ข้อมูลลงในแต่ละช่อง (Index 0 ถึง 2)
    weapons[0] = "Sword";
    weapons[1] = "Bow";
    weapons[2] = "Staff";

    // หรือจะเขียนย่อๆ แบบกำหนดค่าทันทีเลยก็ได้:
    string[] potions = { "Red Potion", "Blue Potion", "Green Potion" };

    // การเรียกใช้ข้อมูล:
    Console.WriteLine(potions[0]); // จะพิมพ์ออกมาว่า "Red Potion"
    Console.WriteLine(potions[1]); // จะพิมพ์ออกมาว่า "Blue Potion"

### 2.List (ลิสต์) — กระเป๋าขยายขนาดได้

แนวคิด: เหมือนกระเป๋าเดินทางผ้ายืด ตอนแรกกระเป๋าว่างเปล่า พอเราหยิบของใส่ มันขยายช่องเพิ่มเองอัตโนมัติ พอเอาของออก มันก็หดลงเอง!

จุดเด่น: ยืดหยุ่นมาก จะ **$\color{yellow}{\text{.Add()}}$** เพิ่ม หรือ **$\color{yellow}{\text{.Remove()}}$**
ลบของกี่ชิ้นเมื่อไหร่ก็ได้

**$\color{red}{\text{ข้อควรจำ: ต้องเขียน using System.Collections.Generic; ไว้บรรทัดบนสุดของไฟล์เสมอ}}$**

### ตัวอย่างการเขียน List:

    using System;
    using System.Collections.Generic; // สำคัญมาก! ถ้าไม่มีบรรทัดนี้ จะใช้ List ไม่ได้

    class Program
    {
        static void Main()
        {
            // 1. สร้าง List ว่างๆ สำหรับเก็บ string
            List<string> inventory = new List<string>();

            // 2. การเพิ่มของเข้า List ใช้คำสั่ง .Add()
            inventory.Add("Health Potion"); // อยู่ Index 0
            inventory.Add("Magic Key");     // อยู่ Index 1
            inventory.Add("Dragon Shield"); // อยู่ Index 2

            // 3. การเช็คจำนวนของทั้งหมดใน List ใช้ .Count
            Console.WriteLine("Items in bag: " + inventory.Count); // ผลลัพธ์: 3

            // 4. การลบของออกจาก List ใช้คำสั่ง .Remove()
            inventory.Remove("Magic Key"); // ใช้กุญแจไปแล้ว ลบออก!

            // ตอนนี้ Magic Key หายไปแล้ว "Dragon Shield" จะเลื่อนขึ้นมาเป็น Index 1 แทนอัตโนมัติ!
            Console.WriteLine("New Item at Index 1: " + inventory[1]); // ผลลัพธ์: Dragon Shield
        }
    }
