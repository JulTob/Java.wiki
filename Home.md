# Welcome to Java 🚀

Java is one of the most widely used programming languages in the world. It powers enterprise systems, Android apps, scientific tools, financial platforms, and _large scale_ backend infrastructures. This wiki is a practical, _example driven_ space to learn Java step by step: from the fundamentals to more advanced concepts.

The goal is simple: understand what Java is doing.

---

Learning Java is about designing how programs are structured and how systems communicate.

# The Java Cycle
- Start small. 
- Run code. 
- Modify it. 
- Break it. 
- Fix it. 
- Repeat.

---

## Your First Java Program

Every Java program starts with a class and a `main` method. This is the entry point where execution begins.

```java
public class MyFirstJavaProgram {

    /*
     * This is the entry point of the program.
     * When you run the file, Java starts here.
     */
    public static void main(String[] args) {

        System.out.println("Hello, World!");
        //-- Prints text followed by a new line

    }
}
```

Key ideas:

- A **class** is the container of code.
- The **main method** is the program’s starting point.
- `System.out.println` sends text to the console.

---

## Variables and Basic Types

Java is strongly typed. Every variable has a declared type.

```java
String greeting = "Hello";     // Text
int myNumber = 4;              // Integer
double myDouble = 3.21;        // Decimal number

System.out.print(greeting + " world");
```

Common primitive types:

- `int` → integers
- `double` → decimal numbers
- `boolean` → true/false
- `char` → single character

Objects like `String` are reference types.

---

## Arithmetic and Operators

```java
int myNumber = 4;

int myNumberII = 5;

myNumberII++;          // Increment by 1
myNumberII -= myNumber;
myNumberII *= myNumber;
myNumberII += myNumber;
myNumberII /= myNumber;

int result = myNumber + myNumberII;

System.out.println(result);
```

Operators follow _standard_ mathematical intuition:

- `+` addition
- `-` subtraction
- `*` multiplication
- `/` division
- `++` increment
- `--` decrement

---

## Booleans and Logic

```java
boolean myTruth = true;

myTruth = (5 <= 4);
myTruth = (5 == 4);
myTruth = (5 != 4);

myTruth = !myTruth;        // Negation

boolean myTruthII = true;

myTruth = myTruth && myTruthII;   // AND
myTruth = myTruth || myTruthII;   // OR
```

Logical operators:

- `&&` → AND
- `||` → OR
- `!` → NOT

---

## Conditionals (Decision Making)

```java
if (myTruth) {
    System.out.println("True");
    }
```

With alternatives:

```java
if (myTruth) {
    System.out.println("True");
} else {
    System.out.println("False");
}
```

Multiple branches:

```java
if (myTruth) {
    System.out.println("True");
} else if (myTruthII) {
    System.out.println("False, True");
} else {
    System.out.println("False");
}
```

---

## Working with Strings and Methods

```java
String myString = "What";
String myStringII = "What";

boolean same = myString.equals(myStringII);  // Compare contents
```

Important:  
Use `.equals()` to compare strings — not `==`.

---



