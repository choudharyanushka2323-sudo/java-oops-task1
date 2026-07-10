# ☕ Java OOP Basics

A beginner-friendly Java project covering core Object-Oriented Programming concepts, written as part of a structured learning goal.

---

## 📌 Project Goal

Understand Java basics and object-oriented programming concepts by writing practical programs that demonstrate real-world OOP design.

---

## 📁 Project Structure

```
java-oop-basics/
├── basics/
│   ├── LoopsDemo.java        # for, while, do-while loops
│   ├── ConditionsDemo.java   # if-else, switch statements
│   └── ArraysDemo.java       # 1D and 2D arrays
├── oop/
│   ├── Animal.java           # Base class (inheritance)
│   ├── Dog.java              # Subclass with polymorphism
│   ├── Cat.java              # Another subclass
│   └── Person.java           # Encapsulation with getters/setters
└── README.md
```

---

## 🚀 How to Run

**Prerequisites:** Java JDK 8 or higher installed.

```bash
# Compile a file
javac basics/LoopsDemo.java

# Run it
java basics.LoopsDemo
```

Or open the project in **IntelliJ IDEA** or **Eclipse** and run directly.

---

## 🧠 OOP Concepts Used

### 1. 🔒 Encapsulation
Wrapping data (fields) inside a class and controlling access through **getters and setters**.

```java
public class Person {
    private String name;  // private = hidden from outside

    public String getName() { return name; }         // getter
    public void setName(String name) { this.name = name; }  // setter
}
```
> **Why it matters:** Protects data from being accidentally changed. You control what gets in and out.

---

### 2. 🧬 Inheritance
A child class **inherits** fields and methods from a parent class using `extends`.

```java
public class Animal {
    public void speak() { System.out.println("..."); }
}

public class Dog extends Animal {
    @Override
    public void speak() { System.out.println("Woof!"); }
}
```
> **Why it matters:** Avoids code duplication. Common behavior lives in one place.

---

### 3. 🎭 Polymorphism
The same method behaves **differently** depending on the object calling it.

```java
Animal a = new Dog();
a.speak();  // prints "Woof!" — not "..."
```
> **Why it matters:** Write flexible code that works with many object types through one interface.

---

### 4. 🧱 Classes & Objects
A **class** is a blueprint; an **object** is a real instance of it.

```java
Person p = new Person();   // object created from class
p.setName("Anjali");
System.out.println(p.getName());  // Anjali
```

---

## ✅ What I Learned

- How to write Java programs using loops, conditions, and arrays
- How to design classes with proper encapsulation
- How inheritance and polymorphism reduce code repetition
- The difference between a class (blueprint) and an object (instance)

---

## 🛠️ Tools Used

- Java JDK 17
- VS Code / IntelliJ IDEA
- Git & GitHub

---

## 👤 Author

**[anushka choudhary]**  
[LinkedIn](https://www.linkedin.com/in/anushka-choudhary-8529a22a8/?skipRedirect=true) | [GitHub]( https://github.com/choudharyanushka2323-sudo)# java-oops-task1
