# Running Online Examination Project in NetBeans

## Prerequisites
1. NetBeans IDE (8.0 or later)
2. Apache Tomcat Server (9.x recommended)
3. MySQL Database Server
4. JDK 8 or later

## Setup Steps

### 1. Database Setup
- Install MySQL and start the service
- Run the `database_setup.sql` script to create the database
- Update database credentials in JSP files if needed

### 2. Server Configuration
- Download Apache Tomcat from https://tomcat.apache.org/
- Extract to a folder (e.g., C:\apache-tomcat-9.x.x)
- In NetBeans: Tools → Servers → Add Server
- Select "Apache Tomcat or TomEE"
- Browse to Tomcat installation folder
- Set admin credentials

### 3. Project Setup
- Open NetBeans
- File → Open Project
- Select this project folder
- Right-click project → Properties → Run
- Select the Tomcat server you configured
- Set Context Path: /OnlineExamination

### 4. Run Project
- Right-click project → Clean and Build
- Right-click project → Run (or press F6)
- Access at: http://localhost:8080/OnlineExamination/

## Default Login
- Admin: username=admin, password=admin123