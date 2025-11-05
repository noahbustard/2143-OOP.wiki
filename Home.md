## Object-Oriented Programming Definitions  

---  

### **Class**  
A class is a template that defines the attributes (data) and methods (behaviors) that objects created from it will have.  

---  

### **Object**  
An object is a specific instance of a class with its own state and the ability to perform the behaviors defined by the class.  

---  

### **Constructor**  
A constructor is a special method that runs when you create a new object. It sets up the object's initial state, such as assigning default values to its attributes.  

---  

### **Destructor**  
A destructor runs when an object is destroyed (for example, when it goes out of scope). It cleans up resources, such as memory or open files, that the object was using.  

---  

### **Instance**  
An instance is an individual object created from a class. If a class is `Car`, then your own car is an instance of that class.  

---  

### **Instance Variable**  
An instance variable belongs to one specific object. Each object has its own copy of the variable.  

---  

### **Class Variable**  
A class variable is shared by every object of the same class. Updating it through one instance changes it for all instances.  

---  

### **Method**  
A method is a function defined inside a class that describes an action that an object can perform.  

---  

### **Encapsulation**  
Encapsulation is the practice of bundling data and methods together and restricting direct access to the internal state of an object. Access is provided through well‑defined interfaces.  

---  

### **Information Hiding**  
Information hiding means other parts of the program cannot access an object's internal data directly. They interact with the object through its public methods.  

---  

### **Inheritance**  
Inheritance allows one class (the child or subclass) to reuse and extend the properties and behaviors of another class (the parent or superclass).  

---  

### **Polymorphism**  
Polymorphism allows objects of different classes to be treated through a common interface. The same method name can be implemented differently depending on the object's class.  

---  

### **Overloading**  
Overloading is defining multiple functions or operators with the same name that differ in their parameter types or number of parameters. For example, `add()` might add numbers in one case and concatenate strings in another.  

---  

### **Mutable**  
A mutable object can be changed after it is created.  

---  

### **Immutable**  
An immutable object cannot be changed once it is created. To modify its value, you create a new object.  

---  

### **Friend Function**  
In languages like C++, a friend function is allowed to access the private and protected members of a class, even though it is not a member of that class.  

---  

### **Static Keyword**  
The `static` keyword makes a variable or method belong to the class rather than to instances of the class. All objects share the same static members.  

---  

### **Virtual Function**  
A virtual function in a base class is intended to be overridden in derived classes, enabling runtime polymorphism.  

---  

### **Multiple Inheritance**  
Multiple inheritance allows a class to inherit from more than one base class, combining features from each.  

---  

### **Instantiation**  
Instantiation is the process of creating an object from a class.  

---  

### **Operator Overloading**  
Operator overloading allows you to redefine the behavior of built‑in operators (such as `+` or `==`) for your own classes.  

---  

### **Runtime Polymorphism**  
Runtime polymorphism occurs when the decision about which method implementation to call is made at run time rather than at compile time.  

---  

* * * 