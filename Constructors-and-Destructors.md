# Constructors
- A **constructor** is a _public_ class method that is used to initialize data members.
- Constructors are automatically called when an object is created

**Constructor Rules:**
- Must use the **same name as the class**
- Must have **no return type**

**Constructor Example:**

<img width="484" alt="image" src="https://github.com/user-attachments/assets/c5da59f9-2e9d-45e9-a673-1c619dbd2258" />

### Default Constructor
- A **default constructor** is a constructor which has no parameters _or_ has parameters with default values.
- If a class has any programmer-defined constructors, it should have a default constructor.

**Default Constructor Example:**

<img width="484" alt="image" src="https://github.com/user-attachments/assets/cd1c28fc-d99b-494c-a1c7-a137ed714f5c" />

# Destructors
- A **destructor** is a _public_ class method that releases data held by an object after it is destroyed.
- Destructors are automatically called when an object is destroyed.
- Destructors are declared using _~className_ // Example: '~Square()'

**Destructor Rules:**
- **Only one** destructor is allowed per class
- Must have **no return type**
- Must take **no arguments**

### References and Resources:
_Starting Out with C++ Early Objects - Ninth Edition_ by _Tony Gaddis, Judy Walters, and Godfrey Muganda_

[C++ Constructors vs. Destructors](https://www.geeksforgeeks.org/difference-between-constructor-and-destructor-in-c/)
