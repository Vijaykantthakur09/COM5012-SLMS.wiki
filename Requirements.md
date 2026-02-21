**Requirements – Smart Library Management System** (SLMS)

# 1. Scope
This project implements a partial Smart Library Management System (SLMS) designed to manage book borrowing operations for library members. The system focuses on core member-related features including searching, borrowing, returning, and reserving books while enforcing defined library rules.

The system is implemented using C# and demonstrates object-oriented programming principles.

# 2. Functional Requirements (FR)
FR1: The system shall display all books including title, author, and current status (Available, Borrowed, Reserved).

FR2: The system shall allow users to search for books by title or author.

FR3: The system shall allow a member to borrow a book only if the book status is Available.

FR4: The system shall enforce a borrowing limit of a maximum of five (5) books per member.

FR5: When a book is borrowed, the system shall:
> * Update its status to Borrowed
> * Assign a due date (14 days from borrowing date)

FR6: The system shall allow a member to return a borrowed book and update the status back to Available.

FR7: The system shall allow a member to reserve a book only if the book status is Borrowed.

FR8: When a book is reserved, the system shall assign a reservation expiry date of three (3) days.

FR9: The system shall automatically clear expired reservations and update the book status to Available.

FR10: The system shall generate a report listing overdue books (books past their due date).

# 3. Non-Functional Requirements (NFR)
NFR1 – Usability:
The system shall provide a clear and structured console-based menu for user interaction.

NFR2 – Reliability:
The system shall validate user input (e.g., menu choices, book IDs) to prevent crashes or runtime errors.

NFR3 – Performance:
Operations such as searching, borrowing, and returning shall execute efficiently using in-memory collections.

NFR4 – Maintainability:
The system shall follow object-oriented design principles including inheritance, encapsulation, and polymorphism to ensure clean and maintainable code.

NFR5 – Scalability (Basic):
The system structure shall allow additional roles (e.g., Librarian, Administrator) to be added in future development.

# 4. Assumptions

***
* The system runs locally as a console application.
*  A sample member is pre-configured for demonstration purposes.
*  Data is stored in memory and does not persist after program termination.