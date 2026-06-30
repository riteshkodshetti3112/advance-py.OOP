# Advanced Python - Object-Oriented Programming (OOP)

##  Project Overview

This repository contains comprehensive examples and practice programs covering **Advanced Python Object-Oriented Programming (OOP)** concepts. It is designed to help beginners and intermediate Python developers understand how OOP is used in real-world software development.

The project includes theory, practical examples, and coding exercises that demonstrate the core principles of object-oriented programming in Python.

---

##  Topics Covered

### Module 1: Classes and Objects

* Creating Classes
* Creating Objects
* Instance Variables
* Instance Methods
* Constructors (`__init__`)

### Module 2: Encapsulation

* Public Members
* Protected Members
* Private Members
* Getter and Setter Methods

### Module 3: Inheritance

* Single Inheritance
* Multiple Inheritance
* Multilevel Inheritance
* Hierarchical Inheritance
* Hybrid Inheritance

### Module 4: Polymorphism

* Method Overriding
* Method Overloading (Python Approach)
* Operator Overloading

### Module 5: Abstraction

* Abstract Classes
* Abstract Methods
* `abc` Module

### Module 6: Special (Magic) Methods

* `__init__`
* `__str__`
* `__repr__`
* `__len__`
* `__add__`
* `__eq__`

### Module 7: Class and Static Methods

* Class Methods
* Static Methods
* Class Variables
* Instance Variables

### Module 8: Advanced OOP Concepts

* Composition
* Aggregation
* Association
* Method Resolution Order (MRO)
* Super Keyword
* Duck Typing

### Module 9: Exception Handling

* Try
* Except
* Else
* Finally
* Custom Exceptions

### Module 10: File Handling

* Read Files
* Write Files
* Append Files
* CSV Files
* JSON Files

---

##  Technologies Used

* Python 3.x
* VS Code
* Git
* GitHub

---

##  Project Structure

```text
advance-py.OOP/
│
├── Classes_and_Objects/
├── Encapsulation/
├── Inheritance/
├── Polymorphism/
├── Abstraction/
├── Magic_Methods/
├── Class_Static_Methods/
├── Advanced_OOP/
├── Exception_Handling/
├── File_Handling/
├── Practice_Programs/
└── README.md
```

---

##  Learning Objectives

After completing this project, you will be able to:

* Understand Object-Oriented Programming concepts.
* Design reusable Python classes.
* Implement inheritance and polymorphism.
* Work with abstract classes.
* Handle exceptions effectively.
* Perform file operations.
* Apply OOP principles in real-world applications.

---

##  Getting Started

### Clone the Repository

```bash
git clone https://github.com/riteshkodshetti3112/advance-py.OOP.git
```

### Navigate to the Project

```bash
cd advance-py.OOP
```

### Run a Python File

```bash
python filename.py
```

---

##  Sample Concepts

### Creating a Class

```python
class Employee:
    def __init__(self, name, salary):
        self.name = name
        self.salary = salary

employee = Employee("Ritesh", 50000)
print(employee.name)
```

### Inheritance

```python
class Person:
    def display(self):
        print("Person Class")

class Employee(Person):
    pass

emp = Employee()
emp.display()
```

---

##  Key OOP Principles

* Encapsulation
* Inheritance
* Polymorphism
* Abstraction
* Composition
* Association
* Aggregation

---

##  Suitable For

* Python Beginners
* College Students
* Backend Developers
* Django Developers
* Interview Preparation
* Coding Practice

---

##  Future Enhancements

* Design Patterns
* Multithreading
* Decorators
* Generators
* Context Managers
* Iterators
* Python Project Examples

---

##  Author

**Ritesh Kodshetti**

Python Backend Developer

GitHub: https://github.com/riteshkodshetti3112

---


