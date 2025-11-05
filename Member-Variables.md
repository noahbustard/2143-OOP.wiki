## Member Variables  

A member variable is declared inside a class but outside any method, and it represents an attribute of an object created from that class. Each object has its own copy of these variables, which together describe the object's state. Member variable is another term for an instance variable or field.  

### Key Characteristics  

- **Scope:** Accessible by all instance (non-static) methods in the class.  
- **Lifetime:** Created when an object is instantiated and destroyed when the object is destroyed.  
- **Purpose:** Holds the data that defines an object's state.  

### Example  

In the `Circle` class, `radius` and `color` are member variables. Every `Circle` object has its own radius and color values.  

```cpp  
class Circle {  
    // Member variables  
    double radius;  
    String color;  
    // ...  
}  
```
