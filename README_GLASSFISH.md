# Running Online Examination Project with GlassFish in NetBeans

## Prerequisites
1. NetBeans IDE with Java EE bundle (includes GlassFish)
2. MySQL Database Server
3. JDK 8 or later

## Setup Steps

### 1. Database Setup
- Install MySQL and start the service
- Run the `database_setup.sql` script to create the database

### 2. GlassFish Server Setup
- If NetBeans doesn't have GlassFish bundled:
  - Go to Tools → Servers → Add Server
  - Select "GlassFish Server"
  - Download and configure GlassFish if needed
- GlassFish usually runs on port 8080 (HTTP) and 4848 (Admin)

### 3. Project Setup
- Open NetBeans
- File → Open Project
- Select this project folder
- Right-click project → Properties → Run
- Select GlassFish Server
- Set Context Path: /OnlineExamination

### 4. Run Project
- Right-click project → Clean and Build
- Right-click project → Run (or press F6)
- Access at: http://localhost:8080/OnlineExamination/

### 5. GlassFish Admin Console
- Access admin console: http://localhost:4848/
- Default: no username/password required

## Default Login
- Admin: username=admin, password=admin123