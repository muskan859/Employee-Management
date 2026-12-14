# Employee Management & HR Analytics System Using Python, MySQL and Tkinter

## 1. Project Overview
The Employee Management and HR Analytics System is a desktop application developed using Python, Tkinter, and MySQL.

It allows organizations to manage employee information, departments, salaries, and attendance through an easy-to-use graphical interface.

The application also provides HR analytics to help management understand workforce distribution and salary trends.

## 2. Business Problem
Many small and medium-sized businesses maintain employee information in spreadsheets or paper records.

This creates problems such as:
- Difficulty maintaining employee records.
- Duplicate employee information.
- Slow employee searches.
- Difficulty updating salary details.
- Lack of centralized HR reporting.

This application provides a centralized solution for employee management.

## 3. Project Objectives
- Develop an employee management desktop application.
- Store information in a MySQL database.
- Provide employee CRUD operations.
- Implement employee search and filtering.
- Manage departments and salary information.
- Generate HR analytics reports.

## 4. Technologies Used
- Python
- Tkinter
- MySQL
- mysql-connector-python
- Pandas
- Matplotlib

## 5. Database Structure

### Users
user_id, username, password_hash, role.

### Employees
employee_id, employee_name, gender, age, email, phone, department_id, joining_date, status.

### Departments
department_id, department_name.

### Salaries
salary_id, employee_id, basic_salary, bonus, effective_date.

### Attendance
attendance_id, employee_id, attendance_date, status.

## 6. Application Modules

### Module 1: Login System
Provides secure access to the application using user authentication.

### Module 2: Employee Registration
Allows users to add new employee information.

### Module 3: Employee Management
Supports adding, updating, viewing, and deleting employee records.

### Module 4: Department Management
Allows users to manage departments and employee assignments.

### Module 5: Salary Management
Stores and manages employee salary details.

### Module 6: Employee Search
Searches employees by ID, name, or department.

### Module 7: HR Analytics Dashboard
Displays employee counts, department distribution, salary summaries, and workforce trends.

### Module 8: Report Generation
Exports employee and salary reports to Excel or CSV.

## 7. Key Features
- User login and authentication.
- Add employee records.
- Update employee details.
- Delete employee records.
- Search and filter employees.
- Department management.
- Salary management.
- Attendance tracking.
- Department-wise employee analysis.
- Average salary calculation.
- Highest-paid employee identification.
- Excel and CSV export.

## 8. Data Analysis
The application provides:
- Total Employee Count
- Active Employee Count
- Department-wise Employee Count
- Average Salary
- Highest Salary
- Gender Distribution
- Attendance Summary
- Employee Joining Trends

## 9. Project Folder Structure

employee_management_system/
- main.py
- database.py
- login.py
- employee.py
- department.py
- salary.py
- attendance.py
- dashboard.py
- reports.py
- requirements.txt
- README.md
- database/
  - schema.sql

## 10. Installation and Execution

### Step 1: Clone Repository
git clone YOUR_GITHUB_REPOSITORY_URL

### Step 2: Install Dependencies
pip install -r requirements.txt

### Step 3: Configure MySQL
Create the database and execute the schema.sql file.

### Step 4: Configure Database Connection
Update database credentials in the database configuration file.

### Step 5: Run Application
python main.py

## 11. Expected Deliverables
- Complete Python desktop application
- MySQL database
- Tkinter GUI
- Employee management modules
- HR analytics dashboard
- Database scripts
- Documentation

## 12. Business Benefits
Reduces manual HR work, improves employee record management, provides quick access to employee information, and supports better workforce planning.

## 13. Conclusion
This project demonstrates how Python, MySQL, and Tkinter can be combined to develop a practical employee management application with analytical capabilities.

**Security requirement:** Store hashed passwords rather than plain-text passwords and use parameterized SQL queries.
