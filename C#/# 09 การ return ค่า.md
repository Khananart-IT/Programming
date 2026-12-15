## บทที่ 9 การ return ค่า
### กฎเหล็ก 2 ข้อของการ Return ค่าใน C#
### 1.ประเภทข้อมูลต้องตรงกันเป๊ะ!ถ้าหนูประกาศหน้าชื่อ Method ว่าจะส่งคืนค่าประเภทไหนคำสั่ง return ข้างใน ต้องคืนค่าประเภทนั้นออกมาเสมอ

เช่นกำหนดไว้เป็น int --> ต้อง return ตัวเลขจำนวนเต็ม

กำหนดไว้เป็น string --> ต้อง return ข้อความ

กำหนดไว้เป็น bool --> ต้อง return true หรือ false

กำหนด Method ไว้เป็น void ---> ห้ามคืนค่าอะไรเลย (ไม่มีคำสั่ง return หรือเขียนแค่ return; เปล่าๆ เพื่อเด้งออกจากฟังก์ชัน)

### 2.คำสั่ง return คือการ "จบงานทันที"
-เมื่อไหร่ก็ตามที่โค้ดรันมาเจอคำสั่ง return มันจะ เด้งออกจาก Method นั้นทันที โค้ดบรรทัดที่อยู่ใต้ return ลงไปจะไม่ถูกทำงานอีกเลย

### เปรียบเทียบโค้ดชัดๆ 4 รูปแบบ
รูปแบบที่ 1: แบบ void (ไม่มีการ Return)

    using System;

    class Program
    {
        // ใช้ void แปลว่า "ทำอย่างเดียว ไม่ส่งค่ากลับ"
        static void SayHello(string name)
        {
            Console.WriteLine("Hello " + name + "!");
            // ไม่ต้องมีคำสั่ง return
        }

        static void Main()
        {
            // เรียกใช้เฉยๆ ไม่ต้องสร้างตัวแปรมารับค่า
            SayHello("Alex"); 
        }
    }

รูปแบบที่ 2: แบบมี Return ค่า (ส่งค่ากลับมาใช้งานต่อ)

คราวนี้จะเปลี่ยนคำว่า void เป็น int (ชนิดข้อมูลที่จะส่งกลับ)

    using System;

    class Program
    {
        // กำหนด int ไว้หน้าชื่อ Method แปลว่า "บวกเลขเสร็จแล้ว ต้องส่ง int กลับไปน้า"
        static int AddNumbers(int a, int b)
        {
            int result = a + b;
            return result; //ส่งค่าเลขผลลัพธ์กลับไปให้คนที่เรียก!
        }

        static void Main()
        {
            // เรียกใช้ AddNumbers(5, 10) 
            // พอมันส่งค่า 15 กลับมา เราก็เอาตัวแปร sum มารับค่านั้นไว้!
            int sum = AddNumbers(5, 10);
        
            Console.WriteLine("Total: " + sum); // พิมพ์ 15
        
            // หรือเอาไปคำนวณต่อได้ทันที!
            int doubleSum = sum * 2; 
            Console.WriteLine("Double Total: " + doubleSum); // พิมพ์ 30
        }
    }

รูปแบบที่ 3: Return ค่าแบบ bool (เช็คเงื่อนไข แล้วตอบว่า "จริง" หรือ "เท็จ")

ถ้าเป็นในเกมจะใช้บ่อย เช่น เช็คว่าผู้เล่นมีเงินพอซื้อของไหม?

    using System;

    class Program
    {
        // ส่งค่ากลับเป็น bool (true / false)
        static bool CanBuyItem(int playerMoney, int itemPrice)
        {
            if (playerMoney >= itemPrice)
            {
                return true;  // ถ้าเงินพอ ส่ง true กลับไป แล้วจบฟังก์ชันทันที!
            }
            else
            {
                return false; // ถ้าเงินไม่พอ ส่ง false กลับไป
            }
        }

        static void Main()
        {
            int myMoney = 50;
            int swordPrice = 100;

            // เรียกฟังก์ชันเช็ค แล้วเอาผลลัพธ์ (true/false) ไปใส่ใน if
            if (CanBuyItem(myMoney, swordPrice) == true)
            {
                Console.WriteLine("You bought the sword!");
            }
            else
            {
                Console.WriteLine("You don't have enough money!");
            }
        }
    }

รูปแบบที่ 4: ตัวอย่างคำสั่ง return แบบหยุดการทำงานทันที (Exit Early)

บางครั้งเราใช้ return ใน void เพื่อ "ยกเลิกการทำงานกลางคัน" เวลาเกิดเหตุการณ์ที่ไม่ถูกต้อง เช่น พลังชีวิตหมดแล้ว ห้ามเดินต่อ!

    static void PlayerMove(int hp)
    {
        // ถ้า HP เหลือ 0 หรือติดลบ ให้เลิกทำทันที!
        if (hp <= 0)
        {
            Console.WriteLine("Player is dead! Cannot move.");
            return; // เจอคำสั่งนี้จะเด้งออกจาก Method ทันที บรรทัดข้างล่างจะไม่ทำ!
        }

        // ถ้า HP มากกว่า 0 ถึงจะทำงานบรรทัดนี้
        Console.WriteLine("Player moved forward!");
    }
