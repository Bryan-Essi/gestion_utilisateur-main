User Management API (Gestion Utilisateur)
Description
A secure REST API built with Spring Boot for user management and authentication, featuring JWT-based security and PostgreSQL database integration.

Features
User Management:
Create users with name, email, and BCrypt-encrypted password
Retrieve list of users
Update user information
Delete users
Secure Authentication:
JWT-based authentication (24-hour token validity)
Login functionality using email and password
API Documentation:
Swagger UI integration
Interactive API testing interface
Technologies Used
Spring Boot
Spring Security with JWT
Spring Data JPA
PostgreSQL Database
Swagger/OpenAPI Documentation
BCrypt Password Encryption
Prerequisites
Java JDK (version 8 or higher)
PostgreSQL Database
Maven
IDE (recommended: IntelliJ IDEA or Eclipse)

Database Configuration
The application uses PostgreSQL with the following configuration:
Database Name: userdb
Port: 5432
Username: postgres
Password: root


Installation
Clone the repository
git clone [your-repository-url]
cd gestion_utilisateur

Create PostgreSQL database
CREATE DATABASE userdb;

Build the project
mvn clean install

Usage
Start the application
mvn spring-boot:run

The application will start on port 8080.

Access Swagger Documentation
http://localhost:8080/swagger-ui.html

API Documentation
The API documentation is available at:

Swagger UI: http://localhost:8080/swagger-ui.html
OpenAPI Docs: http://localhost:8080/v3/api-docs
Configuration Properties
Server Configuration
server.port=8080
spring.application.name=gestion_utilisateur

Database Configuration
spring.datasource.url=jdbc:postgresql://localhost:5432/userdb
spring.datasource.username=postgres
spring.datasource.password=root

JPA Configuration
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect

JWT Configuration
Token Expiration: 24 hours (86400000 milliseconds)
Secret Key: Configured in application.properties
Security
All passwords are encrypted using BCrypt
JWT authentication for secure API access
Token validity: 24 hours
Debug logging enabled for security and web filter operations
Logging Configuration
Debug logging is enabled for:

Spring Security
Request Filtering
Swagger/OpenAPI Documentation
Development Notes
The application uses JPA's auto-update feature for database schema
SQL queries are logged in console for debugging
Swagger UI is configured for API testing and documentation
API Testing
Start the application
Open Swagger UI (http://localhost:8080/swagger-ui.html)
Test the endpoints using the interactive interface
Contributing
Fork the repository
Create a feature branch
Commit your changes
Push to the branch
Open a Pull Request
