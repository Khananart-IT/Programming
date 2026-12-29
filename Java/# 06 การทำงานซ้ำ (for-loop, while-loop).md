## บทที่ 6 การทำงานซ้ำ (for-loop, while-loop)
### 1. คำสั่ง for-loop
เป็นคำสั่งควบคุมการทำงานซ้ำแบบรู้จำนวนรอบตามที่เงื่อนไขกำหนด โดยโครงสร้างพื้นฐานจะประกอบไปด้วย:

    for ( start; stop; step) {
        statement
    }

1.1. การเริ่มต้น (initialization or start) คือ นิพจน์จะทํางานเพียงครั้งเดียวตั้งแต่จุดเริ่มต้นของ for-loop มักใช้เพื่อกําหนดค่าเริ่มต้นของตัวแปร loop

1.2. เงื่อนไข (condition or stop) คือ นิพจน์ที่ได้รับการประมวลผลก่อนการวนซํ้าแต่ละครั้ง หากเงื่อนไขนี้ยังเป็น true จะทำงานซ้ำต่อไป แต่ถ้าเงื่อนไขเป็น false การวนซ้ำจะสิ้นสุดลง

1.3.อัปเดต (update or step) คือ นิพจน์ที่จะประมวลผลภายหลังจากการวนซํ้าแต่ละครั้ง มักใช้เพื่ออัพเดตตัวแปร loop

ตัวอย่างการทํางานซํ้าแบบรู้จํานวนรอบและใช้ประโยชน์จาก running number:

    for (int i = 1; i < 13; i++){
        System.out.println("2 x "+ i + " = " + (2*i) );
    }
    // running number คือ ตัวแปร i

ตัวอย่างการทํางานซํ้าแบบรู้จํานวนรอบและไม่ใช้ประโยชน์จาก running number:

    double balance = 100;
    for (int i = -5; i < 5; i++) {
        balance *= 1.05;

    }
    System.out.println(balance);

โดยทั่วไปนิพจน์ start และ update สามารถมีได้มากกว่า 1 แต่มีเงื่อนไขว่า

    1.แต่ละนิพจน์จะเชื่อมด้วยเครื่องหมาย ", (comma)"

ส่วนนิพจน์ (condition หรือ stop) สามารถมีได้เพียง 1 เงื่อนไขแต่สามารถสร้าง complex condition ที่ประกอบจากเงื่อนไขย่อยได้ (เช่น `&`, `&&`, `|`, `||`, `!`, `()`)

ตัวอย่างการใช้ for-loop แบบนิพจน์ start และ step ที่สามารถมีได้มากกว่า 1 และนิพจน์เงื่อนไขเป็นแบบ Complex Condition ดังนี้:

    for (int i=0, j=0; i<4 && j < 10; i++, j+=2) {
        statement
    }

นอกจากนี้ ขอบเขตของตัวแปรของ loop ที่ประกาศและกําหนดค่าในคําสั่ง for-loop จะใช้ได้เฉพาะภายในคําสั่ง for-loop เท่านั้น

    public class Main{
        public static void main(String args[]) {
            for (int i=1; i<10; i++) {
                System.out.print(i+"  "); // ตัวแปร i จะทำงานใน loop นี้เท่านั้น
            }
            System.out.println("i = "+i); // จะเกิด error เพราะไม่มีตัวแปร i ในขอบเขตนี้
        }
    }

ตัวอย่างการใช้ for-loop แบบ Loop Infinite ดังนี้:

    for (;;) {
        // statement นี้จะทำงานตลอดไป
    }

คำสั่ง for-loop แบบ nested structure (เป็นการซ้อน for-loop ใน for-loop อีกที):

    public class Main{
        public static void main(String args[]) {
            for (int i=1; i<=3; i++) {
                for (int j=1; j<=5; j++) {
                    System.out.print('*');
                }
                System.out.println();
            }
        }
    }
    /*
        Output: *****
                *****
                *****
    */

### 2. คำสั่ง while-loop
เป็นคําสั่งควบคุมการทํางานซํ้าตามเงื่อนไขที่กําหนด *ตราบใดที่เงื่อนไขที่ระบุเป็น true* และจะหลุดออกจาก loop เมื่อเงื่อนไขเป็น false

โครงสร้างพื้นฐานจะประกอบไปด้วยรายละเอียดดังนี้:

    while (condition) {
        statement
    }

ตัวอย่างการใช้ while:

    import java.util.Scanner;
    public class Main{
        public static void main(String args[]) {
            Scanner sc = new Scanner(System.in);
            int money = sc.nextInt(); 
            while (money <= 10000) {
                money += sc.nextInt(); 
            }
        }
    }

### 3. คำสั่ง do-while
ในภาษา java do-while เป็นรูปแบบนึงของ while-loop เป็นคำสั่งที่ควบคุมการทำงานซ้ำ เรียกใช้บล็อกโค้ดซ้ำๆอย่างน้อยหนึ่งครั้ง จากนั้นจึงดำเนินการต่อไปตราบใดที่เงื่อนไขที่ระบุเป็น true

โดยมีโครงสร้างพื้นฐานดังนี้:

    do {
        statement
    } while ( condition );

และมีคุณสมบัติที่สำคัญดังนี้:

**1. รับประกันการดำเนินการ คือ ตัว statement จะทำงานก่อน 1 ครั้งแน่นอน จากนั้นจึงค่อยมาตรวจสอบเงื่อนไขของ while อีกครั้งนึง หากเป็นจริงจะทำงาน while loop ต่อ หากเป็นเท็จจะออกจาก loop**

ตัวอย่างการใช้ do while:

    import java.util.Scanner;
    public class Main{
        public static void main(String args[]) {
            Scanner sc = new Scanner(System.in);
            int money = 0; 
            do{
                money += sc.nextInt();
            }while (money <= 10000);
        }
    }

### 4. คำสั่ง break, continue
เป็นคำสั่งควบคุมการทำงานที่นิยมใช้ในกระบวนการ loop ให้มีความยืดหยุ่นมากขึ้น

4.1 คำสั่ง break

|หัวข้อ|เนื้อหา|
| -------- | -------- |
|วัตถุประสงค์| สำหรับคำสั่ง loop: ใช้เพื่อออกจากคำสั่งวนรอบปัจจุบัน, สำหรับคำสั่ง switch: ใช้เพื่อหยุดการทำงานของ switch ก่อนเวลาอันควร |
|การใช้งาน| สำหรับคำสั่ง loop: จะยุติการวนซ้ำของ loop ดังกล่าว, สำหรับคำสั่ง switch: จะออกจากคำสั่ง switch |

ตัวอย่างการใช้ break:

    for (int i = 0; i < 5; i++) {
        System.out.print("<");
        if (i == 2)
            break; // หลุดออกจาก for loop
        System.out.print(i + ">");
    }
    // Output: <0><1><

4.2 คำสั่ง continue

|หัวข้อ|เนื้อหา|
| -------- | -------- |
|วัตถุประสงค์| จะข้ามการวนซ้ำในรอบปัจจุบันของ loop และข้ามไปยังการวนซ้ำครั้งถัดไป |
|การใช้งาน| ใช้ใน loop เพื่อข้ามส่วนที่เหลือของนิพจน์ภายในการวนซ้ำของข้อมูลของรอบปัจจุบัน และตรวจสอบเงื่อนไขของลูปหรือการวนซ้ำครั้งถัดไป |

ตัวอย่างการใช้ continue:

    for (int i = 0; i < 5; i++) {
        System.out.print("<");
        if (i == 2)
            continue; // ถ้า i เท่ากับ 2 บรรทัด System.out.print(i + ">"); จะไม่ทำงาน
        System.out.print(i + ">");
    }
    // Output: <0><1><<3><4>
