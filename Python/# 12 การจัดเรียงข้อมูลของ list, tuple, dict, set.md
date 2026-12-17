## บทที่ 12 การจัดเรียงข้อมูลของ list, tuple, dict, set
การจัดเรียงข้อมูล (Sorting) ใน Python มีเครื่องมือหลัก 2 ตัวคือ sorted() (ฟังก์ชันที่ใช้ได้กับทุกโครงสร้างข้อมูลและสร้างข้อมูลชุดใหม่)
และ .sort() (เมธอดที่ใช้ได้เฉพาะ List เพื่อเรียงทับข้อมูลเดิม)

### 1.ความแตกต่างระหว่าง .sort() และ sorted()

|คุณสมบัติ|list.sort()|sorted(iterable)|
| :--------: | :--------: | :--------: |
|ใช้กับอะไรได้บ้าง|ใช้กับ list เท่านั้น|ใช้ได้กับ ทุกตัว (List, Tuple, Dict, Set, String)|
|ผลลัพธ์ที่ได้|แก้ไขทับตัวแปรเดิม (In-place) คืนค่า None|สร้าง List ชุดใหม่ เสมอ (ตัวแปรเดิมไม่เปลี่ยน)|
|พารามิเตอร์เสริม|reverse=True, key=...|reverse=True, key=...|

### 2.การเรียงข้อมูลใน List
List เป็นตัวเดียวที่เลือกใช้ได้ทั้ง .sort() และ sorted()

    nums = [40, 10, 50, 20, 30]

    # 1. ใช้ sorted() -> สร้าง List ใหม่ (nums เดิมไม่เปลี่ยน)
    new_nums = sorted(nums)                 # [10, 20, 30, 40, 50]
    desc_nums = sorted(nums, reverse=True)  # [50, 40, 30, 20, 10] (มากไปน้อย)

    # 2. ใช้ .sort() -> แก้ไขทับตัวแปร nums เดิมทันที
    nums.sort()
    print(nums)  # [10, 20, 30, 40, 50]

*ข้อควรระวัง: ห้ามเขียน nums = nums.sort() เพราะเมธอด .sort() คืนค่า None จะทำให้ข้อมูลในตัวแปร nums หายทั้งหมด*

### 3.การเรียงข้อมูลใน Tuple และ Set
เนื่องจาก Tuple แก้ไขค่าไม่ได้ (Immutable) และ Set ไม่มีลำดับ (Unordered) ทั้งคู่จึง ไม่มีเมธอด .sort() ต้องใช้ฟังก์ชัน sorted() เท่านั้น และ ผลลัพธ์ที่ได้จะเป็น List เสมอ (หากอยากได้กลับเป็นชนิดเดิมต้องครอบด้วย tuple() หรือ set())

    # 1. การเรียง Tuple
    t = (5, 1, 4, 2)
    sorted_list = sorted(t)          # [1, 2, 4, 5] (ได้ออกมาเป็น List)
    sorted_tuple = tuple(sorted(t))  # (1, 2, 4, 5) (แปลงกลับเป็น Tuple)

    # 2. การเรียง Set
    s = {30, 10, 20}
    sorted_set_list = sorted(s)      # [10, 20, 30] (ได้ออกมาเป็น List ที่เรียงแล้ว)
    sorted_set = set(sorted(s))      # {10, 20, 30} ได้ออกมาเป็น Set ที่เรียงแล้ว

### $\color{red}{\text{4.การเรียงข้อมูลใน Dictionary}}$
Dictionary มีทั้ง Key และ Value ทำให้สามารถเลือกเรียงได้ 3 รูปแบบ:

    scores = {"Mark": 80, "Alice": 95, "Bob": 70}

    # 1. เรียงตาม Key (ตัวอักษร A-Z) -> ได้ List ของ Key
    print(sorted(scores))  
    # ['Alice', 'Bob', 'Mark']

    # 2. เรียงตาม Value (น้อยไปมาก) -> ได้ List ของ Key ที่เรียงตามคะแนน
    print(sorted(scores, key=scores.get))  
    # ['Bob', 'Mark', 'Alice']

    # 3. เรียงทั้งก้อน (Key + Value) แล้วแปลงกลับเป็น Dict
    # เรียงตามคะแนนจากมากไปน้อย (ใช้ lambda ดึง index ที่ 1 คือ Value)
    sorted_dict = dict(sorted(scores.items(), key=lambda item: item[1], reverse=True)) # ถ้าไม่ใส่ reverse=True จะเรียงจากน้อยไปมาก
    print(sorted_dict)  
    # {'Alice': 95, 'Mark': 80, 'Bob': 70}

### $\color{red}{\text{5.การกำหนดเงื่อนไขการเรียงขั้นสูงด้วย key=}}$
พารามิเตอร์ key ช่วยให้กำหนดกติกาการเรียงได้อิสระ โดยมักใช้คู่กับฟังก์ชันพื้นฐานหรือ lambda

    words = ["banana", "pie", "Washington", "book"]

    # 1. เรียงตามความยาวตัวอักษร (สั้นไปยาว)
    print(sorted(words, key=len))
    # ['pie', 'book', 'banana', 'Washington']

    # 2. เรียงตัวอักษรโดยไม่สนตัวพิมพ์เล็ก-ใหญ่ (Case-insensitive)
    print(sorted(words, key=str.lower))
    # ['banana', 'book', 'pie', 'Washington']

    # 3. เรียง List ของ Tuple/Dict ตามข้อมูลย่อยข้างใน
    students = [
        {"name": "Mark", "age": 22},
        {"name": "Alice", "age": 19},
        {"name": "Bob", "age": 20}
    ]
    by_age = sorted(students, key=lambda x: x["age"])
    # [{'name': 'Alice', 'age': 19}, {'name': 'Bob', 'age': 20}, {'name': 'Mark', 'age': 22}]

**ข้อควรจำเพิ่มเติม**

1.ห้ามเรียงข้อมูลต่างชนิดปนกัน: ใน Python 3 ไม่สามารถเรียง List ที่มีทั้งตัวเลขและข้อความปนกัน เช่น sorted([10, "Apple"]) ได้ เพราะจะเกิด TypeError (เปรียบเทียบ int กับ str ไม่ได้)

2.การเรียงแบบหลายเงื่อนไข (Multi-level Sorting): สามารถให้ lambda คืนค่าเป็น Tuple ได้ เช่น key=lambda x: (x["grade"], x["age"]) ระบบจะเรียงตามเกรดก่อน หากเกรดเท่ากันจึงค่อยเรียงตามอายุ
