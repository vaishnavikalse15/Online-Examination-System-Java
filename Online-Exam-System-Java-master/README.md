# Online Examination System

## About the Project

Online Examination System is a web-based application designed to conduct
MCQ-based examinations online. It provides functionality for students to
participate in examinations and for managing examination-related data.

## Technologies Used

- Java
- JSP
- Servlets
- JDBC
- MySQL
- HTML
- CSS
- JavaScript
- Maven

## Features

- Student Registration and Login
- Online MCQ Examination
- Examination Timer
- Question Management
- Automatic Result Calculation
- Result Storage
- Form Validation
- MySQL Database Integration

## Main Modules

### Student Module

- Student registration
- Student login
- Attend online examinations
- Answer MCQ questions
- Submit examination
- View examination result

### Examination Module

- Manage examination questions
- Display MCQ questions
- Maintain examination timing
- Submit examination
- Calculate examination result

### Database Module

The application uses MySQL to store and manage examination-related
information. JDBC is used to establish communication between the Java
application and the MySQL database.

## Project Technologies

### Frontend

- JSP
- HTML
- CSS
- JavaScript

### Backend

- Java
- Servlets
- JDBC

### Database

- MySQL

### Build Tool

- Maven

## Application Flow

1. Student registers or logs into the system.
2. The student accesses the available examination.
3. MCQ questions are displayed.
4. The student answers the questions within the given time.
5. The examination is submitted.
6. The system calculates the result.
7. The result is stored in the database and displayed to the student.

## Project Structure

The project follows a Java web application structure using JSP, Servlets,
JDBC and MySQL.

```text
Online-Examination-System
│
├── src
│   └── main
│       ├── java
│       ├── resources
│       └── webapp
│
├── pom.xml
└── README.md
