## บทที่ 5: การรับค่าจากผู้ใช้ (Console Input)

### คำสั่งรับค่า: Console.ReadLine()

ใน Python เราใช้ input() แต่ใน C# เราจะใช้คำสั่ง Console.ReadLine();

เมื่อโค้ดวิ่งมาถึงบรรทัดนี้ โปรแกรมจะหยุดรอให้ผู้ใช้พิมพ์ข้อความลงใน Console แล้วกด Enter

### ตัวอย่างการรับชื่อผู้เล่น:

    Console.Write("Enter player name: ");
    string playerName = Console.ReadLine(); // รับข้อความมาเก็บไว้ในตัวแปร playerName

    Console.WriteLine("Hello, " + playerName + "!");

**$\color{red}{\text{จุดสำคัญ: Console.ReadLine() จะส่งค่ากลับมาเป็น string เสมอ!}}$**

ไม่ว่าผู้ใช้จะพิมพ์เลข 10 หรือข้อความ "Alex" สิ่งที่ Console.ReadLine() อ่านได้จะเป็นข้อความ (string) เสมอ

ดังนั้นถ้าเราจะรับข้อมูลตัวเลขเอาไปคำนวณ เช่น อายุ, เลเวล, หรือจำนวนเหรียญ

เราจะสามารถทำได้ด้วยวิธีการนี้:

### วิธีแปลงข้อความให้เป็นตัวเลข (Type Casting / Parsing)

แปลงเป็น int (จำนวนเต็ม):

    int age = int.Parse(Console.ReadLine());

แปลงเป็น float (ทศนิยม):

    float speed = float.Parse(Console.ReadLine());

**$\color{red}{\text{ใช้ (ชนิดตัวแปร).Parse() กับตัวแปรประเภท int และ float เสมอ}}$**
