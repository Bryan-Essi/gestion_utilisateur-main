# 🧑‍💻 User Management API (Gestion Utilisateur)

A **secure REST API** built with **Spring Boot** for user management and authentication, featuring **JWT-based security** and **PostgreSQL database integration**.

---

## ✨ Features

### 👤 User Management
- Create users with **name, email, and BCrypt-encrypted password**
- Retrieve list of users
- Update user information
- Delete users

### 🔐 Secure Authentication
- **JWT-based authentication** (24-hour token validity)
- Login functionality using **email and password**

### 📖 API Documentation
- **Swagger UI integration**
- Interactive API testing interface

---

## 🛠️ Technologies Used
- Spring Boot
- Spring Security with JWT
- Spring Data JPA
- PostgreSQL Database
- Swagger / OpenAPI Documentation
- BCrypt Password Encryption

---

## 📋 Prerequisites
- **Java JDK** (version 8 or higher)
- **PostgreSQL Database**
- **Maven**
- **IDE** (recommended: IntelliJ IDEA or Eclipse)

---

## 🗄️ Database Configuration
The application uses PostgreSQL with the following configuration:

| Property   | Value       |
|------------|------------|
| Database   | `userdb`   |
| Port       | `5432`     |
| Username   | `postgres` |
| Password   | `root`     |

Create the database:
```sql
CREATE DATABASE userdb;

🚀 Installation
git clone [your-repository-url]
cd gestion_utilisateur

Build the project:
mvn clean install

Run the application:
mvn spring-boot:run

📚 API Documentation

Swagger UI: http://localhost:8080/swagger-ui.html

OpenAPI Docs: http://localhost:8080/v3/api-docs

🔑 JWT

Token Expiration: 24 hours (86400000 ms)

Secret Key: configured in application.properties

🔒 Security

All passwords are encrypted with BCrypt

JWT authentication for secure API access

Token validity: 24 hours

Debug logging enabled for security and request filtering

📝 Development Notes

JPA auto-update for database schema

SQL queries are logged in console

Swagger UI configured for easy API testing

🧪 API Testing

Start the application

Open Swagger UI: http://localhost:8080/swagger-ui.html

Test endpoints using the interactive interface

🤝 Contributing

Fork the repository

Create a new feature branch (git checkout -b feature-name)

Commit your changes (git commit -m "Add new feature")

Push to the branch (git push origin feature-name)

Open a Pull Request
