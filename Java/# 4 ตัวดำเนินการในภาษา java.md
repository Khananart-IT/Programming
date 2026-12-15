## บทที่ 4 ตัวดำเนินการในภาษา java
### 1.ตัวกำหนดค่า (Assignment Operator)
ในภาษา java เครื่องหมายเท่ากับ (=) ใช้สำหรับการกำหนดค่า โดยนำค่าจากทางฝั่งขวาของเครื่องหมายเท่ากับไปเก็บในตัวแปรฝั่งซ้าย

ซึ่งนิพจน์ของเครื่องหมายเท่ากับ (=) หลังทำงานเสร็จจะเป็น void ซึ่งจะเป็นตัวบ่งบอกว่า Method หรือ นิพจน์นั้นไม่มีค่าที่จะส่งกลับ(Return)

### 2.ตัวดำเนินการทางคณิตศาสตร์
ใช้สำหรับการดำเนินการทางคณิตศาสตร์ทั่วไป ซึ่งประกอบด้วย: บวก (+), ลบ (-), คูณ (*), หาร (/), หารเอาเศษ (%)

ตัวอย่างโปรแกรมสำหรับตัวดำเนินการทางคณิตศาสตร์

    public class Main {
        public static void main(String args[]) {
            int a = 10 + 7;
            System.out.println("line 1: "+a);
            a = 10 - 7;
            System.out.println("line 2: "+a);
            a = 10 * 7;
            System.out.println("line 3: "+a);
            a = 10 / 2;
            System.out.println("line 4: "+a);
        }
    }

    /*
        Output: line 1: 17
                line 2: 3
                line 3: 70
                line 4: 5
    */

เมื่อชนิดข้อมูลแต่ละชนิดมาบวกกันจะได้ชนิดข้อมูลดังนี้

    long + long = class java.lang.Long
    long + int = class java.lang.Long
    long + double = class java.lang.Double
    long + float = class java.lang.Float
    int + long = class java.lang.Long
    int + int = class java.lang.Integer
    int + double = class java.lang.Double
    int + float = class java.lang.Float
    double + long = class java.lang.Double
    double + int = class java.lang.Double
    double + double= class java.lang.Double
    double + float = class java.lang.Double
    float + long = class java.lang.Float
    float + int = class java.lang.Float
    float + double = class java.lang.Double
    float + float = class java.lang.Float

### 3.การคำนวณและการกำหนดค่า
เป็นการผสมการทำงานของตัวดำเนินการทางคณิตศาสตร์และการกำหนดค่าเข้าด้วยกันและเขียนคำสั่งในรูปแบบย่อ

|ตัวเต็ม|ตัวย่อ|
| -------- | -------- |
| a = a + 3; | a += 3; |
| a = a - 3; | a -= 3; |
| a = a * 3; | a *= 3; |
| a = a / 3; | a /= 3; |
| a = a % 3; | a %= 3; |

ตัวอย่างโปรแกรมสำหรับการคำนวณและกำหนดค่า

    public class Main {
        public static void main(String args[]) {
            int a = 10, b = 5;
            System.out.println("line 1: "+a);
            a += 4;
            System.out.println("line 2: "+a);
            a += (4+3);
            System.out.println("line 3: "+a);
            a += b-3*2;
            System.out.println("line 4: "+a);
        }
    }

    /*
        Output: line 1: 10
                line 2: 14
                line 3: 21
                line 4: 20
    */

### 4.การเพิ่ม-ลดค่า (Increment & Decrement Operator)
เป็นการใช้งานเครื่องหมาย ++ หรือ -- มีด้วยกัน 2 รูปแบบ ดังนี้

4.1 เขียนขึ้นต้นด้วยตัวแปรแล้วจึงตามด้วยเครื่องหมาย ++ หรือ --

    a++ or a--

หมายความว่า ให้นำค่าที่เก็บไว้ในตัวแปรไปใช้งานก่อนแล้วจึงดำเนินการเพิ่มหรือลดค่าในตัวแปรหนึ่ง

4.2 เขียนขึ้นต้นด้วยเครื่องหมาย ++ หรือ -- แล้วจึงตามด้วยตัวแปร

    ++a or --a

หมายความว่าให้นำค่าที่เก็บไว้ในตัวแปรไปดำเนินการเพิ่มหรือลดค่าในตัวแปรหนึ่งแล้วจึงนำไปใช้งาน

ตัวอย่างโปรแกรมสำหรับการเพิ่ม-ลดค่า

    public class Main {
        public static void main(String args[]) {
            int a = 10;
            System.out.println("line 1: "+a);
            System.out.println("line 2: "+ (a++));
            System.out.println("line 3: "+a);

            int b = 10;
            System.out.println("line 1: "+b);
            System.out.println("line 2: "+ (++b));
            System.out.println("line 3: "+b);
            
        }
    }

    /*
        Output: line 1: 10
                line 2: 10
                line 3: 11
                line 1: 10
                line 2: 11
                line 3: 11
    */

จะสังเกตได้ว่าในบรรทัดที่ 1-3 เป็นของ a ในบรรทัดที่ 2 จะแสดงผลก่อนแล้วจึงค่อยเพิ่มค่า 1 เข้าไปสังเกตได้จากการแสดงผลในบรรทัดที่ 3

และในบรรทัดที่ 4-6 ในส่วนของ b ในบรรทัดที่ 5 จะทำการเพิ่มค่าก่อนแล้วจึงแสดงผลออกมาสังเกตได้จากการแสดงผลในบรรทัดที่ 5

### 5.ลำดับความสำคัญของตัวดำเนินการ

|ลำดับ|เรียงจาก|ตัวดำเนินการ|
| -------- | -------- | -------- |
|1| ขวาไปซ้าย (R to L) |++, --, +, -, ~, !, ( )|
|2| ซ้ายไปขวา (L to R) | *, /, % |
|3| ซ้ายไปขวา (L to R) | +, - |
|4| ขวาไปซ้าย (R to L) | =, +=, -=, *=, /=, %=, <<=, >>=, >>>=, &=, ^=, '|='|

### 6.ตัวดำเนินการที่ใช้กับข้อมูลชนิด String
String เป็น object ที่มีตัวดำเนินการที่ใช้ในการเชื่อมข้อความสองข้อความเข้าด้วยกันโดยใช้เครื่องหมาย + อาทิเช่น

    String s1 = "Hello" + " World ";

เมื่อเชื่อมข้อมูลชนิด String กับตัวถูกดำเนินการที่เป็นชนิดข้อมูลอื่นๆภาษา java จะแปลงชนิดข้อมูลดังกล่าวให้เป็นชนิด String โดยอัตโนมัติ, คืนค่าเป็น String และรับค่าเป็น String เช่น

    String s1 = "This";
    String s2 = s1 + " is a test ";
    String s3 = s1 + 4;

ตัวอย่างโปรแกรมสำหรับตัวดำเนินการที่ใช้กับข้อมูลชนิด String:

    public class Main {
        public static void main(String args[]) {
            int a = 10, b = 20, c = 5;
            System.out.println(10 + 20 + 30);
            System.out.println(a + 20 + c);
            System.out.println(a + b + “30”)
            System.out.println(“a” + b + c);
            System.out.println(a + “20” + c);
            System.out.println(“a” + “b” + c);
            System.out.println(“I’m ” + (b + c));
            System.out.println(“I’m ” + b + c);
        }
    }

    /*
        Output: 60
                35
                3030
                a205
                10205
                ab5
                I'm 25
                I'm 205
    */

**เสริม ความแตกต่างระหว่าง void และ null**
คำสั่ง void และ null เป็นคำที่เกี่ยวข้องกับการ **ไม่มีค่า (No Value)** แต่มีวัตถุประสงค์ที่แตกต่างกันและใช้ในบริบทที่แตกต่างกัน

|คำสั่ง|ความหมาย|การใช้งาน|การเปรียบเทียบ|
| -------- | -------- | -------- | -------- |
|void|ถูกใช้เฉพาะในบริบทของประเภทการส่งคืน method หรือนิพจน์ จะมีความหมายว่า "จะไม่ส่งคืนค่าใดๆกลับคืน"|ใช้งานได้กับ method, นิพจน์| ไม่สามารถเปรียบเทียบกับสิ่งใดได้ เนื่องจากจะไม่ส่งคืนค่า|
|null|*เป็นค่า* ไม่ใช่ Data Type มันแสดงถึงการไม่มีค่าสำหรับ Data Type ประเภทอ้างอิง จะมีความหมายว่า "เป็นค่าเริ่มต้นสำหรับการอ้างอิงวัตถุ บ่งชี้ว่าข้อมูลอ้างอิงไม่ได้ชี้ไปที่วัตถุใดๆในหน่วยความจำ"|ใช้งานกับ การอ้างอิงวัตถุ|สามารถเแรียบเทียบการอ้างอิงวัตถุกับ "null" เพื่อดูว่าชี้ไปที่วัตถุใดๆหรือไม่|

