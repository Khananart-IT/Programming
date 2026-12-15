## บทที่ 6 การเช็คเงื่อนไข (If - Else)
### 1.โครงสร้างการใช้ if-else จะเป็นดังนี้

ถ้า... (if)

    if (condition) { ... }

หรือถ้า... (else if)

    else if (condition) { ... }

ถ้าไม่เข้าเงื่อนไขไหนเลย... (else)

    else { ... }

**ข้อสังเกต: ใน C# เงื่อนไขต้อง ใส่วงเล็บ ( ) เสมอ และคำสั่งที่จะให้ทำต้อง ใส่ไว้ในปีกกา { }**

### 2.เครื่องหมายเปรียบเทียบที่ใช้บ่อย (Comparison Operators)

**$\color{orange}{\text{==}}$** เท่ากับ (เช็คว่าเท่ากันไหม), **$\color{orange}{\text{!=}}$** ไม่เท่ากับ

**$\color{orange}{\text{>}}$** มากกว่า, **$\color{orange}{\text{<}}$** น้อยกว่า

**$\color{orange}{\text{>=}}$** มากกว่าหรือเท่ากับ, **$\color{orange}{\text{<=}}$** น้อยกว่าหรือเท่ากับ

### ตัวอย่างการใช้งานใน C#

    using System;

    class Program
    {
        static void Main()
        {
            Console.Write("Enter your score: ");
            int score = int.Parse(Console.ReadLine());

            if (score >= 80)
            {
                Console.WriteLine("Rank: S (Master!)");
            }
            else if (score >= 50)
            {
                Console.WriteLine("Rank: A (Passed)");
            }
            else
            {
                Console.WriteLine("Rank: F (Try Again!)");
            }
        }
    }

### 3.ตัวเชื่อมเงื่อนไข (Logical Operators)

-ในกรณีที่ต้องการเช็คหลายเงื่อนไขพร้อมกัน

และ (AND): ใช้ **&&** (ต้องจริงทั้งคู่) 

### ตัวอย่างการใช้

    if (hp > 0 && stamina > 0) 

หรือ (OR): ใช้ **||** (จริงแค่อันใดอันหนึ่งก็พอ) 

### ตัวอย่างการใช้

    if (hasKey == true || isVIP == true)
