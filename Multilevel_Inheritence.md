# Multilevel Inheritance Example in Python

This Python project demonstrates the concept of **Multilevel Inheritance** to collect and display the **name**, **age**, and **location** of a person.

## 🎯 Aim

To write a Python program that uses multilevel inheritance to get and display a person’s name, age, and location.

## 🧠 Algorithm

1. **Parent Class**  
   - `__init__(name)` initializes the `name` attribute.  
   - `getName()` returns the `name`.

2. **Child Class (inherits Parent)**  
   - `__init__(name, age)` initializes `name` using `super()` and adds `age`.  
   - `getAge()` returns the `age`.

3. **Grandchild Class (inherits Child)**  
   - `__init__(name, age, location)` initializes `name` and `age` using `super()` and adds `location`.  
   - `getLocation()` returns the `location`.

4. **Input & Output**  
   - Take user input for name, age, and location.  
   - Create an instance of `Grandchild`.  
   - Print all details using class methods.

## Program
```
class Parent:
    def __init__(self, name):
        self.name = name
    def getName(self):
        return self.name

class Child(Parent):
    def __init__(self, name, age):
        super().__init__(name)
        self.age = age
    def getAge(self):
        return self.age

class Grandchild(Child):
    def __init__(self, name, age, location):
        super().__init__(name, age)
        self.location = location
    def getLocation(self):
        return self.location

name = input("Enter Name: ")
age = input("Enter Age: ")
location = input("Enter Location: ")

person = Grandchild(name, age, location)

print("\n--- Person Details ---")
print("Name:", person.getName())
print("Age:", person.getAge())
print("Location:", person.getLocation())
```

## Sample Output
<img width="1914" height="1023" alt="{AA4EA385-6B97-44AE-9463-2A69B2FA1EE0}" src="https://github.com/user-attachments/assets/b881f575-9b34-4b14-bec0-ab3c53838e36" />

## Result
The Python program to demonstrate Multilevel Inheritance was executed successfully and the output was verified.

