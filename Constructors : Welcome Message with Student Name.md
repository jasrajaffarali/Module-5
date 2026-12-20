# # Constructors in Python: Welcome Message with Student Name

## 🎯 Aim
To write a Python program that creates a **Student** class with a **default constructor** and a method to display a welcome message along with the student’s name provided by the user.

## 🧠 Algorithm
1. **Get user input**: Accept the student's name from the user.
2. **Define the class**: Create a class `Student` with a default constructor (`__init__`).
3. **Default Constructor**: In the constructor, assign the user input (student name) to an instance variable `self.a`.
4. **Display Message**: Define a method `show` that prints "This is non-parameterized constructor" and a welcome message with the student’s name.
5. **Execute the Program**: Instantiate the `Student` class and call the `show` method.

## 🧾 Program
```
class Student:
    def __init__(self):
        self.a = input("Enter student name: ")

    def show(self):
        print("This is non-parameterized constructor")
        print("Welcome,", self.a)

s = Student()
s.show()
```

## Output
<img width="1914" height="1018" alt="{00E91AE7-C015-47F0-8D7C-2B3D4E938AB0}" src="https://github.com/user-attachments/assets/93fcc2a2-fa71-476e-8338-b0a3d681cca0" />


## Result
The Python program to display a welcome message using a default constructor was executed successfully and the output was verified.
