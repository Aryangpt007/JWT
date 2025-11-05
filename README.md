# JWT - Java Programming Projects

A collection of Java programming assignments and projects demonstrating various concepts including object-oriented programming, data structures, exception handling, interfaces, and GUI development using applets.

## Repository Structure

### 📁 Exception Handling Projects

#### `A7/` - Custom Exception for Number Range Validation
- **Demo.java** - Main program that calculates factorials with range validation
- **MyNumRangeExcep.java** - Custom exception class for validating numbers within a specified range (0-12)
- **Purpose**: Demonstrates custom exception handling and factorial calculation for command-line arguments

#### `A8/` - String Matching with Custom Exception
- **Demo.java** - Program that validates input string against "India"
- **NoMatchExcep.java** - Custom exception thrown when string doesn't match expected value
- **Purpose**: Shows exception handling with stack trace analysis and string comparison

---

### 📁 Object-Oriented Programming

#### `Employee/` - Employee Management System
- **Employee.java** - Abstract base class defining employee properties (name, address, basic salary)
- **NormalEmployee.java** - Concrete class for regular employees
- **BonusEmployee.java** - Concrete class for employees with bonus calculations
- **Demo.java** - Driver program demonstrating employee objects
- **Purpose**: Demonstrates abstract classes, inheritance, and polymorphism

#### `Interface_Shapes/` - Geometric Shapes with Interface
- **Shape.java** - Interface defining `getArea()` and `getPerimeter()` methods
- **Circle.java** - Circle implementation of Shape interface
- **Rectangle.java** - Rectangle implementation of Shape interface
- **RtTriangle.java** - Right triangle implementation of Shape interface
- **Demo.java** - Driver program for testing shape implementations
- **Purpose**: Demonstrates interface implementation and polymorphism with geometric calculations

---

### 📁 Data Structures

#### `Stack/` - Stack Data Structure Implementation
- **Stack.java** - Custom stack implementation using arrays
  - Methods: `push()`, `pop()`, `isEmpty()`, `isFull()`, `disp()`
  - Tracks size, top pointer, and element count
- **StackDriver.java** - Test driver for stack operations
- **Purpose**: Demonstrates array-based stack data structure with basic operations

#### `Vector_ToDo/` - To-Do List Application
- **ToDoList.java** - To-do list manager using Java Vector
  - Methods: `add()`, `edit()`, `delete()`, `display()`, `search()`
- **Demo.java** - Driver program for to-do list operations
- **Purpose**: Shows practical use of Java Collections (Vector) for managing dynamic lists

---

### 📁 Database Management

#### `Student_DB/` - Student Database System
- **Student.java** - Student class with fields:
  - Personal info: PRN, name, age, date of birth
  - Academic info: 6 subject marks, total marks, percentage, grade, rank
- **StudentDatabase.java** - Database management operations
- **Student_DB_Driver.java** - Main driver program
- **Purpose**: Demonstrates object modeling for database-like operations with student records

---

### 📁 GUI Applications (Applets)

#### `Calculator Applet/` - Calculator Application
- **CalciApplet.java** - Java applet implementing a calculator
- **Demo.html** - HTML file to run the calculator applet
- **Purpose**: Demonstrates GUI development with Java applets for arithmetic operations

#### `Circle Applet/` - Circle Drawing Application
- **Circle.java** - Circle class with geometric properties
- **CircleApplet.java** - Applet for drawing and manipulating circles
- **Demo.html** - HTML file to run the circle applet
- **Purpose**: Shows graphics programming and visual rendering in Java applets

---

### 📁 Mathematical Applications

#### `RationalCalculator/` - Rational Number Calculator
- **Rational.java** - Class representing rational numbers (numerator/denominator)
- **RationalCalci.java** - Calculator operations for rational numbers
- **ZeroException.java** - Custom exception for division by zero handling
- **Demo.java** - Driver program for rational number operations
- **Purpose**: Demonstrates mathematical modeling and custom exception handling

---

## Key Concepts Demonstrated

### Core Java Concepts
- **Object-Oriented Programming**: Abstract classes, inheritance, interfaces, polymorphism
- **Exception Handling**: Custom exceptions, try-catch blocks, stack trace analysis
- **Data Structures**: Array-based stack, Vector collections
- **Java Collections**: Vector class for dynamic data management

### Advanced Topics
- **GUI Development**: Java applets with AWT/Swing components
- **Mathematical Modeling**: Rational numbers, geometric calculations
- **Database Concepts**: Student record management system
- **Input/Output**: BufferedReader, command-line arguments, user interaction

### Programming Best Practices
- Encapsulation with private fields and public methods
- Abstract class design patterns
- Interface-based programming
- Custom exception hierarchies
- Separation of concerns (model-view pattern)

---

## How to Run

### Console Applications
```bash
# Compile Java files
javac <Directory>/*.java

# Run the demo/driver class
java <Directory>/Demo

# Example: Running the Stack program
javac Stack/*.java
java Stack/StackDriver
```

### Applet Applications
```bash
# Compile the applet
javac "Calculator Applet"/*.java

# Open the HTML file in a browser or use appletviewer
appletviewer "Calculator Applet"/Demo.html
```

### Command-Line Arguments
Some programs accept command-line arguments:
```bash
# A7 - Factorial calculation (numbers should be 0-12)
java A7/Demo 5 7 10

# Expected output: Factorial of each number
```

---

## Technologies Used
- **Language**: Java
- **GUI Framework**: Java AWT/Applets
- **Collections**: Vector
- **Date/Time**: java.time.LocalDate
- **I/O**: BufferedReader, InputStreamReader

---

## Project Structure Summary
```
JWT/
├── A7/                    # Exception handling - Number range validation
├── A8/                    # Exception handling - String matching
├── Employee/              # OOP - Employee management system
├── Interface_Shapes/      # Interfaces - Geometric shapes
├── Student_DB/            # Database - Student records
├── Stack/                 # Data structures - Stack implementation
├── Vector_ToDo/           # Collections - To-do list with Vector
├── Calculator Applet/     # GUI - Calculator applet
├── Circle Applet/         # GUI - Circle drawing applet
└── RationalCalculator/    # Math - Rational number operations
```

---

## Notes
- This repository appears to be a collection of academic assignments demonstrating various Java programming concepts
- Each directory is self-contained with its own Demo/Driver program
- Applets require Java applet viewer or browser with Java plugin support
- Some programs use deprecated technologies (Applets) for educational purposes

---

## License
Educational project - meant for learning purposes.
