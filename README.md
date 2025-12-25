# Online Examination System

A web-based examination system built with JSP, Servlets, and MySQL for conducting online tests in Java, PHP, C++, and Python.

## Prerequisites

- **NetBeans IDE** (8.0 or later)
- **GlassFish Server** (4.1.1 or later)
- **MySQL Database** (8.0 or later)
- **JDK** (8 or later)

## Database Setup

### 1. Create Database and Tables

Run the following SQL queries in MySQL:

```sql
-- Create database
CREATE DATABASE IF NOT EXISTS abhidb;
USE abhidb;

-- Main student login table
CREATE TABLE IF NOT EXISTS online_login (
    UNAME VARCHAR(50) PRIMARY KEY,
    UPASS VARCHAR(100) NOT NULL,
    UCONTACT VARCHAR(20),
    JAVA INT DEFAULT 0,
    PHP INT DEFAULT 0,
    CPP INT DEFAULT 0,
    PYTHON INT DEFAULT 0,
    TOTAL INT DEFAULT 0
);

-- Java questions table
CREATE TABLE IF NOT EXISTS java (
    id INT PRIMARY KEY,
    question TEXT NOT NULL,
    option_a VARCHAR(255),
    option_b VARCHAR(255),
    option_c VARCHAR(255),
    option_d VARCHAR(255),
    correct_answer VARCHAR(1)
);

-- PHP questions table
CREATE TABLE IF NOT EXISTS php (
    id INT PRIMARY KEY,
    question TEXT NOT NULL,
    option_a VARCHAR(255),
    option_b VARCHAR(255),
    option_c VARCHAR(255),
    option_d VARCHAR(255),
    correct_answer VARCHAR(1)
);

-- CPP questions table
CREATE TABLE IF NOT EXISTS cpp (
    id INT PRIMARY KEY,
    question TEXT NOT NULL,
    option_a VARCHAR(255),
    option_b VARCHAR(255),
    option_c VARCHAR(255),
    option_d VARCHAR(255),
    correct_answer VARCHAR(1)
);

-- Python questions table
CREATE TABLE IF NOT EXISTS python (
    id INT PRIMARY KEY,
    question TEXT NOT NULL,
    option_a VARCHAR(255),
    option_b VARCHAR(255),
    option_c VARCHAR(255),
    option_d VARCHAR(255),
    correct_answer VARCHAR(1)
);
```

### 2. Database Configuration

The project is configured with:
- **Database Name:** `abhidb`
- **Username:** `root`
- **Password:** `kiran`
- **Port:** `3306`

## Project Setup in NetBeans

### 1. Open Project
- Launch NetBeans IDE
- File → Open Project
- Navigate to project folder and select it

### 2. Configure GlassFish Server
- Right-click project → Properties
- Go to **Run** category
- **Server:** Select GlassFish Server
- **Context Path:** `/OnlineExamination`
- Click **OK**

### 3. Build and Deploy
- Right-click project → Clean and Build
- Right-click project → Deploy
- Right-click project → Run

### 4. Access Application
Open browser and navigate to:
```
http://localhost:8080/OnlineExamination/
```

## Features

- **Student Registration & Login**
- **Multi-subject Exams:** Java, PHP, C++, Python
- **Admin Panel** for question management
- **Result Tracking** and score display
- **Session Management**

## Project Structure

```
online-examination--main/
├── src/java/
│   └── DatabaseConnection.java
├── web/
│   ├── WEB-INF/
│   │   ├── web.xml
│   │   └── lib/mysql-connector-java-8.0.27.jar
│   ├── Login.jsp
│   ├── Register.jsp
│   ├── exam.jsp
│   └── result.jsp
└── README.md
```

## Default Access

- **Students:** Register through registration form
- **Admin:** Access admin panel for question management

## Troubleshooting

### Common Issues:

1. **MySQL Connection Error:**
   - Ensure MySQL service is running
   - Verify credentials in database configuration
   - Check if port 3306 is available

2. **Deployment Failed:**
   - Clean and rebuild project
   - Restart GlassFish server
   - Check server logs for detailed errors

3. **Page Not Found:**
   - Verify context path is set correctly
   - Ensure GlassFish is running on port 8080

## Technologies Used

- **Frontend:** HTML, CSS, JSP
- **Backend:** Java Servlets, JSP
- **Database:** MySQL
- **Server:** GlassFish
- **IDE:** NetBeans

## License

This project is for educational purposes.