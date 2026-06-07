# ☕ Java Academic Projects Collection

This directory contains a suite of Java applications developed to demonstrate software design patterns, graphical user interfaces (GUI), database integrations (MySQL, SQLite), and core Object-Oriented Programming (OOP) concepts.

---

## 📂 Sub-Projects Overview

| Project Path | UI Stack | Database | Description |
|--------------|----------|----------|-------------|
| [**meal plan managment system/meal plan managment system**](file:///C:/Users/abdo2/OneDrive/Desktop/projects%20gam3a/java%20project/meal%20plan%20managment%20system/meal%20plan%20managment%20system) | Java Swing | MySQL | Enterprise-grade healthy meal plan subscription application. Full OOP model (Inheritance, Polymorphism, Encapsulation, Abstraction), multi-threaded database queries, custom exception checks, client ratings, and analytics reports. |
| [**MealPlanManagementSystem**](file:///C:/Users/abdo2/OneDrive/Desktop/projects%20gam3a/java%20project/MealPlanManagementSystem) | Java Swing | SQLite / MySQL | A Maven-based standalone database variant of the Meal Plan System. |
| [**MyJavaFXApp**](file:///C:/Users/abdo2/OneDrive/Desktop/projects%20gam3a/java%20project/MyJavaFXApp) | JavaFX | *None* | A template boilerplate project configured for compiling modern JavaFX interfaces via Maven. |
| [**mySQL Connector1 - Book Inventory**](file:///C:/Users/abdo2/OneDrive/Desktop/projects%20gam3a/java%20project/mySQL%20Connector1%20-%20Book%20Inventory/mySQLConnector1) | Console | MySQL (JDBC) | A database client demonstrating Java Database Connectivity (JDBC) using SQL drivers to query, insert, and update a library book inventory schema. |

---

## 🛠️ Technology Stack

* **Language**: Java SE 17+
* **Build System**: Maven (managed by `pom.xml` dependencies)
* **GUI Libraries**: Java Swing (with custom look-and-feel), JavaFX SDK
* **Database Drivers**: MySQL Connector/J, SQLite JDBC Driver
* **Connection Pool**: Apache Commons DBCP2 (used in the primary Meal Plan application)

---

## 🚀 Setup & Installation

Each folder is a self-contained Maven project. To run any of them:

### 1. Prerequisites
- Install **Java Development Kit (JDK) 17** or higher.
- Install **Apache Maven 3.6+**.
- Set up a running **MySQL Server** (where database connections are required).

### 2. General Build Command
Navigate to the directory of the target project and compile dependencies:
```bash
mvn clean install
```

### 3. Detailed Documentation
To see setup details, schemas, and configurations:
- For the primary Swing subscription platform, open [meal plan management system README](file:///C:/Users/abdo2/OneDrive/Desktop/projects%20gam3a/java%20project/meal%20plan%20managment%20system/meal%20plan%20managment%20system/README.md).
- For the Book Inventory JDBC manager, open [Book Inventory README](file:///C:/Users/abdo2/OneDrive/Desktop/projects%20gam3a/java%20project/mySQL%20Connector1%20-%20Book%20Inventory/mySQLConnector1/README.md).
- For the JavaFX bootstrap, open [MyJavaFXApp README](file:///C:/Users/abdo2/OneDrive/Desktop/projects%20gam3a/java%20project/MyJavaFXApp/README.md).
