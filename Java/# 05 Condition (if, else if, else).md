## บทที่ 5 Condition (if, else if, else)
### 1. โครงสร้างของการสร้าง condition

1.1 แบบมีเงื่อนไข Single Selection (เงื่อนไขเดียว)

    if (condition (เงื่อนไข)) {
        statement (สิ่งที่อยากให้ทำเมื่อเงื่อนไขนี้เป็นจริง);
    }

1.2 แบบมีเงื่อนไข Double Selection (สองเงื่อนไข)

    if (condition (เงื่อนไข)) {
        statement (สิ่งที่อยากให้ทำเมื่อเงื่อนไขนี้เป็นจริง);
    } else {
        statement (สิ่งที่อยากให้ทำเมื่อเงื่อนไขของ if ไม่เป็นจริง);
    }
    // โดยตัวเงื่อนไข else จะทำงานก็ต่อเมื่อเงื่อนไข if ไม่เป็นจริง

1.3 แบบมีเงื่อนไข Multiple Selection (หลายเงื่อนไข)

    if (condition (เงื่อนไข)) {
        statement (สิ่งที่อยากให้ทำเมื่อเงื่อนไขนี้เป็นจริง);
    } else if (condition (เงื่อนไข)) {
        statement (สิ่งที่อยากให้ทำเมื่อเงื่อนไขนี้เป็นจริง);
    } else {
        statement (สิ่งที่อยากให้ทำเมื่อเงื่อนไขของทั้งหมดด้านบนไม่เป็นจริง);
    }
    // โดยตัวเงื่อนไข else if จะทำงานก็ต่อเมื่อเงื่อนไข if ไม่เป็นจริงและเงื่อนไขของ else if เป็นจริง
    // เงื่อนไข else if จะมีกี่เงื่อนไขก็ได้

**โดยที่เงื่อนไข หมายถึง สิ่งใดก็ได้ที่มีค่าหรือให้ผลลัพธ์เป็น true หรือ false ได้**

### 2. ตัวดำเนินการทางเปรียบเทียบและตรรกศาสตร์
2.1 ตัวดำเนินการทางเปรียบเทียบจะประกอบไปด้วย

|ตัวดำเนินการ|ความหมาย|ตัวอย่าง|ผลลัพธ์|
| -------- | -------- | -------- | -------- |
|<|น้อยกว่า|10 < 20|true|
|>|มากกว่า|10 > 20|false|
|<=|น้อยกว่าหรือเท่ากับ|25 <= 25|true|
|>=|มากกว่าหรือเท่ากับ|25 >= 35|false|
|==|เท่ากับ|75 == 76|false|
|!=|ไม่เท่ากับ|78 != 76|true|

**เสริม! ตัวดำเนินการ <, >, <=, >= ใช้ได้กับชนิดข้อมูลตัวเลขพื้นฐาน (Primitive numeric types) ทุกตัวได้แก่ byte, short, int, long, float, double และ char (ส่วน == และ != ใช้ได้กับ boolean และข้อมูลแบบอ้างอิง/Object ด้วย แต่กรณี String ไม่แนะนำให้ใช้ == เพราะมันจะเปรียบเทียบตำแหน่งหน่วยความจำแทนข้อความ)**

2.2 ตัวดำเนินการทางตรรกศาสตร์

| ตัวดำเนินการ | ความหมาย |
| :--- | :--- |
| `!` | กลับค่าทางตรรกะ |
| `&&` หรือ `&` | and (เป็นจริงเมื่อ ทุกเงื่อนไขเป็นจริง) |
| \|\| หรือ \| | or (เป็นจริงเมื่อ มีอย่างน้อย 1 เงื่อนไขเป็นจริง) |
| `^` | Exclusive-or (XOR) (เป็นจริงเมื่อ มี 1 เงื่อนไขเป็นจริงและมี 1 เงื่อนไขเป็นเท็จ) |

ตัวอย่างโปรแกรมตัวดำเนินการเชิงเปรียบเทียบ

    public  class Main {
        public static void main(String[] args) {

            System.out.println(1 == 1);

            System.out.println('a' > 64);
            // เปรียบเทียบรหัส ASCII Code ซึ่ง 'a' มีเลข ASCII Code เป็น 97

            System.out.println('a' != 'b');

            System.out.println(true == false);

            int x = 5, y = 4;
            boolean b1 = (x != y);
            System.out.println(b1);
        }
    }
    /*
        Output: true
                true
                true
                false
                true
    */

2.3. ข้อสังเกต

หากไม่ใส่ {} หลังคำสั่ง if ขอบเขตของ if จะครอบคลุม เพียง 1 คำสั่ง (บรรทัดแรก) ถัดไปเท่านั้น ส่วนบรรทัดที่เหลือจะถือว่าอยู่นอก if และทำงานตามปกติเสมอ (ในตัวอย่างนี้ x > 10 เป็นเท็จ บรรทัดแรกจึงไม่ทำงาน)

จากตัวอย่างโค้ด:

    public  class Main {
        public static void main(String[] args) {
            int x = 10;
            if (x > 10) 
                System.out.println("Good One!"); // บรรทัดนี้จะไม่ทำงานเพราะเป็นเท็จ
                System.out.println("good TwO!"); // บรรทัดนี้จะทำงาน
            System.out.println("Good! 3"); // บรรทัดนี้จะทำงานปกติ
        }
    }
    /*
        Output: good TwO!
                Good! 3
    */


### 3. การสร้าง condition กับตัวแปรประเภท String
เนื่องจากตัวแปร String เป็นตัวแปรชนิดข้อมูลแบบอ้างอิง **จึงไม่สามารถใช้ตัวดำเนินการทางเปรียบเทียบและตรรกศาสตร์** ได้

ดังนั้นจึงต้องใช้คำสั่ง ชื่อของตัวแปร.equals(คำที่ต้องการจะเปรียบเทียบ);

ตัวอย่างโปรแกรม:

    public class checkWord {
        public static void main (String[] args) {
            String foodLike = "KFC";
            if (foodLike.equals("KFC")) {
                System.out.println("Great!");
            }
        }
    }
    // Output: Great!

### 4. การเขียนเงื่อนไขแบบซ้อนกัน (Nested-if)

ใช้ในกรณีที่:

1.ต้องการให้โค้ดเช็กเป็นลำดับขั้น เช่น ต้องผ่านเงื่อนไขนี้ก่อนจึงจะตรวจสอบเงื่อนไขนี้ต่อไป

2.กรองข้อมูลก่อนการคำนวณ เช่น เช็กว่าเป็นตัวเลข 0-100 หรือไม่

ตัวอย่างของการเขียนเงื่อนไขแบบซ้อนกัน:

    public class nestedTest {
        public static void main (String[] args) {
            int score = 55;
            boolean isExam = true;
            if (isExam) {
                if (score > 50) {
                    System.out.println("Great! You pass.");
                } else {
                    System.out.println("Better luck next time...");
                }
            } else {
                System.out.println("No score for you...");
            }
        }
    }
    // Output: Great! You pass.

### 5. การเขียนเงื่อนไขแบบเรียงต่อกัน (Sequence-if)

ใช้ในกรณีที่:

1.เมื่อหลายเงื่อนไขอาจเป็นจริงได้พร้อมกัน เช่น การตรวจสอบที่มีหลายคุณสมบัติ (กรณีผ่านมากกว่าหนึ่งเกณฑ์)

2.เมื่อแต่ละเงื่อนไขไม่เกี่ยวข้องกันโดยตรง เช่น เช็กว่าชอบกินหมูกรอบหรือไม่, ชอบดื่มนมหรือไม่, ไม่ชอบกินเบอร์เกอร์หรือไม่ โดยทั้งสามอย่างนี้อาจเป็นจริงพร้อมกัน

3.เมื่อต้องการแสดงผลหรือทำงานหลายๆอย่างไปพร้อมกัน

ตัวอย่างของการเขียนเงื่อนไขแบบเรียงต่อกัน:

    public class sequenceTest {
        public static void main (String[] args) {
            boolean likeKFC = true;
            boolean likeMilk = true;
            boolean likeBurger = false;
            if (likeKFC) {
                System.out.println("Good!");
            }
            if (likeMilk) {
                System.out.println("GOod!");
            }
            if (!likeBurger) {
                System.out.println("GOOd!");
            }
        }
    }
    /*
        Output: Good!
                GOod!
                GOOd!
    */

### 6. การใช้ switch-case สำหรับเงื่อนไข Multiple Selection
มีส่วนประกอบสำคัญดังนี้:

    switch คือ keyword ที่ใช้กำหนดนิพจน์ในวงเล็บ โดยนิพจน์นี้จะได้รับการประมวลผล 1 ครั้ง
    case คือ keyword ที่กำหนดค่าคงที่หรือค่าตัวแปรสำหรับการตรวจสอบนิพจน์ใน switch โดยค่าจะถูกเปรียบเทียบกับนิพจน์ใน switch หากตรงกันโค้ดใน case นั้นก็จะถูกประมวลผล
    break คือ เป็นคำสั่งภายใน case ที่จะออกจากคำสั่ง switch-case ทันที หากไม่ใส่ ตัว java จะทำการประมวลผลต่อไปยัง case ถัดไปจนกว่าจะพบ break หรือ switch สิ้นสุดลง
    default คือ บล็อกเสริมที่จะประมวลผลหากไม่เข้า case ข้างต้น ซึ่งคล้ายกับคำสั่ง else ในคำสั่ง if-else

ตัวอย่างโปรแกรมคำสั่ง switch-case:

    import java.util.Scanner;
    public class Main {
        public static void main(String[] args) {
            Scanner sc = new Scanner(System.in);
            int x = sc.nextInt();

            switch (x) {
            // โดยตัวแปร x ต้องเป็นตัวแปรชนิด char, byte, short หรือ int
            // ตั้งแต่ Java 7 เป็นต้นมา switch-case รองรับชนิดข้อมูล String และ enum เพิ่มเติมด้วย
            case 1: System.out.print("Value is one");
            break;
            case 2: case 3: System.out.print("Value is two or three"); 
            // สามารถเขียน case ต่อกันได้แบบนี้กรณีที่ต้องการให้การทำงานคำสั่งนี้มากกว่า 1 case
            break;
            default: System.out.print("Other");
            // ถ้าค่าของนิพจน์ไม่ตรงกับค่าใดเลยจะทำชุดคำสั่งของ default (โดย default จะมีหรือไม่มีก็ได้)
            }
        }
    }
