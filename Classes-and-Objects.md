# Classes

A **class** is a programmer-defined data type that encapsulates related data, or **member variables**, and functions that operate on that data (member functions).
- Classes describe the properties that all of it's instances, or **objects**, will have.

**A class declaration has the following format:**

![image](https://github.com/user-attachments/assets/2c4b8a85-be2e-4190-b021-d58eeec67da8)

**Access Specifiers** control the access to members of a Class. Members are declared as either **public** or **private**:
- **public**: Accessible by functions outside of the class
- **private**: Only accessible by functions/members of the class

**Class Example:**

<img width="306" alt="image" src="https://github.com/user-attachments/assets/f2e5ea26-3786-442f-af35-ad2366ef9dd1" />

# Objects

An **object** is an instance of a class that is defined just like other variables.

For example, looking at the "square" class shown before, we could declare two separate square objects by using the following:

`Square sq1, sq2;`

Once an object is declared, it can access members using the *dot operator*:

`sq1.setSide(5);`


***


## References and Resources:

*Starting Out with C++ Early Objects - Ninth Edition* by *Tony Gaddis, Judy Walters, 
and Godfrey Muganda*

[C++ Classes and Objects](https://www.w3schools.com/cpp/cpp_classes.asp)
