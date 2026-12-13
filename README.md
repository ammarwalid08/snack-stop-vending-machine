# Snack Stop – Java Vending Machine System

A Java-based vending machine application developed using Object-Oriented Programming (OOP). The system provides customer and operator functionalities through a console interface and a graphical user interface (GUI) built with Java Swing.

## Project Features

### Customer Functionalities
- Browse available products.
- Select products by slot number.
- Insert money and complete purchases.
- Check account balance.
- Request refunds.

### Operator Functionalities
- Restock existing product slots.
- Add new product slots.
- View inventory.
- Monitor total sales.
- Remove expired products.

### Vending Machine Management
- Product availability checking.
- Inventory and quantity management.
- Payment processing.
- Product dispensing.
- Expiry date tracking.

## Technologies Used

- Java
- Java Swing
- Object-Oriented Programming
- ArrayList
- LocalDate
- UML Class Diagrams

## OOP Concepts Applied

- **Encapsulation:** Organizing data and methods within classes.
- **Inheritance:** Snack, Drink, and Sandwich inherit from the abstract Product class.
- **Abstraction:** Using abstract classes to define common product behavior.
- **Polymorphism:** Implementing product-specific behavior through overridden methods.
- **Interfaces:** Using the Dispensible interface to define dispensing behavior.

## Project Structure

```text
vendingmachine/
│
├── Main.java
├── VendingGUI.java
│
├── machine/
│   ├── ProductSlot.java
│   └── VendingMachine.java
│
├── payment/
│   └── CashBox.java
│
├── products/
│   ├── Product.java
│   ├── Snack.java
│   ├── Drink.java
│   ├── Sandwich.java
│   └── Dispensible.java
│
└── users/
    ├── Customer.java
    └── Operator.java
```

## System Design

The project was designed using a UML Class Diagram to illustrate the classes, attributes, methods, and relationships between the different components of the system.

## How to Run

1. Open the project in NetBeans.
2. Locate the Main class to run the console application.
3. Run the VendingGUI class to launch the graphical interface.

---

**Project:** Snack Stop  
**Language:** Java  
**Type:** Object-Oriented Programming Project
