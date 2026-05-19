# attendance-management-system

# Smart Attendance Management System

A full-stack Attendance Management System designed to simplify and automate student attendance tracking within educational institutions. The platform provides secure authentication, real-time attendance management, centralized record storage, analytics, and reporting features to improve academic administration efficiency.

---

# Features

- Secure User Authentication
- Role-Based Access Control
- Student Attendance Management
- Real-Time Attendance Tracking
- Attendance Report Generation
- Attendance Analytics Dashboard
- Subject-wise Attendance Records
- Automated Data Management
- REST API Architecture
- Responsive and Scalable Backend

---

# Tech Stack

## Backend
- Java
- Spring Boot
- Spring Security
- Spring Data JPA
- Hibernate
- REST APIs

## Database
- MySQL

## Tools & Technologies
- Maven
- Lombok
- Git & GitHub
- IntelliJ IDEA
- Postman

---

# Project Structure

```bash
attendance-management-system
│
├── src/main/java/com/attendance
│   │
│   ├── controller
│   ├── service
│   ├── repository
│   ├── entity
│   ├── dto
│   ├── config
│   └── AttendanceSystemApplication.java
│
├── src/main/resources
│   └── application.properties
│
└── pom.xml
```

---

# Modules

## Authentication Module
Handles secure login and access management for administrators, teachers, and students.

## Attendance Module
Allows attendance marking, updating records, and tracking student participation.

## Reporting Module
Generates attendance reports and attendance summaries for academic analysis.

## Analytics Module
Provides attendance statistics, attendance trends, and student participation insights.

---

# Database Configuration

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/attendance_db
spring.datasource.username=root
spring.datasource.password=yourpassword

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

---

# API Endpoints

## Mark Attendance

```http
POST /attendance/mark
```

### Request Body

```json
{
  "date":"2026-05-20",
  "status":"PRESENT",
  "student":{
      "id":1
  }
}
```

---

# Future Enhancements

- JWT Authentication
- Mobile Application
- AI-Based Attendance Analytics
- Email Notifications
- Low Attendance Alerts
- Dashboard Visualizations
- Excel/PDF Report Export
- Cloud Deployment

---

# Objectives

- Reduce manual attendance workload
- Improve attendance tracking accuracy
- Provide centralized attendance management
- Generate real-time academic insights
- Improve institutional productivity

---

# Screenshots

(Add project screenshots here)

---

# Installation & Setup

## Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/attendance-management-system.git
```

## Open Project

Open the project in IntelliJ IDEA.

## Configure Database

Create MySQL database:

```sql
CREATE DATABASE attendance_db;
```

## Run Application

Run:

```bash
AttendanceSystemApplication.java
```

Server starts at:

```bash
http://localhost:8080
```

---

# Author

- Harshita Sultanpure

---

# Conclusion

The Smart Attendance Management System provides an efficient, scalable, and secure solution for managing student attendance digitally. The project focuses on improving academic administration through automation, real-time data processing, and centralized attendance management.
