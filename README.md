# Employee Management System

A comprehensive **Employee Management System** built with SQL that manages employee data, departments, salaries, qualifications, leave records, and payroll operations.

## 📋 Table of Contents

- [Overview](#overview)
- [Database Schema](#database-schema)
- [Features](#features)
- [Installation](#installation)
- [Database Tables](#database-tables)
- [Key Queries](#key-queries)
- [Usage Examples](#usage-examples)
- [HR Insights & Analytics](#hr-insights--analytics)
- [Contributing](#contributing)

---

## Overview

This system provides a complete solution for managing employee information across multiple departments. It tracks employee details, job roles, salary structures, qualifications, leave records, and payroll processing. The system is designed to help HR departments make data-driven decisions for employee management, performance evaluation, and retention strategies.

### Key Objectives:
- Centralize employee information management
- Track salary and bonus allocations
- Monitor employee qualifications and roles
- Manage leave requests and attendance
- Generate comprehensive payroll reports
- Provide HR insights for decision-making

---

## Database Schema

The system uses a normalized database structure with 6 main tables:

```
JobDepartment ──┬──→ Employee ──┬──→ Qualification
                │               ├──→ Leaves
                └──→ SalaryBonus ┴──→ Payroll
```

---

## Features

✅ **Employee Management**
- Store and manage employee personal information
- Track employee assignments to departments and job roles
- Manage employee contact details and email

✅ **Department & Job Management**
- Define job roles and departments
- Set salary ranges for positions
- Manage job descriptions

✅ **Salary & Compensation**
- Track monthly salaries and annual compensation
- Manage bonus allocation by job role
- Process payroll with deductions based on leaves

✅ **Qualification Tracking**
- Record employee qualifications and certifications
- Track qualification acquisition dates
- Align qualifications with job roles

✅ **Leave Management**
- Record employee leaves with reasons
- Track leave patterns and frequency
- Identify burnout risks based on leave patterns

✅ **Payroll Processing**
- Generate payroll records
- Calculate total compensation
- Generate salary reports by department

✅ **Analytics & Insights**
- Department-wise employee and salary analysis
- Employee compensation analysis
- Burnout risk assessment
- Workforce efficiency metrics
- HR recommendations for promotion/salary review

---

## Installation

### Prerequisites
- SQL Server (SQL 2016 or later)
- Database client tool (SQL Server Management Studio, Azure Data Studio, etc.)

### Setup Steps

1. **Create Database**
   ```sql
   USE UNIVERSITY;
   ```

2. **Run the SQL Script**
   - Open the `EMPLOYEE MANAGEMENT SYSTEM - SQL.sql` file
   - Execute all queries to create tables and insert sample data

3. **Verify Installation**
   ```sql
   SELECT COUNT(*) AS Total_Employees FROM Employee;
   ```

---

## Database Tables

### 1. **JobDepartment**
Stores job roles and department information

| Column | Type | Description |
|--------|------|-------------|
| Job_ID | INT (PK) | Unique job identifier |
| jobdept | VARCHAR(50) | Department name (IT, HR, Finance, Sales, Marketing) |
| name | VARCHAR(100) | Job role name |
| description | TEXT | Job description |
| salaryrange | VARCHAR(50) | Salary range for the position |

**Sample Data:**
- Software Developer (IT): 4-8 LPA
- HR Executive (HR): 3-6 LPA
- Accountant (Finance): 4-7 LPA
- Sales Executive (Sales): 3-7 LPA
- Marketing Specialist (Marketing): 4-8 LPA

---

### 2. **SalaryBonus**
Manages salary and bonus information for each job role

| Column | Type | Description |
|--------|------|-------------|
| salary_ID | INT (PK) | Unique salary record ID |
| Job_ID | INT (FK) | Reference to JobDepartment |
| amount | DECIMAL(10,2) | Monthly salary amount |
| annual | DECIMAL(10,2) | Annual salary |
| bonus | DECIMAL(10,2) | Annual bonus amount |

---

### 3. **Employee**
Core employee information

| Column | Type | Description |
|--------|------|-------------|
| emp_ID | INT (PK) | Unique employee ID |
| firstname | VARCHAR(50) | Employee's first name |
| lastname | VARCHAR(50) | Employee's last name |
| gender | VARCHAR(10) | Gender |
| age | INT | Employee age |
| contact_add | VARCHAR(100) | Contact address |
| emp_email | VARCHAR(100) | Email (unique) |
| emp_pass | VARCHAR(50) | Password |
| Job_ID | INT (FK) | Job role assignment |

**Sample:** 10 employees across 5 departments

---

### 4. **Qualification**
Employee qualifications and certifications

| Column | Type | Description |
|--------|------|-------------|
| QualID | INT (PK) | Qualification record ID |
| Emp_ID | INT (FK) | Employee reference |
| Position | VARCHAR(50) | Position title |
| Requirements | VARCHAR(255) | Qualification details (B.Tech, MBA, CA, etc.) |
| Date_In | DATE | Date acquired |

---

### 5. **Leaves**
Employee leave records

| Column | Type | Description |
|--------|------|-------------|
| leave_ID | INT (PK) | Leave record ID |
| emp_ID | INT (FK) | Employee reference |
| date | DATE | Leave date |
| reason | TEXT | Reason for leave |

**Reasons Tracked:**
- Fever, Medical Leave, Sick Leave
- Family Function, Marriage, Festival
- Personal Work, Vacation, Emergency
- Health Checkup

---

### 6. **Payroll**
Payroll processing records

| Column | Type | Description |
|--------|------|-------------|
| payroll_ID | INT (PK) | Payroll record ID |
| emp_ID | INT (FK) | Employee reference |
| job_ID | INT (FK) | Job role reference |
| salary_ID | INT (FK) | Salary details |
| leave_ID | INT (FK) | Leave record reference |
| date | DATE | Payroll processing date |
| report | TEXT | Processing status |
| total_amount | DECIMAL(10,2) | Total payroll amount |

---

## Key Queries

### 1. Total Employee Count
```sql
SELECT COUNT(*) AS Total_Employees FROM Employee;
```

### 2. Department-wise Employee Distribution
```sql
SELECT
    jd.jobdept AS Department,
    COUNT(e.emp_ID) AS Total_Employees
FROM Employee e
JOIN JobDepartment jd ON e.Job_ID = jd.Job_ID
GROUP BY jd.jobdept
ORDER BY Total_Employees DESC;
```

### 3. Department Salary Analysis
```sql
SELECT
    jd.jobdept AS Department,
    SUM(sb.amount) AS Total_Monthly_Salary
FROM Employee e
JOIN JobDepartment jd ON e.Job_ID = jd.Job_ID
JOIN SalaryBonus sb ON jd.Job_ID = sb.Job_ID
GROUP BY jd.jobdept
ORDER BY Total_Monthly_Salary DESC;
```

### 4. Top 3 Highest Earners
```sql
SELECT TOP 3
    CONCAT(e.firstname,' ',e.lastname) AS Employee_Name,
    jd.name AS Job_Role,
    sb.amount AS Salary,
    sb.bonus,
    (sb.amount + sb.bonus) AS Total_Compensation
FROM Employee e
JOIN JobDepartment jd ON e.Job_ID = jd.Job_ID
JOIN SalaryBonus sb ON jd.Job_ID = sb.Job_ID
ORDER BY Total_Compensation DESC;
```

### 5. Most Common Qualifications
```sql
SELECT
    Requirements AS Qualification,
    COUNT(*) AS Employee_Count
FROM Qualification
GROUP BY Requirements
ORDER BY Employee_Count DESC;
```

### 6. Leave Patterns
```sql
SELECT
    reason,
    COUNT(*) AS Number_of_Employees
FROM Leaves
GROUP BY reason
ORDER BY Number_of_Employees DESC;
```

---

## Usage Examples

### Check Employee Details
```sql
SELECT emp_ID, firstname, lastname, emp_email, age FROM Employee;
```

### View Payroll Records
```sql
SELECT p.payroll_ID, CONCAT(e.firstname,' ',e.lastname) AS Employee, 
       p.date, p.total_amount, p.report
FROM Payroll p
JOIN Employee e ON p.emp_ID = e.emp_ID
ORDER BY p.date DESC;
```

### Find Employees by Department
```sql
SELECT e.*, jd.jobdept, jd.name
FROM Employee e
JOIN JobDepartment jd ON e.Job_ID = jd.Job_ID
WHERE jd.jobdept = 'IT'
ORDER BY e.firstname;
```

---

## HR Insights & Analytics

### 1. **Burnout Risk Assessment**
Identifies employees showing burnout indicators based on leave patterns and compensation

```sql
SELECT
    CONCAT(e.firstname,' ',e.lastname) AS Employee_Name,
    jd.jobdept,
    COUNT(l.leave_ID) AS Leave_Count,
    sb.amount AS Monthly_Salary,
    CASE
        WHEN COUNT(l.leave_ID)>=2 AND sb.amount>=50000 THEN 'High Risk'
        WHEN COUNT(l.leave_ID)>=1 THEN 'Medium Risk'
        ELSE 'Low Risk'
    END AS Burnout_Risk
FROM Employee e
JOIN Leaves l ON e.emp_ID=l.emp_ID
JOIN SalaryBonus sb ON e.Job_ID=sb.Job_ID
JOIN JobDepartment jd ON e.Job_ID=jd.Job_ID
GROUP BY e.emp_ID,e.firstname,e.lastname,jd.jobdept,sb.amount
ORDER BY Leave_Count DESC;
```

### 2. **Compensation Analysis**
Identifies over/undercompensated employees compared to their role

```sql
SELECT
    CONCAT(e.firstname,' ',e.lastname) AS Employee_Name,
    jd.name AS Job_Role,
    sb.amount,
    AVG(sb.amount) OVER(PARTITION BY jd.name) AS Avg_Role_Salary,
    CASE
        WHEN sb.amount > AVG(sb.amount) OVER(PARTITION BY jd.name) THEN 'Above Average'
        WHEN sb.amount < AVG(sb.amount) OVER(PARTITION BY jd.name) THEN 'Below Average'
        ELSE 'Average'
    END AS Salary_Status
FROM Employee e
JOIN JobDepartment jd ON e.Job_ID=jd.Job_ID
JOIN SalaryBonus sb ON e.Job_ID=sb.Job_ID;
```

### 3. **Workforce Efficiency Metrics**
Measures department efficiency considering payroll costs and leave records

```sql
SELECT
    jd.jobdept,
    COUNT(DISTINCT e.emp_ID) AS Employees,
    SUM(p.total_amount) AS Payroll,
    COUNT(l.leave_ID) AS Leave_Records,
    ROUND(SUM(p.total_amount)/(COUNT(DISTINCT e.emp_ID)+COUNT(l.leave_ID)),2) 
        AS Efficiency_Score
FROM Employee e
LEFT JOIN Leaves l ON e.emp_ID=l.emp_ID
JOIN Payroll p ON e.emp_ID=p.emp_ID
JOIN JobDepartment jd ON e.Job_ID=jd.Job_ID
GROUP BY jd.jobdept
ORDER BY Efficiency_Score;
```

### 4. **HR Action Recommendations**
Prioritizes employees for promotion, salary review, or retention

```sql
SELECT
    CONCAT(e.firstname,' ',e.lastname) AS Employee_Name,
    jd.jobdept,
    q.Requirements,
    p.total_amount,
    COUNT(l.leave_ID) AS Leave_Count,
    CASE
        WHEN p.total_amount>=60000 AND COUNT(l.leave_ID)<=1 THEN 'Promotion Candidate'
        WHEN p.total_amount<50000 THEN 'Salary Review'
        ELSE 'Retention Monitor'
    END AS HR_Action
FROM Employee e
JOIN Payroll p ON e.emp_ID=p.emp_ID
JOIN Qualification q ON e.emp_ID=q.Emp_ID
LEFT JOIN Leaves l ON e.emp_ID=l.emp_ID
JOIN JobDepartment jd ON e.Job_ID=jd.Job_ID
GROUP BY e.emp_ID,e.firstname,e.lastname,jd.jobdept,q.Requirements,p.total_amount;
```

---

## Sample Data

The system includes 10 sample employees:

| Employee | Department | Position | Salary | Bonus |
|----------|-----------|----------|--------|-------|
| Rahul Sharma | IT | Software Developer | ₹60,000 | ₹50,000 |
| Priya Reddy | HR | HR Executive | ₹45,000 | ₹30,000 |
| Arjun Kumar | Finance | Accountant | ₹55,000 | ₹40,000 |
| Sneha Patel | Sales | Sales Executive | ₹40,000 | ₹25,000 |
| Kiran Verma | Marketing | Marketing Specialist | ₹50,000 | ₹35,000 |
| Anjali Rao | IT | Software Developer | ₹60,000 | ₹50,000 |
| Vikram Singh | Finance | Senior Accountant | ₹55,000 | ₹40,000 |
| Meghana Naidu | HR | HR Executive | ₹45,000 | ₹30,000 |
| Rohit Yadav | Sales | Sales Executive | ₹40,000 | ₹25,000 |
| Divya Sai | Marketing | Marketing Specialist | ₹50,000 | ₹35,000 |

---

## Project Files

- **EMPLOYEE MANAGEMENT SYSTEM - SQL.sql** - Complete database schema and queries
- **Employee Management System.pptx** - Presentation slides with visual insights
- **README.md** - This documentation file

---

## Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit your changes (`git commit -m 'Add improvement'`)
4. Push to the branch (`git push origin feature/improvement`)
5. Open a Pull Request

---

## License

This project is open source and available under the MIT License.

---

## Contact & Support

For questions, suggestions, or support, please open an issue in the GitHub repository.

**Author:** Rasala Ashwitha

---

## Acknowledgments

- SQL Server documentation and best practices
- HR analytics and workforce management principles
- Employee data management strategies

---

**Last Updated:** 2025
