# JavaScript Lab Explanation & Output

เอกสารนี้อธิบายการทำงานและผลลัพธ์ (Output) ของไฟล์ JavaScript แต่ละไฟล์ในโปรเจค

---

## 1. 📄 [01-variables.js](./01-variables.js)

### 📝 คำอธิบาย
ไฟล์นี้เน้นเรื่องพื้นฐานตัวแปรและข้อมูลใน JavaScript:
- **`const` vs `let`**: `const` ใช้สำหรับค่าที่ไม่เปลี่ยนแปลง (เช่น `MAX_USERS`, `PI`) ส่วน `let` ใช้เมื่อค่าเปลี่ยนได้ (เช่น `count`)
- **Data Types**: แสดงการประกาศและใช้งาน string, number, boolean, และ object, array
- **Object**: การเข้าถึงข้อมูลใน object (เช่น `person.name`)
- **Variable Methods**: การใช้ method ของ string (`toUpperCase`) และ array (`push`)
- **Type Checking**: การใช้ `typeof` เพื่อตรวจสอบชนิดข้อมูล
- **Truthy/Falsy**: แสดงค่าที่เป็นจริงและเท็จในบริบท boolean
- **Type Coercion**: การแปลงชนิดข้อมูลอัตโนมัติของ JS (เช่น `'5' * 2` ได้ `10`)

### 🖥️ ผลลัพธ์ (Output)
```text
=== Variables & Data Types Practice ===

Constants:
MAX_USERS: 100
PI: 3.14159

Variable (let):
count after increment: 2

Data Types & Objects:
Person name: John
Age: 25
Is Student: true
Hobbies: reading, gaming, coding

Variable Methods:
String uppercase: HELLO WORLD
Array push: [ 1, 2, 3, 4, 5 ]

Type Checking (typeof):
typeof 42: number
typeof 'Hello': string
typeof true: boolean
typeof undefined: undefined
typeof null: object
typeof {}: object
typeof []: object

=== Truthy vs Falsy ===

Falsy values:
 0: false
 "": false
 null: false
 undefined: false
 false: false
 NaN: false

Truthy values:
 1: true
 "hello": true
 true: true
 []: true
 {}: true

Type Coercion:
'5' + 2 (string): 52
'5' * 2 (number): 10
Boolean('hello'): true
Boolean(''): false

✅ Activity 1 completed!
```

---

## 2. 📄 [02-functions.js](./02-functions.js)

### 📝 คำอธิบาย
ไฟล์นี้รวบรวมรูปแบบการเขียนฟังก์ชันต่างๆ:
- **Function Declaration**: ฟังก์ชันปกติ (`greet`)
- **Function Expression**: เก็บฟังก์ชันในตัวแปร (`add`)
- **Arrow Functions**: รูปแบบใหม่ที่กระชับ (`=>`) ทั้งแบบเต็มและย่อ
- **Default Parameters**: การกำหนดค่าเริ่มต้นให้ parameter (`introduce`)
- **Rest Parameters**: การรับค่าจำนวนไม่จำกัดด้วย `...numbers`
- **Destructuring**: การรับ object แล้วกระจายค่าเป็นตัวแปรทันที (`printUser`)
- **Validation**: ฟังก์ชันที่คืนค่า early return เมื่อเจอ error
- **Callback**: การส่งฟังก์ชันเข้าไปทำงานในอีกฟังก์ชันหนึ่ง (`processArray`)

### 🖥️ ผลลัพธ์ (Output)
```text
=== Functions & Arrow Functions Practice ===

Function Declaration:
Hello, John!
Hello, Alice!

Function Expression:
add(5, 3): 8
add(10, 20): 30

Arrow Function (full syntax):
multiply(4, 5): 20
Arrow Function (shorthand):
square(5): 25
double(10): 20
getRandom(): 42  (ค่าสุ่ม)

Default Parameters:
Anonymous is 0 years old from Unknown
John is 0 years old from Unknown
John is 25 years old from Unknown
John is 25 years old from Bangkok

Rest Parameters:
sum(1, 2, 3): 6
sum(5, 10, 15, 20): 50
sum(): 0
sumWithReduce(2, 4, 6, 8): 20

Destructuring Parameters:
Alice, 22 years old, from Chiang Mai

Validation Function:
{ valid: false, message: 'Email is required' }
{ valid: false, message: 'Invalid email format' }
{ valid: false, message: 'Missing domain extension' }
{ valid: true, message: 'Email is valid' }

Returning Objects:
{
  firstName: 'John',
  lastName: 'Doe',
  age: 30,
  email: 'john.doe@example.com',
  getFullName: [Function: getFullName],
  getAge: [Function: getAge]
}
Email: john.doe@example.com
Full name: John Doe

Callback Function:
Original: [ 1, 2, 3, 4, 5 ]
Doubled: [ 2, 4, 6, 8, 10 ]
Squared: [ 1, 4, 9, 16, 25 ]

Challenge: Calculator
5 + 3 = 8
10 - 4 = 6
6 * 7 = 42
20 / 4 = 5
2 ^ 10 = 1024
Using operate('add', 5, 3) = 8

✅ Activity 2 completed!
```

---

## 3. 📄 [03-control-flow.js](./03-control-flow.js)

### 📝 คำอธิบาย
การควบคุมทิศทางของโปรแกรม (Logical Flow):
- **if/else**: การตรวจสอบเงื่อนไขแบบปกติ (`checkAge`)
- **Switch Case**: การตรวจสอบค่าแบบเลือกทำตาม case (`getDayName`, Traffic Light)
- **Ternary Operator**: (เงื่อนไข ? จริง : เท็จ) ใช้เขียนเงื่อนไขสั้นๆ
- **Logical Operators**: `&&` (และ), `||` (หรือ), `!` (ไม่)
- **Short-Circuit**: การใช้ `||` เพื่อกำหนดค่า Default และ `?.` (Optional Chaining) เพื่อป้องกัน error เมื่อ object เป็น null
- **Form Validation**: ตัวอย่างการตรวจสอบข้อมูลฟอร์มหลายเงื่อนไข

### 🖥️ ผลลัพธ์ (Output)
```text
=== Control Flow & Logic Practice ===

Age Classification:
Age 5: Child
Age 15: Teenager
Age 25: Adult
Age 65: Senior

Day Names:
Day 1: Monday
Day 2: Tuesday
Day 3: Wednesday
Day 4: Thursday
Day 5: Friday
Day 6: Saturday
Day 7: Sunday
Day 8: Unknown day

Weekday/Weekend:
Monday (1): Weekday
Saturday (6): Weekend

Logical Operators:
Can drive: true
Is special age: true
Is not adult: false

Short-Circuit Evaluation:
User name: John
User profile: undefined

Grading System:
Score 95: Grade A
Score 85: Grade B
Score 75: Grade C
Score 65: Grade D
Score 55: Grade F

Form Validation:
Valid user: { isValid: true, errors: [] }
Invalid user: {
  isValid: false,
  errors: [
    'Name must be at least 3 characters',
    'Valid email is required',
    'Must be 18 or older',
    'Password must be at least 6 characters',
    'Must agree to terms'
  ]
}

Challenge: Traffic Light
red: 🛑🛑 STOP
yellow: 🟨🟨 SLOW DOWN
green: 🟢🟢 GO
blue: ❓ INVALID COLOR

✅ Activity 3 completed!
```

---

## 4. 📄 [04-loops.js](./04-loops.js)

### 📝 คำอธิบาย
การวนลูปและการจัดการข้อมูลใน Array:
- **Loops**: แสดงการใช้ `for`, `while`, `for...of` (วนค่า), `for...in` (วน key ของ object)
- **Array Methods** (สำคัญมาก):
  - `forEach`: วนลูปทำบางอย่าง (ไม่มี return ค่าใหม่)
  - `map`: แปลงข้อมูลทุกตัวในอาเรย์เป็นค่าใหม่ (จำนวนเท่าเดิม)
  - `filter`: คัดเลือกข้อมูลตามเงื่อนไข (จำนวนอาจลดลง)
  - `reduce`: ยุบรวมข้อมูลทั้งหมดเหลือค่าเดียว (เช่น ผลรวม)
- **Chaining**: การใช้ method ต่อกันแบบลูกโซ่ (`filter` -> `map` -> `join`)

### 🖥️ ผลลัพธ์ (Output)
```text
=== Loops & Array Methods Practice ===

For loop (0-4):
 i = 0
 i = 1
 i = 2
 i = 3
 i = 4

While loop (count down):
 5...
 4...
 3...
 2...
 1...
 Blastoff! 🚀🚀

For...of loop (fruits):
 - apple
 - banana
 - orange

For...in loop (person properties):
 name: John
 age: 25
 city: Bangkok

forEach (with index):
 0: apple
 1: banana
 2: orange

map - transform elements:
Original: [ 1, 2, 3, 4, 5 ]
Doubled: [ 2, 4, 6, 8, 10 ]
Squared: [ 1, 4, 9, 16, 25 ]
As strings: [ 'Number: 1', 'Number: 2', 'Number: 3', 'Number: 4', 'Number: 5' ]

filter - select elements:
Even numbers: [ 2, 4 ]
Odd numbers: [ 1, 3, 5 ]
Numbers > 2: [ 3, 4, 5 ]

reduce - accumulate:
Sum: 15
Product: 120
Concatenated: 12345
Word count: { apple: 3, banana: 1, orange: 1 }

Method chaining:
Even numbers squared: 2²=4, 4²=16, 6²=36, 8²=64, 10²=100
Average: 30

Challenge: Student Analysis
Students: [ ...objects... ]
Names: Alice, Bob, Charlie, Diana, Eve
High scorers: Alice (95), Charlie (85), Diana (92), Eve (88)
Class average: 87.00
Top scorer: Alice (95)
Summary (sorted):
 Alice: 95 (A)
 Diana: 92 (A)
 Eve: 88 (B)
 Charlie: 85 (B)
 Bob: 75 (C)

✅ Activity 4 completed!
```

---

## 5. 📄 [05-integration.js](./05-integration.js)

### 📝 คำอธิบาย
โปรแกรมรวมความรู้: **Quiz Application**
- เก็บข้อมูลคำถามใน Array of Objects
- ใช้ `forEach` วนลูปสร้างคำตอบ (ในโค้ดจำลองการสุ่มตอบ `Math.random()`)
- ตรวจสอบคำตอบ `isCorrect`
- คำนวณคะแนนและเกรดโดยใช้ `filter` และ `length`
- แสดงสถิติสรุปผล
*หมายเหตุ: ในการรันจริง คำตอบของผู้ใช้จะเป็นการสุ่ม ผลลัพธ์คะแนนจะเปลี่ยนไปทุกครั้ง*

### 🖥️ ผลลัพธ์ (Output ตัวอย่าง)
```text
🎯🎯 === QUIZ APPLICATION === 🎯🎯

QUIZ RESULTS:
────────────────────────────────────────────────────────────
Q1: What is 5 + 3?
 Your answer: 8
 ✅ CORRECT

Q2: What is the capital of Thailand?
 Your answer: Phuket
 Correct answer: Bangkok
 ❌ WRONG

Q3: What is the largest planet?
 Your answer: Jupiter
 ✅ CORRECT

Q4: What is 2^8?
 Your answer: 256
 ✅ CORRECT

Q5: Which is NOT a JavaScript data type?
 Your answer: class
 ✅ CORRECT

────────────────────────────────────────────────────────────
FINAL SCORE: 4/5 (80.0%)
GRADE: B

FEEDBACK:
👍👍 Great job! Keep practicing.

📊📊 STATISTICS:
Total questions: 5
Correct: 4
Incorrect: 1
Success rate: 80.0%

Answer breakdown:
 ✅ Correct: 4
 ❌ Incorrect: 1

✅ All activities completed!
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```
