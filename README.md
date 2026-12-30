# 📚 Kitab Exchange API

A FastAPI-powered platform that helps Delhi University students buy and sell second-hand books.

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Problem Statement](#-problem-statement)
- [Key Features](#-key-features)
- [Technology Stack](#-technology-stack)
- [Project Architecture](#-project-architecture)
- [Project Structure](#-project-structure)
- [Installation and Setup](#-installation-and-setup)
- [Running the Application](#-running-the-application)
- [API Documentation](#-api-documentation)
- [Authentication](#-authentication)
- [Database Design](#-database-design)
- [Future Enhancements](#-future-enhancements)
- [Author](#-author)

---

## 🎯 Project Overview

Kitab Exchange API is a RESTful backend application developed using FastAPI that enables Delhi University students to exchange second-hand books. Students can register themselves, list books for sale, browse available books, search by title or author, update book details, and mark books as sold.

The application uses SQLModel for database interaction and SQLite for data persistence. API key authentication is implemented to protect write operations. The main objective is to provide a simple and structured platform that makes book exchange easier and more accessible for students.

---

## ❓ Problem Statement

Students often purchase books for their academic requirements but may no longer need them after completing a semester or course. At the same time, other students may be looking for the same books at affordable prices.

This project addresses that problem by providing an API through which:

- Students can register with their basic information.
- Sellers can list books with their prices.
- Buyers can browse and search available books.
- Sellers can update book information.
- Sellers can mark books as sold.

---

## ✨ Key Features

| Feature | Description |
| :--- | :--- |
| 👤 **Student Registration** | Register students with name, email, and college. |
| 📖 **Add Books** | List books with title, author, price, and seller ID. |
| 🔍 **Search Books** | Search books using title or author. |
| 📚 **Browse Books** | Retrieve available books that have not been sold. |
| ✏️ **Update Books** | Update book price and availability status. |
| ✅ **Mark as Sold** | Mark a listed book as sold. |
| 🔐 **API Authentication** | Protect write operations using API key authentication. |
| 🗄️ **Database Integration** | Store student and book information using SQLite. |

---

## 🛠️ Technology Stack

| Technology | Purpose |
| :--- | :--- |
| **Python** | Core programming language |
| **FastAPI** | REST API development |
| **SQLModel** | Database models and ORM operations |
| **SQLite** | Database storage |
| **Uvicorn** | ASGI server |
| **Pydantic** | Data validation through SQLModel schemas |

---

## 🏗️ Project Architecture

The application follows a modular structure that separates API routes, database configuration, authentication, and data models.

High-level application flow:

```text
             Client / API Request
                     |
                     v
               FastAPI App
                  main.py
                     |
          -----------------------
          |                     |
          v                     v
      User Routes           Book Routes
      users.py              books.py
          |                     |
          -----------------------
                     |
                     v
               SQLModel Models
              User / Book
                     |
                     v
                Database
                 SQLite
```

---

## 📂 Project Structure

```text
Kitab_exchange_project/
│
├── main.py
├── database.py
├── auth.py
├── requirements.txt
├── kitaab.db
│
├── models/
│   ├── __init__.py
│   ├── user.py
│   └── book.py
│
└── routes/
    ├── __init__.py
    ├── users.py
    └── books.py
```

### File Responsibilities

| File | Responsibility |
| :--- | :--- |
| `main.py` | Initializes the FastAPI application and registers routers. |
| `database.py` | Configures SQLite, creates tables, and provides database sessions. |
| `auth.py` | Implements API key verification. |
| `models/user.py` | Defines the User database model and user validation schemas. |
| `models/book.py` | Defines the Book database model and book validation schemas. |
| `routes/users.py` | Handles student registration and user listing. |
| `routes/books.py` | Handles book creation, listing, searching, updating, and marking books as sold. |
| `requirements.txt` | Contains the project's Python dependencies. |

---

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone [https://github.com/Amanabhi27/kitab-exchange-api.git](https://github.com/Amanabhi27/kitab-exchange-api.git)
cd kitab-exchange-api
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

### 3. Activate the Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 🚀 Running the Application

Start the FastAPI application using Uvicorn:

```bash
uvicorn main:app --reload
```

Once the application starts, access the following URLs:

| Resource | URL |
| :--- | :--- |
| **API Root** | http://127.0.0.1:8000/ |
| **Swagger UI** | http://127.0.0.1:8000/docs |
| **ReDoc** | http://127.0.0.1:8000/redoc |

---

## 🔗 API Documentation

The application exposes REST API endpoints for managing users and books.

### 👤 User Endpoints

| Method | Endpoint | Description | Authentication |
| :--- | :--- | :--- | :--- |
| `POST` | `/users/` | Register a new student | Required |
| `GET` | `/users/` | Retrieve registered students | Not required |

#### Register a Student

`POST /users/`

Sample request:

```json
{
  "name": "Rahul Sharma",
  "email": "eellis@example.net",
  "college": "Delhi University"
}
```

### 📖 Book Endpoints

| Method | Endpoint | Description | Authentication |
| :--- | :--- | :--- | :--- |
| `POST` | `/books/` | Add a new book | Required |
| `GET` | `/books/` | Retrieve available books | Not required |
| `PATCH` | `/books/{book_id}` | Update book details | Required |
| `PATCH` | `/books/{book_id}/sold` | Mark a book as sold | Required |

#### Add a Book

`POST /books/`

Sample request:

```json
{
  "title": "Introduction to Python",
  "author": "John Smith",
  "price": 350,
  "user_id": 1
}
```

#### Search Books

`GET /books/`

Available query parameters:

| Parameter | Description | Example |
| :--- | :--- | :--- |
| `title` | Search by book title | `?title=Python` |
| `author` | Search by author name | `?author=John` |

Example:

```http
GET /books/?title=Python
```

#### Update Book Details

`PATCH /books/{book_id}`

Sample request:

```json
{
  "price": 300
}
```

#### Mark a Book as Sold

`PATCH /books/{book_id}/sold`

This endpoint updates the book's `is_sold` field to `true`.

---

## 🔐 Authentication

The application uses API key authentication to secure write operations.

The API key must be passed through the request header:

```http
x-api-key: your_api_key
```

Protected operations include:

- Student registration
- Adding a book
- Updating book details
- Marking a book as sold

Requests with an invalid API key receive an HTTP `401 Unauthorized` response.

> **Note:** The current implementation uses a hardcoded API key for demonstration. For production use, configure the key through an environment variable and do not expose real credentials in the repository.

---

## 🗄️ Database Design

The application uses SQLite with SQLModel to manage student and book information.

### User Table

| Field | Description |
| :--- | :--- |
| `id` | Primary key |
| `name` | Student name |
| `email` | Unique email address |
| `college` | College name |

### Book Table

| Field | Description |
| :--- | :--- |
| `id` | Primary key |
| `title` | Book title |
| `author` | Author name |
| `price` | Book price |
| `is_sold` | Indicates whether the book is sold |
| `user_id` | Foreign key referencing the seller |

### Relationship

- One student can list multiple books.
- Each book belongs to one student.
- The relationship is maintained using a foreign key and SQLModel relationships.

---

## 🔮 Future Enhancements

Potential improvements for future versions:

- Student login and registration using JWT authentication.
- Role-based access for buyers and sellers.
- Book categories and filtering.
- Pagination for book listings.
- Book image uploads.
- Payment integration.
- Automated API testing using Pytest.
- Deployment using cloud services.

---

## 👨‍💻 Author

**Aman Abhishek**  
GitHub: Amanabhi27

⭐ If you find this project useful, feel free to explore the repository and contribute!