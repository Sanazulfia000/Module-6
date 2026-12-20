# # 🐍 Python OOP: Polymorphism with Classes

## 🎯 AIM

To create two specific classes — `Beans` and `Mango`. Then, create a **generic function** that can accept any object and determine its **type** (Fruit or Vegetable) and **color**, using polymorphism.

---

## 🧠 ALGORITHM

1. **Create Class `Beans`**:
   - Define `type()` method that prints `"Vegetable"`.
   - Define `color()` method that prints `"Green"`.

2. **Create Class `Mango`**:
   - Define `type()` method that prints `"Fruit"`.
   - Define `color()` method that prints `"Yellow"`.

3. **Define Generic Function `func(obj)`**:
   - Call `obj.type()` and `obj.color()` — this works with both `Beans` and `Mango` objects, showcasing **polymorphism**.

4. **Create Objects**:
   - Instantiate `Beans` and `Mango`.
   - Pass them to `func()` and execute the program.

---

## 💻 Program

<img width="500" height="761" alt="image" src="https://github.com/user-attachments/assets/26cfa4ec-85fa-408d-a5ec-9a8825898d09" />

## Output

<img width="632" height="416" alt="image" src="https://github.com/user-attachments/assets/4c53ee57-eb63-4786-b51f-6cbf769cd4c7" />

## Result
Thus, the Python program to demonstrate polymorphism using the classes Beans and Mango and a generic function func(obj) that works with objects of both classes was written and executed successfully.
