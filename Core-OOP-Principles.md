# Encapsulation
- **Encapsulation** is the grouping of data/methods together in the same construct
- Enables us to hide/limit direct access to specific data through private access modifiers

**Examples of Encapsulation:**
- Classes
- Structs with private members
<img width="484" alt="image" src="https://github.com/user-attachments/assets/c7618b71-d687-4ea9-bf6e-b0a2cc6a0258" />

# Inheritance
- **Inheritance** is the defining of a set of classes in a _hierarchal_ manner
- As we move down the hierarchy, the classes below can reuse the data and methods from the class above.
- By adding or changing things in small ways, we can quickly change the behavior of a lower class without much effort or code.

### Base Class / Super Class / Parent Class

- A **base class** (also known as the super/parent class) sits at the top of the inheritance hierarchy.
- Base classes serve as the foundation from which other classes are derived.
- Any class that is derived from the base class will contain all members/methods from the base class.
- The base class is written just like a normal class and uses the _class_ keyword.

### Derived Class / Sub Class / Child Class
- A **derived class** (also known as the sub/child class) is created from an existing class.
- Derived classes inherit all members/methods from the base class, but can also have more functionality using new members/methods.

**Derived Class Syntax:**

`class  derived_class_name : access-specifier  base_class_name`

- **Multiple Inheritance** describes a class inheriting from more than one base class, allowing the sub class to gain functionality from multiple sources.

**Inheritance Example:**

<img width="300" alt="image" src="https://github.com/user-attachments/assets/2dc11afa-4447-4250-bfb5-aa0a9018608f" />

### Composition over Inheritance
- **"Composition over Inheritance"** is a design principle in object-oriented programming that states that classes should favor using references to other objects as a means for code reuse over inheriting from another class.
- Ideally, all code reuse can be achieved through composition, though inheritance may be preferable in some scenarios (For example: A large portion of the base class's code is applicable to a derived class.)

# Polymorphism
- **Polymorphism** is the ability to change the behavior of a function or operator based on their types or number of arguments.
- In other words, polymorphism allows objects of different classes to respond to the same function calls in unique ways.

## Static Polymorphism
- **Static Polymorphism** (also known as _compile-time polymorphism_) determines which method is called during the compilation process
- Because the methods are chosen during compilation, Static Polymorphism leads to faster execution compared to _Dynamic Polymorphism_.
-Static Polymorphism utilizes either **overloading** or **templates**.

### Overloading
- **Overloading** allows for the definition of multiple functions/operators of the same name with different parameters.
- There are two main types of overloading, **function overloading** and **operator overloading**.

**Function Overloading**
- In function overloading defines _multiple functions_ with the **same name** but **different parameters**.
- **Function Overloading Example:**
<img width="300" alt="image" src="https://github.com/user-attachments/assets/af39bc1f-f7e3-4293-a29d-73f54e3b6907" />

**Operator Overloading**
- Operator overloading allows us to provide operators with a special meaning for a data type.
- For example, we can overload the _ostream_ operator by utilizing the _"friend"_ keyword, which allows for custom _cout_ output:

`friend ostream& operator<<(ostream& os, const Point3D* p){
    return os << "[x: " << p->x << " | y: " << p->y << " | z: " << p->z << " | color: " << p->color << "]";
}`

### Templates
- **Templates** allow classes and functions to work with generic types.
- The type used is determined at compile time.

**Template Example:**

<img width="300" alt="image" src="https://github.com/user-attachments/assets/284947c4-8789-48f9-8fb5-e086852308a8" />

## Dynamic Polymorphism
- **Dynamic Polymorphism** (also known as _runtime polymorphism_) resolves the function call at runtime through **overriding**.
- By using Dynamic Polymorphism, we can make our code more flexible, modular, and extensible while also achieving complex/context-sensitive method behavior through runtime decisions.

### Overriding
- **Function overriding** occurs when a _derived class_ provides different implementation for a method that is already defined in the base class,
- Overriding is used to create more flexible and reusable code as it allows us to define specific behaviors for derived classes based on the general definition of the _base class_.

**Function Overriding Example:**

<img width="300" alt="image" src="https://github.com/user-attachments/assets/9c586a82-1d65-4fb8-a4ce-ec94bf36ce74" />

# Virtual Functions
- The **virtual** keyword is used in classes to indicate an "agreement" to be overridden by derived classes.
- A **virtual function** is a function that uses the **virtual keyword** to allow derived classes to override it from the base class during runtime.
- A **pure virtual function** is a virtual function in a Base Class that is set to 0 with no implementation, which forces sub classes to implement the function.

- An **Abstract Class** Describes any class that contains a virtual function

- An **Interface** is a class with ALL pure virtual functions. Interfaces serve as a blueprint for other classes but can NOT be instantiated itself. Derived classes from an interface must implement ALL of it's methods.

**Interface Example:**

<img width="484" alt="image" src= "https://github.com/user-attachments/assets/6188e099-8388-4d87-b6c2-a4ba271d0445">

### References and Resources:
[Encapsulation in C++](https://www.geeksforgeeks.org/encapsulation-in-cpp/)

[Inheritance in C++](https://www.geeksforgeeks.org/inheritance-in-c/)

[Inheritance vs. Composition](https://medium.com/@Matthewhatami/6-inheritance-vs-composition-4adc795c3bd6)

[Difference between Base Class and Derived Class](https://www.geeksforgeeks.org/difference-between-base-class-and-derived-class-in-c/)

[C++ Polymorphism](https://www.geeksforgeeks.org/cpp-polymorphism/)

-

[Inheritance and Polymorphism Lecture](https://github.com/rugbyprof/2143-Object-Oriented-Programming/tree/master/Lectures/04-Inheritance_and_Polymorphism)

[Static Polymorphism Lecture](https://github.com/rugbyprof/2143-Object-Oriented-Programming/tree/master/Lectures/12-static-polymorphism)

[Runtime Polymorphism Lecture](https://github.com/rugbyprof/2143-Object-Oriented-Programming/tree/master/Lectures/13-RunTimePolymorphism)

