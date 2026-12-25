## บทที่ 18 พื้นฐานการเขียนโปรแกรมเชิงวัตถุ (OOP: class, __init__, self)
OOP (Object-Oriented Programming) คือแนวคิดการเขียนโปรแกรมที่จัดกลุ่ม "ข้อมูล (Attributes)" และ

"คำสั่งที่ทำงานกับข้อมูลนั้น (Methods)" มาไว้ด้วยกันภายใต้ พิมพ์เขียว (Class) เพื่อนำไปสร้างเป็น ชิ้นงานจริง (Object / Instance) ที่ใช้งานแยกจากกันได้อิสระ

## ตัวอย่างโค้ดการสร้าง Class, Object ชื่อ ArrayStack

    class ArrayStack:
        """โครงสร้างข้อมูลแบบ Stack (LIFO: เข้าทีหลัง ออกก่อน)"""

        def __init__(self):
            self.size = 0
            self.data = []

        def push(self, input_data):
            """เพิ่มข้อมูลเข้าสู่ด้านบนสุดของ Stack"""
            try:
                if input_data.isdigit():
                    input_data = int(input_data)
                elif input_data.replace(".", "", 1).isdigit():
                    input_data = float(input_data)
            except (TypeError, ValueError, ArithmeticError, AttributeError):
                pass
            finally:
                self.data.append(input_data)
                self.size += 1

        def pop(self):
            """นำข้อมูลด้านบนสุดออกจาก Stack"""
            if self.data:
                self.data.pop(-1)
                self.size -= 1
            else:
                print("Underflow: Cannot pop data from an empty list")
                return

        def is_empty(self):
            """ตรวจสอบว่า Stack ว่างอยู่หรือไม่"""
            return not self.data

        def get_stack_top(self):
            """ดูข้อมูลที่อยู่ด้านบนสุดของ Stack โดยไม่ลบออก"""
            if self.data:
                return self.data[-1]
            print("Underflow: Cannot get stack top from an empty list")
            return None

        def get_size(self):
            """คืนค่าจำนวนข้อมูลทั้งหมดใน Stack"""
            return len(self.data)

        def print_stack(self):
            """แสดงผลข้อมูลทั้งหมดใน Stack"""
            print(self.data)


    def main():
        temp_stack = ArrayStack()
        stack = []
        sequence = 0

        for _ in range(int(input())):
            stack.append(ArrayStack())

        for _ in range(int(input())):
            temp_stack.push(input())

        while not temp_stack.is_empty():
            info = temp_stack.get_stack_top()
            temp_stack.pop()
            # ใช้ Modulo (%) เพื่อวนแจกข้อมูลลงแต่ละกลุ่มแบบ Round-Robin
            stack[sequence % len(stack)].push(info)
            sequence += 1

        for i in range(len(stack)):
            print(f"Group {i + 1}:", end=" ")
            print(*stack[i].data, sep=", ")
    

    if __name__ == "__main__":
        main()
    
    # เป็นธรรมเนียมมาตรฐานใน Python เพื่อป้องกันไม่ให้ฟังก์ชัน main() ถูกสั่งรันอัตโนมัติ หากไฟล์นี้ถูกนำไป import ใช้ในไฟล์อื่น

### 1. แนวคิดหลัก: Class vs Object
Class (คลาส): คือ "พิมพ์เขียว" เช่น แบบแปลนของกล่องเก็บข้อมูล ArrayStack (ตั้งชื่อแบบ PascalCase ตามมาตรฐาน PEP 8 ในบทที่ 15)

Object / Instance (ออบเจกต์): คือ "ของจริง" ที่สร้างขึ้นมาจากพิมพ์เขียวนั้น เราสามารถสร้างกี่ชิ้นก็ได้จากคลาสเดียว โดยแต่ละชิ้นจะมีข้อมูลแยกเป็นของตัวเอง

สร้าง Object จากพิมพ์เขียว ArrayStack
stack_a = ArrayStack()
stack_b = ArrayStack()

**โดย stack_a และ stack_b มีข้อมูล (data) แยกจากกัน ไม่ปนกัน**

### 2. โครงสร้างพื้นฐาน: __init__ และ self
__init__ (Constructor): เมธอดพิเศษที่จะ ทำงานอัตโนมัติทันที ที่มีการสร้าง Object ใหม่ นิยมใช้กำหนดค่าเริ่มต้นให้กับตัวแปรภายในคลาส

self: คือตัวแทนของ "Object ตัวนั้นๆ" ที่กำลังเรียกใช้งานอยู่ ใช้เพื่อระบุว่าตัวแปรหรือเมธอดนี้เป็นของ Object ตัวนี้ (ต้องใส่เป็นพารามิเตอร์ตัวแรกของทุก Method เสมอ)

    class ArrayStack:
        def __init__(self):
            # กำหนดค่าเริ่มต้น (Attributes) ประจำตัวของ Object
            self.size = 0
            self.data = []

### 3. Attributes vs Methods
ภายใน class จะประกอบด้วย 2 ส่วนหลัก:

|ส่วนประกอบ|คืออะไร|ตัวอย่างใน ArrayStack|
| -------- | -------- | -------- |
|Attributes|ตัวแปรที่เก็บ ข้อมูล/สถานะ ของ Object|self.size, self.data|
|Methods|ฟังก์ชันที่ทำงานเป็น ความสามารถ ของ Object|push(), pop(), is_empty(), get_stack_top()|
