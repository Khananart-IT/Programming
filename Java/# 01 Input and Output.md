## บทที่ 1 Input การรับค่าจากคีย์บอร์ด กับ Output การแสดงผล
### 1. การรับค่าจากคีย์บอร์ด (Input)
มีขั้นตอนดังนี้:

1.นำเข้า package (ชุดคำสั่งที่จำเป็น)

    import java.util.*; //ถ้า import อันนี้จะเป็นการ import ทุก Class ที่อยู่ใน package java.util
    //หรือ
    import java.util.Scanner;

2.สร้าง Object เพื่อเชื่อมต่อระหว่างคีย์บอร์ดกับโปรแกรม

ตัวอย่าง:

    Scanner sc = new Scanner(System.in);

โดยที่ sc คือ Object ที่ทำหน้าที่เป็นตัวกลางในการรับค่าคีย์บอร์ดมาสู่โปรแกรม

3.การรับค่าผ่านทางคีย์บอร์ด

จะเป็นดังนี้:

    String str = sc.nextLine(); //กรณีที่ต้องการรับค่าเป็น String "ทั้งบรรทัด" (รวมช่องว่างด้วย จนกว่าจะกด Enter)
    String str2 = sc.next(); //ใช้ได้ในกรณีที่เป็น String เช่นกันแต่จะรับข้อความแค่ 1 คำ (หยุดรับเมื่อเจอช่องว่างหรือ Enter)
    int num = sc.nextInt(); //ใช้ในกรณีที่ต้องการรับค่าเป็น Integer
    float num2 = sc.nextFloat(); //ใช้ในกรณีที่ต้องการรับค่าเป็น float
    double num3 = sc.nextDouble(); //ใช้ในกรณีที่ต้องการรับค่าเป็น double

ตัวอย่างโปรแกรม:

    import java.util.*; //import package เข้ามา

    public class Main {
        public static void main(String[] args) {

            Scanner sc = new Scanner(System.in); //สร้าง object
            String str = sc.nextLine(); //รับค่าจาก keyboard
            sc.close(); //เป็นการคืนทรัพยากรให้ระบบเพื่อป้องกัน Warning ในโปรแกรมเขียนโค้ดอย่าง VS Code หรือ Eclipse

        }
    }

**แนะนำเพิ่มเติม ถ้าต้องรับค่าคนละชนิดกันให้ใส่ sc.nextLine(); เปล่าๆ คั่น 1 บรรทัดเพื่อเคลียร์ Buffer ก่อนจะรับค่า String ด้วย nextLine() ในบรรทัดถัดไป (เฉพาะกรณีที่รับค่าตัวเลขหรือ next() มาก่อน แล้วตามด้วย nextLine())**

### 2.การแสดงผล (Output)
จะมีคำสั่งดังนี้:

    System.out.print("...");
    //ให้พิมพ์ข้อความภายในเครื่องหมายคำพูด "..." เพื่อแสดงผลออกทางจอภาพ
    System.out.println("...");
    //ให้พิมพ์ข้อความภายในเครื่องหมายคำพูด "..." เพื่อแสดงผลออกทางจอภาพ"ก่อน"แล้วจึงขึ้นบรรทัดใหม่

ตัวอย่างโปรแกรม:

    public class Main {
        public static void main(String[] args) {
            System.out.print("line 1");
            System.out.print("line 2");
            System.out.println("line 3");
            System.out.println("line 4");
        }
    }

Output ที่ได้จะเป็น:

    line 1line 2line 3
    line 4
