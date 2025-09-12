## Member Variables

A **member variable** is a variable that is declared inside a class but outside of any method. These variables define the properties or attributes of an object created from the class. Each object gets its own copy of the member variables, which constitutes its unique state.

The term is often used interchangeably with **instance variable** or **field**.

### Key Characteristics:
* **Scope:** They are accessible by all non-static methods within the same class.
* **Lifetime:** A member variable is created when an object is instantiated and is destroyed when the object is destroyed.
* **Purpose:** They hold the data that defines an object's state.

### Example

In the `Circle` class below, `radius` and `color` are member variables. Every `Circle` object will have its own specific radius and color.

```java
class Circle {
    // Member variables
    double radius;
    String color;

    // Method
    double getArea() {
        return 3.14 * radius * radius;
    }
}