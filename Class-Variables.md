## Class Variables

A **class variable**, also known as a **static variable**, is a variable that belongs to the class itself, not to any individual object or instance. This means there is only one copy of the variable in memory, and it is shared among all objects created from that class.

If any object changes the value of a class variable, the new value is visible to all other objects of that class.

### Key Characteristics:

* **Shared:** There is only one copy of a class variable, and it's shared by all instances of the class.
* **Keyword:** In many languages (like Java, C++, C#), class variables are declared using the `static` keyword.
* **Lifetime:** They are created when the class is loaded into memory and exist for the entire duration of the program.
* **Access:** They can be accessed directly using the class name, without needing to create an instance (e.g., `ClassName.variableName`).

### Example

In this `Game` class, `playerCount` is a class variable. It tracks the total number of players across all instances of the game.

```java
class Game {
    // Instance variable (each game has its own name)
    String gameName;

    // Class variable (shared across all Game objects)
    static int playerCount = 0;

    public Game(String name) {
        this.gameName = name;
        playerCount++; // Increments the single, shared variable
    }
}

// --- How it works ---
// Game.playerCount is 0
// Game game1 = new Game("Chess");  // playerCount is now 1
// Game game2 = new Game("Checkers"); // playerCount is now 2