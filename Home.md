# Smart Library Management System (SLMS)


-- By Vijay Kant Thakur Lohar
     (st id: 22328476)


## Overview
The Smart Library Management System (SLMS) is an object-oriented software system developed to support the management of library operations. The system allows members to search, borrow, return, and reserve books while maintaining an organised record of library resources.

This project was developed as part of the **COM5012 Object-Oriented Programming module**. The system demonstrates the use of important Object-Oriented Programming (OOP) concepts such as **inheritance, encapsulation, and polymorphism**.

The aim of the system is to improve the efficiency of managing books and users in a library environment by providing a structured and modular software solution.

---

## System Features

The Smart Library Management System provides the following core features:

- Members can search for books by title.
- Members can borrow books if they are available.
- Members can return borrowed books.
- Members can reserve books that are currently unavailable.
- The system keeps track of book status (Available, Borrowed, Reserved).
- Borrowing limits are enforced for members.
- The library maintains a collection of books and registered members.

---

## Object-Oriented Design

The system is designed using multiple classes to represent different entities in the library system.

### Main Classes

**User**
- Represents a general user of the system.
- Contains common information such as ID and name.

**Member**
- Inherits from the User class.
- Allows users to borrow, return, and reserve books.

**Librarian**
- Also inherits from the User class.
- Responsible for managing library operations.

**Book**
- Represents books stored in the library.
- Stores information such as title, author, and status.

**Library**
- Manages the collection of books and registered members.
- Handles searching, borrowing, returning, and reserving books.

---

## Object-Oriented Concepts Used

The system demonstrates the following OOP principles:

**Inheritance**
- The `Member` and `Librarian` classes inherit from the `User` class.

**Encapsulation**
- Class attributes are kept private and accessed through methods.

**Polymorphism**
- Different classes implement the `role()` method in different ways.

---

## Purpose of the Project

The main purpose of this project is to demonstrate how object-oriented programming principles can be applied to design and implement a real-world system. The SLMS shows how classes and their relationships can be used to organise system functionality in a structured way.

---

## Technologies Used

- C# / .NET
- Object-Oriented Programming
- GitHub
- UML Class Diagrams


---

## Repository Structure

The repository contains the following sections:

- **Source Code** – Implementation of the Smart Library Management System.
- **Wiki** – Documentation including system design, pseudo-code, and testing.
- **Class Diagram** – UML diagram representing the system architecture.

---
