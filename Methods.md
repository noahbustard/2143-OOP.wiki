## Methods

A **method** is a block of code or a collection of statements that are grouped together to perform a specific action or operation. In object-oriented programming, methods define the **behavior** of an object.

They are declared within a class and are essential for manipulating the data (instance variables) of an object. When you call a method, you are telling an object to perform an action.

### Key Components of a Method:
* **Method Name:** The unique name used to identify and call the method.
* **Parameters (or Arguments):** The data that you can pass into the method for it to work with. A method can have zero or more parameters.
* **Return Type:** The data type of the value the method sends back after it has completed its task. If a method does not return a value, its return type is specified as `void`.
* **Method Body:** The set of instructions inside the method, enclosed in curly braces `{}`, that are executed when the method is called.

### Example

In this `Calculator` class, `add` is a method that takes two integer parameters (`a` and `b`) and returns their sum.

```java
class Calculator {

    // This