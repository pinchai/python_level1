# Module 11 — Python Object-Oriented Programming (OOP)

````
Object-Oriented Programming (OOP) is a programming approach that organizes code using
classes and objects. A class is a blueprint for creating objects, while an object is
an instance of a class.

OOP helps us organize related data and functions together, making programs easier
to maintain, reuse, and expand.
````

+ Organize code into reusable classes
+ Keep related data and behavior together
+ Improve code reusability and maintainability
+ Make large programs easier to manage

#### 1. Classes and Objects

A **class** is a blueprint. An **object** is created from that class.

```python
# Create a class
class Student:
    name = "Chai"
    age = 20


# Create an object
student1 = Student()

# Access object attributes
print(student1.name)
print(student1.age)
```

**Output**
```text
Chai
20
```

#### 2. Creating a Class

Use the `class` keyword to define a class. By convention, class names use PascalCase.

```python
class Car:
    pass


# Create an object
my_car = Car()
print(my_car)
```

#### 3. The `__init__()` Method

The `__init__()` method is a special method that Python calls automatically when a new object is created. It is commonly used to initialize object attributes.

```python
class Student:
    def __init__(self, name, age):
        self.name = name
        self.age = age


student1 = Student("Chai", 20)
student2 = Student("Dara", 21)

print(student1.name, student1.age)
print(student2.name, student2.age)
```

**Output**
```text
Chai 20
Dara 21
```

#### 4. Understanding `self`

`self` refers to the current object. It allows an instance method to access that object's attributes and other methods.

```python
class Student:
    def __init__(self, name):
        self.name = name

    def introduce(self):
        print(f"My name is {self.name}")


student1 = Student("Chai")
student1.introduce()
```

**Output**
```text
My name is Chai
```

#### 5. Class Attributes and Instance Attributes

+ **Instance attribute:** Belongs to a particular object. It is usually defined with `self`.
+ **Class attribute:** Shared by all objects of the class unless an object overrides it.

```python
class Student:
    school = "SETEC"  # Class attribute

    def __init__(self, name):
        self.name = name  # Instance attribute


student1 = Student("Chai")
student2 = Student("Dara")

print(student1.name)
print(student2.name)
print(student1.school)
print(student2.school)
```

#### 6. Instance Methods

An instance method works with a particular object. Its first parameter is conventionally named `self`.

```python
class Calculator:
    def __init__(self, number):
        self.number = number

    def square(self):
        return self.number ** 2


calculator = Calculator(5)
print(calculator.square())
```

**Output**
```text
25
```

#### 7. Class Methods

A class method works with the class rather than a particular instance. Use the `@classmethod` decorator, and conventionally name its first parameter `cls`.

```python
class Student:
    school = "SETEC"

    @classmethod
    def change_school(cls, new_school):
        cls.school = new_school


Student.change_school("ABC Institute")
print(Student.school)
```

**Output**
```text
ABC Institute
```

#### 8. Static Methods

A static method does not automatically receive `self` or `cls`. It is useful for a helper function that logically belongs to a class.

```python
class Calculator:
    @staticmethod
    def add(a, b):
        return a + b


print(Calculator.add(10, 20))
```

**Output**
```text
30
```

#### 9. The Four Main Principles of OOP

+ **Encapsulation:** Keep data and the methods that work with it together. Python uses naming conventions such as `_name` and name mangling for `__name`; these do not provide strict access control.
+ **Inheritance:** Create a new class based on an existing class.
+ **Polymorphism:** Different classes can provide methods with the same name and respond in their own way.
+ **Abstraction:** Expose essential behavior while hiding implementation details. Python supports abstract base classes through the `abc` module.

#### 10. Encapsulation

Encapsulation groups attributes and methods inside a class. A single leading underscore indicates that an attribute is intended for internal use. A double leading underscore triggers name mangling.

```python
class BankAccount:
    def __init__(self, owner, balance):
        self.owner = owner
        self.__balance = balance

    def deposit(self, amount):
        if amount > 0:
            self.__balance += amount

    def get_balance(self):
        return self.__balance


account = BankAccount("Chai", 100)
account.deposit(50)

print(account.owner)
print(account.get_balance())
```

**Output**
```text
Chai
150
```

#### 11. Inheritance

Inheritance allows a child class to reuse and extend the attributes and methods of a parent class.

```python
# Parent class
class Animal:
    def eat(self):
        print("This animal is eating.")


# Child class
class Dog(Animal):
    def bark(self):
        print("Woof! Woof!")


dog = Dog()
dog.eat()
dog.bark()
```

**Output**
```text
This animal is eating.
Woof! Woof!
```

#### 12. Special (Magic) Methods

Special methods have names that begin and end with double underscores. They let objects work with built-in Python operations.

+ `__init__()` — initializes a new object
+ `__str__()` — provides a readable string representation
+ `__len__()` — defines the behavior of `len(object)`
+ `__eq__()` — defines equality comparison with `==`

```python
class Book:
    def __init__(self, title, pages):
        self.title = title
        self.pages = pages

    def __str__(self):
        return f"{self.title} ({self.pages} pages)"

    def __len__(self):
        return self.pages


book = Book("Python Basics", 250)

print(book)
print(len(book))
```

**Output**
```text
Python Basics (250 pages)
250
```

#### 13. Practical Example — Student Management

In this example, we create a `Student` class to store student information and perform basic operations. We then create multiple student objects and display their results.

```python
class Student:
    school = "SETEC"

    def __init__(self, student_id, name, score):
        self.student_id = student_id
        self.name = name
        self.score = score

    def get_grade(self):
        if self.score >= 90:
            return "A"
        elif self.score >= 80:
            return "B"
        elif self.score >= 70:
            return "C"
        elif self.score >= 60:
            return "D"
        return "F"

    def is_passed(self):
        return self.score >= 60

    def display_info(self):
        status = "Passed" if self.is_passed() else "Failed"

        print(f"Student ID: {self.student_id}")
        print(f"Name: {self.name}")
        print(f"Score: {self.score}")
        print(f"Grade: {self.get_grade()}")
        print(f"Status: {status}")
        print(f"School: {self.school}")
        print("-" * 30)


# Create student objects
student1 = Student("ST001", "Chai", 88)
student2 = Student("ST002", "Dara", 95)
student3 = Student("ST003", "Sokha", 55)


# Store students in a list
students = [student1, student2, student3]


# Display all students
for student in students:
    student.display_info()
```

**Output**
```text
Student ID: ST001
Name: Chai
Score: 88
Grade: B
Status: Passed
School: SETEC
------------------------------
Student ID: ST002
Name: Dara
Score: 95
Grade: A
Status: Passed
School: SETEC
------------------------------
Student ID: ST003
Name: Sokha
Score: 55
Grade: F
Status: Failed
School: SETEC
------------------------------
```

**What this example demonstrates:**

+ `Student` is a class used as a blueprint.
+ `student1`, `student2`, and `student3` are objects.
+ `__init__()` initializes each student's attributes.
+ `self` accesses the current object's data.
+ `school` is a class attribute shared by student objects.
+ `get_grade()`, `is_passed()`, and `display_info()` are instance methods.
+ A list can store multiple objects of the same class.

#### Exercises

**Exercise 1 — Create a Product Class**

Create a `Product` class with the following attributes:

+ `id`
+ `name`
+ `price`
+ `quantity`

Add a method named `get_total()` that returns `price * quantity`. Create at least two product objects and display their information and total values.

**Exercise 2 — Create an Employee Class**

Create an `Employee` class with:

+ `employee_id`
+ `name`
+ `salary`

Add a method named `get_annual_salary()` that returns the employee's salary for 12 months.

**Exercise 3 — Inheritance**

Create a parent class named `Person` with `name` and `age`. Create a child class named `Teacher` with an additional `subject` attribute. Add a method to display all information.

**Exercise 4 — Polymorphism**

Create a parent class named `Payment` with a method named `pay()`. Create two child classes named `CashPayment` and `CardPayment`. Override `pay()` in each child class with a different message.

**Exercise 5 — Mini Project: Library Management**

Create a simple library management program using OOP.

Requirements:

+ Create a `Book` class with `id`, `title`, `author`, and `is_available`.
+ Create a `Library` class to store a list of books.
+ Add a method to add a book.
+ Add a method to display all books.
+ Add a method to borrow a book.
+ Add a method to return a book.
+ Prevent a user from borrowing a book that is not available.
