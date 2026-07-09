# 📚 QuestionBank – Online Examination & Assessment System

An Online Examination and Question Bank Management System developed using **Spring Boot** that enables administrators, faculty members, and students to efficiently manage online tests, coding assessments, question banks, and results.

The system provides secure authentication, role-based access, test scheduling, automated evaluation of objective questions, coding assessment management, and performance tracking.

---

# 📌 Project Overview

The QuestionBank system is designed to simplify the process of conducting online examinations in educational institutions. It allows faculty members to create question banks, schedule examinations, evaluate student performance, and manage coding assessments, while students can attend exams and view their results through a user-friendly interface.

---

# ✨ Features

## 👨‍💼 Admin Module

- Admin Login
- Dashboard
- Manage Faculty
- View Students
- View Test Statistics
- Manage System Data

---

## 👨‍🏫 Faculty Module

- Faculty Login
- Create Objective Questions
- Create Coding Questions
- Create Test Sections
- Schedule Online Tests
- Manage Question Bank
- View Student Results

---

## 👨‍🎓 Student Module

- Student Registration & Login
- View Available Tests
- Attend Objective Tests
- Attend Coding Assessments
- Submit Answers
- View Results
- Track Coding Progress
- Earn Achievements

---

# 🚀 Technologies Used

## Backend

- Java 17
- Spring Boot
- Spring MVC
- Spring Data JPA
- Hibernate
- Maven

## Frontend

- Thymeleaf
- HTML5
- CSS3
- JavaScript

## Database

- MySQL

## Validation

- Spring Validation

## Development Tools

- Spring Tool Suite (STS)
- Eclipse
- Visual Studio Code
- Git
- GitHub

## Build Tool

- Maven

## Libraries & Dependencies

- Spring Boot Starter Web
- Spring Boot Starter Data JPA
- Spring Boot Starter Thymeleaf
- Spring Boot Validation
- MySQL Connector/J
- Lombok
- Spring Boot DevTools

---

# 🏗️ Project Architecture

```
Presentation Layer
        │
        ▼
Spring MVC Controllers
        │
        ▼
Service Layer
        │
        ▼
Repository Layer (JPA)
        │
        ▼
MySQL Database
```

---

# 📂 Project Structure

```
QuestionBank
│
├── src
│   ├── main
│   │   ├── java
│   │   │
│   │   ├── controller
│   │   ├── service
│   │   ├── repository
│   │   ├── entity
│   │   ├── dto
│   │   └── config
│   │
│   ├── resources
│   │   ├── templates
│   │   ├── static
│   │   ├── application.properties
│
├── pom.xml
└── README.md
```

---

# ⚙️ System Workflow

1. User registers and logs into the system.
2. Authentication verifies user credentials.
3. Role-based dashboard is displayed.
4. Faculty creates questions and coding problems.
5. Faculty schedules examinations.
6. Students attend online tests.
7. Answers are submitted.
8. Objective questions are evaluated automatically.
9. Results are stored in the database.
10. Students can view their scores and achievements.

---

# 🛠️ Modules

## Authentication Module

- Login
- Registration
- Role-Based Authorization

---

## Admin Management

- Faculty Management
- Student Monitoring
- Dashboard Statistics

---

## Faculty Management

- Question Bank
- Coding Questions
- Test Scheduling
- Result Monitoring

---

## Student Dashboard

- Available Tests
- Attempt Exams
- Coding Assessments
- Results
- Achievements

---

# 💾 Database

The application uses **MySQL** as the backend database to store:

- Users
- Faculty
- Students
- Questions
- Options
- Coding Questions
- Tests
- Test Sections
- Results
- Achievements

---

# 📊 Key Functionalities

- Secure Login Authentication
- CRUD Operations
- Online Test Management
- Coding Assessment
- Automatic Result Evaluation
- Student Performance Tracking
- Role-Based Access Control
- Responsive UI

---

# ▶️ Installation

## Clone Repository

```bash
git clone https://github.com/your-username/QuestionBank.git
```

## Open Project

Import the project into:

- Spring Tool Suite (STS)
- Eclipse IDE

---

## Configure Database

Update `application.properties`

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/questionbank
spring.datasource.username=root
spring.datasource.password=your_password
```

---

## Install Dependencies

Maven automatically downloads all required dependencies.

---

## Run the Application

Run

```
QuestionBankApplication.java
```

The application will start on:

```
http://localhost:8080
```

---

# 📌 Future Enhancements

- Email Notifications
- Online Proctoring
- AI-Based Question Recommendation
- Leaderboard
- Certificate Generation
- Analytics Dashboard
- Coding Compiler Integration
- Question Difficulty Analysis

---

# 📖 Learning Outcomes

This project demonstrates knowledge of:

- Core Java
- Object-Oriented Programming
- Spring Boot
- Spring MVC
- Hibernate
- Spring Data JPA
- Thymeleaf
- MySQL
- RESTful Architecture
- MVC Design Pattern
- CRUD Operations
- Authentication & Authorization

---

# 👩‍💻 Author

**Vedhasree Thoudupunoori**

B.Tech – Computer Science Engineering

Java Full Stack Developer | Spring Boot Enthusiast

GitHub: https://github.com/vedhasreevedha40-bot

LinkedIn: www.linkedin.com/in/
vedhasreevedha

---

# 📄 License

This project is developed for educational and learning purposes.
