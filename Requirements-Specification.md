# 📄 Requirements Specification

This document outlines the functional and non-functional requirements for the **Library Management System**, as part of the CCE2233 Requirements Engineering Lab 3.

---

## 📚 Sample Requirements: Library Management System

### ✅ Functional Requirements

| ID    | Description                                                                 |
|-------|-----------------------------------------------------------------------------|
| FR01  | The system shall allow users to register and log in.                        |
| FR02  | The system shall allow users to search for books by title, author, or ISBN. |
| FR03  | The system shall allow users to borrow available books.                     |
| FR04  | The system shall allow users to return borrowed books.                      |
| FR05  | The system shall allow an admin to add, update, or remove books.            |
| FR06* | The system shall allow users to view their borrowing history.               |
| FR07* | The system shall notify users via email about due dates.                    |

![Use case diagram](https://github.com/user-attachments/assets/484a85d3-14f7-4811-a31d-00b6d5d67f3b)

> *Note: FR06 and FR07 are optional features.*

---

### ⚙️ Non-Functional Requirements

| ID     | Description                                                       |
|--------|-------------------------------------------------------------------|
| NFR01  | The system should be available 99% of the time.                   |
| NFR02  | The system shall respond to user queries within 2 seconds.        |
| NFR03  | The system shall support up to 100 concurrent users.              |
| NFR04* | The system interface should be mobile-friendly.                   |

> *Note: NFR04 is an optional requirement.*
