# 🚗 Car Rental System (Java Console Application)

## 📌 Overview

This project is a **console-based Car Rental System** developed in Java using Object-Oriented Programming (OOP) principles.
It allows users to rent and return cars through an interactive menu-driven interface.

The system manages cars, customers, and rental transactions efficiently using in-memory data structures.

---

## ✨ Features

* View available cars
* Rent a car based on availability
* Return a rented car
* Auto-generate customer IDs
* Calculate rental cost based on number of days
* Prevent renting unavailable cars
* Maintain active rental records

---

## 🏗️ Project Structure

### 🔹 Classes Used

* **Car**

  * Stores car details (ID, brand, model, price, availability)
* **Customer**

  * Stores customer information
* **Rental**

  * Represents a rental transaction (Car + Customer + Days)
* **CarRentalSystem**

  * Core logic for renting and returning cars
* **Main**

  * Entry point of the application

---

## 🧠 OOP Concepts Used

* **Encapsulation**

  * Private fields with getters
* **Abstraction**

  * Separate classes for entities
* **Composition**

  * Rental class contains Car and Customer
* **Modularity**

  * Organized class-based structure

---

## ⚙️ Technologies Used

* Java
* Collections Framework (`ArrayList`)
* Scanner (for user input)

---

## ▶️ How to Run

1. Clone the repository:

```bash
git clone https://github.com/your-username/car-rental-system.git
```

2. Navigate to the project folder:

```bash
cd car-rental-system
```

3. Compile the code:

```bash
javac Main.java
```

4. Run the application:

```bash
java Main
```

---

## 🖥️ Sample Flow

```
===== Car Rental System =====
1. Rent a Car
2. Return a Car
3. Exit
```

---

## 🔁 Core Logic

### Rent Car:

* Check if car is available
* Mark car as unavailable
* Create rental entry

### Return Car:

* Mark car as available
* Remove rental record

---

## ⚠️ Limitations

* Data is not persistent (stored in memory only)
* No database integration
* No authentication system
* Uses linear search (can be optimized)

---

## 🚀 Future Enhancements

* Convert to Spring Boot REST API
* Add MySQL database integration
* Implement JWT authentication
* Build React frontend
* Add payment system & billing
* Use HashMap for faster lookup (O(1))

---

## 💡 Learning Outcomes

* Strong understanding of OOP concepts
* Hands-on experience with Java collections
* Real-world system design basics
* State management (available vs rented cars)

---

## 👨‍💻 Author

Snehal Chougule

---

## ⭐ If you like this project

Give it a star on GitHub!
