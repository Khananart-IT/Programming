## บทที่ 11 Dictionary และ Set (โครงสร้างข้อมูลแบบไม่เรียงลำดับ)
หาก List และ Tuple เน้นการเก็บข้อมูลแบบเรียงลำดับตามตำแหน่ง (Index) ตัวของ Dictionary และ Set จะเน้นการ ค้นหาข้อมูลที่รวดเร็วมาก
โดยใช้วงเล็บปีกกา { } เหมือนกัน แต่มีลักษณะการเก็บข้อมูลต่างกันอย่างชัดเจน

### 1.Dictionary (dict) — เก็บข้อมูลแบบคู่ Key : Value
Dictionary ใช้เก็บข้อมูลเป็นคู่ๆ ประกอบด้วย กุญแจ (Key) และ ค่า (Value) คล้ายกับพจนานุกรมหรือสมุดโทรศัพท์ ที่ใช้ชื่อ (Key) เพื่อเปิดหาเบอร์โทร (Value) แทนการใช้เลขลำดับ

กฎของ Key: ต้อง ไม่ซ้ำกัน (Unique) และต้องเป็นข้อมูลที่แก้ไขไม่ได้ (เช่น str, int, tuple) ส่วน Value จะเป็นข้อมูลอะไรก็ได้และซ้ำกันได้

    # การสร้าง Dictionary
    student = {
        "name": "Mark",
        "age": 20,
        "grade": "A"
    }

    #จากในตัวอย่าง key คือ name, age, grade
    #และ value คือ Mark, 20, A

**1. การเข้าถึงข้อมูล**

    print(student["name"])          # "Mark" (ถ้าไม่มี Key นี้จะเกิด KeyError)
    print(student.get("score", 0))  # 0 (ปลอดภัยกว่า! ถ้าไม่มี Key จะคืนค่า 0 แทน Error)

**2. การเพิ่มและแก้ไขข้อมูล**

    student = {
        "name": "Mark",
        "age": 20,
        "grade": "A"
    }

    student["age"] = 21             # แก้ไขค่าของ Key เดิม (ถ้ามีชื่อ key นั้นอยู่ใน dict แล้ว)
    student["major"] = "Computer"   # เพิ่ม Key ใหม่เข้าไป (ถ้าชื่อ key นั้นไม่อยู่ใน dict)

**3. การลบข้อมูล**

    del student["grade"]            # ลบ Key "grade" ทิ้ง

**4.การวนลูปใน Dictionary**
    
    student = {
        "name": "Mark",
        "age": 20,
        "grade": "A"
    }

    for key in student.keys():           # ดึงเฉพาะ Key
        print(key)
    
    # Output: name
    #         age
    #         grade

    for val in student.values():         # ดึงเฉพาะ Value
        print(val)

    # Output: Mark
    #         20
    #         A

    for key, val in student.items():     # ดึงทั้ง Key และ Value พร้อมกัน (นิยมสุด)
        print(f"{key}: {val}")
    
    # Output: name: Mark
    #         age: 20
    #         grade: A

### 2.Set (set) — กลุ่มข้อมูลที่ไม่ซ้ำกัน
Set คือกลุ่มข้อมูลที่ ไม่มีลำดับ (Unordered) จึงไม่สามารถอ้างอิงตำแหน่งด้วย Index (เช่น my_set[0]) ได้ จุดเด่นที่สุดคือ จะตัดข้อมูลที่ซ้ำกันออกให้อัตโนมัติ และใช้ดำเนินการทางคณิตศาสตร์เรื่องเซตได้

    # การสร้าง Set (ข้อมูลที่ซ้ำจะถูกตัดทิ้งทันที)
    numbers = {1, 2, 2, 3, 4, 4, 4}
    print(numbers)  # {1, 2, 3, 4}

    # การเพิ่มและลบข้อมูล
    numbers.add(5)        # เพิ่มเลข 5
    numbers.discard(2)    # ลบเลข 2 (ปลอดภัยกว่า .remove() เพราะถ้าไม่มีเลข 2 จะไม่ Error)

**ข้อควรระวังในการสร้าง Set ว่าง: หากเขียน x = {} Python จะมองว่าเป็น dict ว่าง ทันที ถ้าต้องการสร้าง Set ว่างต้องเขียนว่า x = set() เท่านั้น**

การดำเนินการทางเซต (Set Operations)

    a = {1, 2, 3, 4}
    b = {3, 4, 5, 6}

    print(a | b)  # Union (รวมทั้งหมด): {1, 2, 3, 4, 5, 6}
    print(a.union(b)) #Union เหมือนกัน
    print(a & b)  # Intersection (ตัวที่ซ้ำกัน): {3, 4}
    print(a.intersection(b)) #Intersection เหมือนกัน
    print(a - b)  # Difference (อยู่ใน a แต่ไม่อยู่ใน b): {1, 2}
    print(a.difference(b)) #Difference เหมือนกัน

### $\color{red}{\text{3. เทคนิคการเขียนแบบย่อ (Comprehension)}}$
เป็นเอกลักษณ์ของ Python ที่ช่วยย่อ `for` Loop และ `if` สำหรับสร้าง List, Dictionary หรือ Set ใหม่ให้จบในบรรทัดเดียว

    # 1. List Comprehension: สร้าง List เลขยกกำลังสองเฉพาะเลขคู่
    # รูปแบบ: [ผลลัพธ์ for ตัวแปร in ข้อมูล if เงื่อนไข]
    even_squares = [x ** 2 for x in range(1, 7) if x % 2 == 0]
    print(even_squares)  # [4, 16, 36]

    # 2. Dict Comprehension: สร้าง Dict จับคู่เลขกับค่ายกกำลังสอง
    square_dict = {x: x ** 2 for x in range(1, 4)}
    print(square_dict)   # {1: 1, 2: 4, 3: 9}

    # 3. Set Comprehension: สร้าง Set ที่ตัดตัวซ้ำอัตโนมัติ
    unique_lengths = {len(word) for word in ["cat", "dog", "apple"]}
    print(unique_lengths)  # {3, 5}
