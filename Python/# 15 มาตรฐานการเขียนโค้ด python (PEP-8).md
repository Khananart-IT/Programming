## บทที่ 15  มาตรฐานการเขียนโค้ด python (PEP-8)
PEP 8 (Python Enhancement Proposal 8) คือคู่มือมาตรฐานอย่างเป็นทางการสำหรับการเขียนโค้ด Python เพื่อให้โค้ด อ่านง่าย เป็นระเบียบ และเป็นรูปแบบเดียวกัน ไม่ว่าใครมาอ่านต่อก็เข้าใจได้ทันที **(ถึงไม่ทำตามโค้ดก็รันได้ แต่ถ้าทำตามจะดูเป็นมืออาชีพมาก)**

### 1.การตั้งชื่อ (Naming Conventions)
การตั้งชื่อให้ถูกประเภทจะช่วยให้เดาได้ทันทีว่าตัวนั้นเป็นตัวแปร ฟังก์ชัน คลาส หรือค่าคงที่

|สิ่งที่ตั้งชื่อ|รูปแบบ|ตัวอย่าง|
| -------- | -------- | -------- |
|ตัวแปร-ฟังก์ชัน|snake_case (ตัวพิมพ์เล็กคั่นด้วย _ )|total_price, calculate_area()|
|ค่าคงที่|UPPER_SNAKE_CASE (ตัวพิมพ์ใหญ่ทั้งหมด ถ้าจะคั่น คั่นด้วย _ )|MAX_RETRY = 3, PI = 3.14|
|class|PascalCase (ขึ้นต้นคำด้วยตัวพิมพ์ใหญ่)|StudentProfile, BankAccount|
|ชื่อไฟล์ / โมดูล|ตัวพิมพ์เล็กสั้นๆ (ใช้ _ ได้ถ้าจำเป็น)|utils.py, data_helper.py|

ตัวอย่างโปรแกรม:

    # ✅ ดี: ตั้งชื่อแบบ snake_case และ UPPER_SNAKE_CASE ตามความหมาย
    user_name = input("กรุณากรอกชื่อ: ")
    is_logged_in = False
    MAX_SCORE = 100

    # ❌ ไม่ดี: ใช้ตัวพิมพ์ใหญ่กับตัวแปรทั่วไป หรือชื่อไม่สื่อความหมาย
    UserName = input("กรุณากรอกชื่อ: ")
    NUMBER1 = 45  # ถ้าไม่ใช่ค่าคงที่ ควรใช้ number_1 หรือ num1

### 2.การย่อหน้าและความยาวบรรทัด (Indentation & Line Length)
1. การย่อหน้า (Indentation): ใช้ Spacebar 4 เคาะ ต่อ 1 ระดับ (ห้ามใช้ Tab ปนกับ Space)

2. ความยาวต่อบรรทัด: ไม่ควรเกิน 79 ตัวอักษร (เพื่อให้เปิดดูโค้ด 2 หน้าต่างคู่กันบนหน้าจอได้โดยไม่ต้องเลื่อนแนวนอน)

3. บรรทัดว่าง (Blank Lines):

    เว้น 2 บรรทัดว่าง ก่อนและหลังการประกาศฟังก์ชันระดับบนสุด (def) หรือคลาส (class)

    เว้น 1 บรรทัดว่าง ระหว่างเมธอดภายในคลาส หรือเพื่อแบ่งกลุ่มโค้ดที่ทำงานต่างกัน

4. บรรทัดว่างท้ายไฟล์ (Trailing Newline): ต้องกด Enter ปิดท้ายไฟล์โค้ด 1 บรรทัดว่างเสมอ (และไม่ควรเว้นเกิน 1 บรรทัด)เพื่อป้องกันการแจ้งเตือนใน Git และ Linter

ตัวอย่างโปรแกรม:

    # เว้น 2 บรรทัดว่างก่อนประกาศฟังก์ชัน
    def check_grade(score):
        if score >= 50:     # ย่อหน้า 4 เคาะ
            return "Pass"   # ย่อหน้า 8 เคาะ
        return "Fail"


    # เว้น 2 บรรทัดว่างหลังจบฟังก์ชัน ก่อนเริ่มโค้ดหลัก
    user_score = int(input("กรอกคะแนน: "))
    print(check_grade(user_score))
                            # <-- มีบรรทัดว่าง 1 บรรทัดปิดท้ายไฟล์เสมอ

### 3.การเว้นวรรค (Whitespace)
หลักการคือ เว้นวรรคให้หายใจได้ แต่ไม่เคาะมั่วจนห่างเกินไป

ตัวอย่างโปรแกรม:

    # ✅ ดี: เว้นวรรคพอดีๆ อ่านง่าย
    fruits = ["Apple", "Banana", "Orange"]
    student = {"name": "Mark", "age": 20}
    print("A", "B", "C", sep="-")              # Keyword Argument ไม่เว้นวรรครอบ =
    result = "Pass" if score >= 50 else "Fail"

    def order_coffee(menu, size="กลาง"):       # Default Parameter ไม่เว้นวรรครอบ =
        print(f"รับ {menu} ขนาด{size}")

    # ❌ ไม่ดี: เว้นวรรคในวงเล็บ หรือชิดติดกันเกินไป
    fruits = [ "Apple","Banana","Orange" ]
    student = {"name" :"Mark","age":20}
    print("A", "B", "C", sep = "-")
    def order_coffee( menu, size = "กลาง" ):
        print(f"รับ {menu} ขนาด{size}")

**ข้อยกเว้นที่จำง่าย: ไม่เว้นวรรครอบเครื่องหมาย = เมื่อใช้กำหนด Default Parameter หรือส่ง Keyword Argument เช่น print("Hi", sep="-")**

### 4.การเขียน import
เขียนแยก import 1 โมดูลต่อ 1 บรรทัด และ**วางไว้บนสุดของไฟล์เสมอ**

จัดเรียงลำดับเป็น 3 กลุ่ม (เว้น 1 บรรทัดว่างคั่นแต่ละกลุ่ม):

Standard Library (มากับ Python อยู่แล้ว)

Third-party Library (ติดตั้งเพิ่มผ่าน pip)

Local Module (ไฟล์ที่เราเขียนเองในโปรเจกต์)

    # 1. Standard Library
    import math
    import os

    # 2. Third-party Library
    import numpy as np
    import pandas as pd

    # 3. Local Module
    from my_utils import format_date

### 5.การเปรียบเทียบค่าที่แนะนำ

    # ✅ เช็ก None ให้ใช้ is / is not เสมอ
    if data is None:
        pass

    # ✅ เช็กค่า Boolean หรือค่าว่าง ไม่ต้องเทียบกับ == True / == False
    if is_active:
        pass

    if not items:  # เช็กว่า list ว่างไหม แทน len(items) == 0
        pass

    # ❌ ไม่แนะนำ
    if data == None:  # ควรเป็น if data is None:
        pass
    if is_active == True:  # ควรเป็น if is_active:
        pass
    if len(items) == 0:  # ควรเป็น if not items:
        pass

### 6.การเขียนคอมเมนต์ (Comments)
คอมเมนต์ควรอธิบาย "ทำไมถึงทำแบบนี้ (Why)" มากกว่าการแปลโค้ดตรงตัวว่าทำอะไร

เว้น 2 เคาะ ก่อนเครื่องหมาย # หากเป็นคอมเมนต์ต่อท้ายบรรทัดโค้ด (Inline Comment) และเว้น 1 เคาะหลัง # เสมอ

    def calculate_area(width, height):
        """คำนวณและคืนค่าพื้นที่สี่เหลี่ยมผืนผ้า"""  # ✅ ใช้ Docstring ไว้บรรทัดแรกในฟังก์ชัน
        return width * height


    # ❌ แบบที่ไม่แนะนำใน Python (แม้จะรันผ่าน แต่ help() และ VS Code จะมองไม่เห็น)
    # ฟังก์ชันนี้ใช้คำนวณพื้นที่สี่เหลี่ยมผืนผ้า
    def calculate_area_bad(width, height):
        return width * height

    # แบบหลายบรรทัด (สำหรับฟังก์ชันที่ซับซ้อนขึ้น)
    def check_grade(score):
        """แปลงคะแนนดิบเป็นผลการเรียน

        Args:
            score (int): คะแนนสอบ (0-100)

        Returns:
            str: คืนค่า "Pass" หากคะแนน >= 50 มิฉะนั้นคืนค่า "Fail"
        """
        # ตรวจสอบเกณฑ์คะแนนผ่านขั้นต่ำ (ตัวอย่าง Block Comment)
        if score >= 50:
            return "Pass"
        return "Fail"

**Block Comment (ก่อนเริ่มโค้ดหรือเงื่อนไข):** วางไว้เหนือบรรทัดโค้ด โดยต้อง **ย่อหน้าให้ตรงกับโค้ดที่อธิบาย** และเว้น 1 เคาะหลัง `#` เสมอ

**Docstring (อธิบายฟังก์ชัน):** ใช้เครื่องหมาย `"""คำอธิบาย"""` วางไว้ **บรรทัดแรกข้างใน `def`** แทนการใช้ `#` แปะไว้ด้านบนฟังก์ชัน เพื่อให้ VS Code และ `help()` ดึงไปแสดงผลได้