# 📘 SQL Agent – Project Wiki

Welcome to the official documentation of the **SQL Agent Backend System**, a powerful FastAPI-based service that empowers users to connect, query, and interact with their PostgreSQL databases using natural language. This backend is designed for developers, data analysts, and AI enthusiasts who want a seamless experience from schema visualization to AI-generated SQL queries.

---

## 🚀 Overview

This system provides:

- 🔐 **Secure User Authentication**  
- 🗃️ **Multi-Database Connection Support**  
- 🤖 **Natural Language to SQL Conversion using Gemini AI**  
- 📊 **Schema Visualization and Query Execution**  
- 🧾 **Query History Logging and Management**

---

## 🧩 Tech Stack

| Component          | Tech Used               |
|-------------------|-------------------------|
| API Framework      | FastAPI                |
| ORM                | SQLModel (SQLAlchemy)  |
| AI Integration     | Google Gemini AI       |
| Database           | PostgreSQL             |
| Encryption         | Fernet (Cryptography)  |
| Authentication     | JWT (JSON Web Token)   |

---

## 🧠 Core Features

### ✅ Natural Language SQL Agent
Convert human language into valid SQL using Google Gemini AI, supporting intelligent query generation and schema awareness.

### 🧱 Database Schema Visualization
Easily fetch table and column metadata to visualize and understand your connected databases.

### 🔐 User Authentication & Security
Includes:
- Secure JWT-based authentication
- Hashed user passwords
- Encrypted database credentials

### 📜 Query History
Each executed query is logged with:
- Original prompt
- Generated SQL
- Execution result or error message
- Timestamp

---

## 🔗 Key API Endpoints

| Endpoint                        | Method | Description                      |
|---------------------------------|--------|----------------------------------|
| `/signup`                       | POST   | Register a new user              |
| `/login`                        | POST   | Authenticate and get token       |
| `/databases`                    | POST   | Add a new database               |
| `/agent/generate-sql`           | POST   | Generate SQL from prompt         |
| `/agent/execute-sql`            | POST   | Execute SQL on selected DB       |
| `/agent/visualize-schema`       | GET    | Get database schema info         |

---

## 🔧 Environment Variables

Make sure the following variables are configured:

- `GEMINI_API_KEY` – for Gemini AI access  
- `FERNET_KEY` – for encrypting DB credentials  
- PostgreSQL connection config (host, port, etc.)

---

## 🔒 Security Practices

- Passwords stored as hashes  
- Database passwords encrypted using `cryptography.fernet`  
- JWT tokens for route protection  
- AI prompt input/output sanitized  

---

## 📦 Dependencies

```bash
fastapi
sqlmodel
sqlalchemy
cryptography
pydantic
httpx
google-generativeai
