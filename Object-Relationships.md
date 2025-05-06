# Association

- **Association** is a relationship where one object is linked to another but does not control its lifecycle.
- Objects can be related **one-to-one**, **one-to-many**, or **many-to-many**.

**Association Example**:

<img width="484" alt="image" src="https://github.com/user-attachments/assets/a7691c6b-9287-41dc-a13d-2ee5c8905385" />

- Notice: Car has an association with Person, but Person is not owned by Car.

# Composition

- **Composition** is a relationship where one class “owns” the other. The lifecycle of the owned object is bound to the owner’s lifecycle. If the owner object is destroyed, the owned object is also destroyed.

**Composition Example**:

<img width="484" alt="image" src="https://github.com/user-attachments/assets/178a4d77-e6f6-4fc5-9dbe-62f359b427c9" />

- Notice: If Car is destroyed, its Engine is also destroyed.

# Aggregation

- **Aggregation** is a relationship where one class references the other. However, the lifecycle of the referenced object is independent of the owner.
<img width="484" alt="image" src="https://github.com/user-attachments/assets/1494f9e1-a30a-48f3-b324-bbeffcda8d67" />

- Notice: If the University is deleted, Department objects still exist.

### Composition vs. Aggregation
- Composition implies a stronger form of ownership than aggregation.

# Delegation
- With **delegation, instead of handling functionality directly, an object passes the task to another object.

**Delegation Example**:
<img width="484" alt="image" src="https://github.com/user-attachments/assets/d671f393-77fe-4b26-9248-56ef438af277" />

- Notice: Document delegates printing to Printer.

# Abstraction
- **Abstraction** is the concept of hiding complex implementation details and showing the user the necessary functionalities only.
- Analogy: A driver does not need to know the complex inner workings of a car to be able to accelerate in a car. All the driver needs to do is interact with the pedal to accelerate. The complex systems that control acceleration (like the engine and transmission) are hidden within the car.

### Abstraction vs. Encapsulation
- **Encapsulation** differs from abstraction as encapsulation focuses on how data is hidden and accessed within a class, whereas abstraction focuses on hiding implementation and only exposing essential functionality.
Both encapsulation and abstraction are considered forms of “information hiding”. Encapsulation hides the internal state of an object and its data by restricting access, while abstraction hides implementation complexity.

### References and Resources:
[Association, Composition, and Aggregation] https://www.geeksforgeeks.org/association-composition-aggregation-java/