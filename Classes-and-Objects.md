# Classes

- A **class** is a programmer-defined data type that encapsulates related data, or **member variables**, and functions that operate on that data (**methods**).
- Classes describe the properties that all of it's instances, or **objects**, will have.
- **Class variables** are shared among all instances of a class and are declared as **static**, meaning that they retain their value across all objects of a class.

### Access Specifiers
**Access Specifiers** control the access to members of a Class. Members are declared as either **public**, **private**, or **protected**:
- **public**: Accessible by functions outside of the class
- **private**: Only accessible by functions/members of the class
- **protected**: Accessible by the class itself and sub classes, but not external code

### Friend Keyword and Functions
- The **friend** keyword in C++ allows a function or class to access the private/protected members of another class
- A **friend function** is a function outside of a class with access to private/protected members

### Class Declaration
**A class declaration has the following format:**

![image](https://github.com/user-attachments/assets/2c4b8a85-be2e-4190-b021-d58eeec67da8)

**Class Example:**

<img width="306" alt="image" src="https://github.com/user-attachments/assets/f2e5ea26-3786-442f-af35-ad2366ef9dd1" />

### Methods
- A **method**, also known as a _member function_, is a function that operates on the data of a class.

**Types of Methods include:**

1. **Accessor/getter** methods: Accesses a member variable but does _not_ modify it.

- ex: `int getSide();`

2. **Mutator/Setter** methods: Modifies a member variable

- ex: `int setSide();`

You can place the entire method definition inside the class declaration, **_or_** you can place the prototype within the class declaration and then define the method after the class using the **scope resolution operator (::)**

**Scope Resolution Operator (::) Example:**

`int Square::getSide() { return side; }`

# Static Keyword, Classes, and Methods
- The **Static Keyword** is used to allow variables to retain their value, prevent methods from overridden, and prevent classes from being instantiated.

- **Static Classes** are classes that **cannot** be instantiated and contain **only static members/methods/variables**

- **Static Methods** are methods that are used across all instances of a class that can only access other static members.

# Objects

- An **object** is an instance of a class that is defined just like other variables.

For example, looking at the "square" class shown before, we could declare two separate square objects by using the following:

`Square sq1, sq2;`

Once an object is declared, it can access members using the *dot operator*:

`sq1.setSide(5);`

- **Instance variables** are variables that belong to an individual object of a class. Each instance of a class gets its own unique copy of the instance variable.

***


### References and Resources:

*Starting Out with C++ Early Objects - Ninth Edition* by *Tony Gaddis, Judy Walters, 
and Godfrey Muganda*

[C++ Classes and Objects](https://www.w3schools.com/cpp/cpp_classes.asp)
