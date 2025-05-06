# SOLID Principles
The **SOLID** Principles are five core design guidelines that improve maintainability, scalability, and flexibility in OOP.

### Single Responsibility Principle
- A class should have only one reason to change, meaning it should have only one responsibility.
- Prevents classes from becoming overloaded with multiple unrelated duties.

### Open-Closed Principle
- A class should be **open for extension** but **closed for modification**.
- Avoids modifying existing code while allowing new functionality.

### Liskov Substitution Principle
- Subtypes must be substitutable for their base types without altering correctness.
- Ensures derived classes behave as expected when used in place of a base class.

### Interface Segregation Principle
- Clients should not be forced to implement interfaces they do not use.
- Prevents bloated interfaces by defining specific, modular contracts.

### Dependency Inversion Principle
- High-level modules should not depend on low-level modules directly — they should rely on abstractions instead.
- Improves flexibility and reduces coupling between classes.

# Design Patterns
**Design patterns** provide reusable solutions for common OOP design problems. They are grouped into Creational, Structural, and Behavioral categories.

### Creational Patterns
- **Singleton Pattern** - Ensures only one instance of a class exists.

**Singleton Example:**

<img width="484" alt="image" src="https://github.com/user-attachments/assets/266dd33c-c899-46af-8734-7e8646911fa3" />

Other Creational Patterns:
- **Factory Method Pattern** - Defines an interface for creating objects, letting subclasses decide the instantiation.
- **Prototype Pattern** - Cloning an object rather than creating a new one.

### Structural Patterns
- **Adapter:** Allows incompatible interfaces to work together.
- **Decorator:** Dynamically adds functionality.
- **Facade:** Simplifies complex subsystem interactions

### Behavioral Patterns
- **Observer:** Notifies multiple objects of changes.
- **Strategy:** Defines interchangeable algorithms.
- **Command:** Encapsulates requests into objects for flexible execution.

# References and Resources:
- [Solid Principles in Programming](https://www.geeksforgeeks.org/solid-principle-in-programming-understand-with-real-life-examples/)
- [Design Patterns in Object-Oriented Programming](https://www.geeksforgeeks.org/design-patterns-in-object-oriented-programming-oop/)