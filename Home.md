# Data Centric Web Application Project Wiki

Welcome to my Data Centric Web Application Project wiki, that I completed as part of my winter 24/25 semester in ATU Galway! This guide provides comprehensive documentation for the Express.js application that manages student records using MySQL and MongoDB.

## Table of Contents
1. [Overview](#overview)
2. [System Requirements](#system-requirements)
3. [Quick Start Guide](#quick-start-guide)
4. [Features In-Depth](#features-in-depth)
5. [Database Architecture](#database-architecture)
6. [Troubleshooting](#troubleshooting)
7. [Screenshots](#screenshots)

***

## Overview
The Student Management System is a web-based application built with Express.js that handles:
* Student records management
* Grade tracking
* Lecturer administration

***

## System Requirements
### Software Dependencies
* Node.js (v14+)
* MySQL (v8.0+)
* MongoDB (v4.4+)

### NPM Packages
```json
{
  "express": "^4.17.1",
  "promise-mysql": "^5.0.0",
  "mongodb": "^4.1.0",
  "ejs": "^3.1.6"
}
```

***

## Quick Start Guide
### Installation Steps

1. **Clone Repository**
   ```bash
   git clone [https://github.com/NathanCarr10/Data-Centric-Project-2024]
   ```

2. **Configure Databases**
   * MySQL Setup:
     ```sql
     CREATE DATABASE proj2024mysql;
     USE proj2024mysql;
     source proj2024Mysql.sql;
     ```
   * MongoDB Setup:
     ```bash
     mongoimport --db=proj2024MongoDB --collection=lecturers --file="proj2024MongoDB.json"
     ```

3. **Launch Application**
   ```bash
   node app.js
   ```

***

## Features In-Depth
### Student Management
* **View Students**
  * Displays all students in tabular format
  * Sorted by student ID
  * Shows name, age, and edit options

* **Add Student**
  * Validation rules:
    * ID: 4 characters
    * Name: 2+ characters
    * Age: 18+
  * Duplicate ID prevention

* **Update Student**
  * Edit name and age
  * ID remains unchangeable
  * Real-time validation

### Grade Management
* Displays comprehensive grade information
* Links students with modules
* Shows:
  * Student name
  * Module name
  * Grade achieved

### Lecturer Management
* MongoDB-based system
* Features:
  * View all lecturers
  * Delete functionality
  * Department tracking
* Deletion restrictions:
  * Prevents removal if teaching modules
  * Shows error messages

***

## Database Architecture
### MySQL Schema
#### Student Table
| Field | Type    | Key     | Description        |
|-------|---------|---------|-------------------|
| sid   | VARCHAR | Primary | Student ID        |
| name  | VARCHAR |         | Student full name |
| age   | INT     |         | Student age      |

#### Module Table
| Field    | Type    | Key           | Description      |
|----------|---------|---------------|-----------------|
| mid      | VARCHAR | Primary       | Module ID       |
| name     | VARCHAR |               | Module name     |
| credits  | INT     |               | Credit value    |
| lecturer | VARCHAR | Foreign (lid) | Lecturer ID     |

#### Grade Table
| Field | Type    | Key                  | Description   |
|-------|---------|----------------------|--------------|
| sid   | VARCHAR | Foreign (student.sid)| Student ID   |
| mid   | VARCHAR | Foreign (module.mid) | Module ID    |
| grade | INT     |                      | Grade value  |

### MongoDB Schema
#### Lecturers Collection
```javascript
{
    "_id": String,    // Lecturer ID
    "name": String,   // Full name
    "did": String     // Department ID
}
```

***

## Troubleshooting
### Common Issues
1. **Database Connection Errors**
   * Verify MySQL credentials
   * Check MongoDB service status
   * Confirm port availability (3004)

2. **Validation Failures**
   * Student ID format: XXXX
   * Minimum age requirement: 18
   * Name length: 2+ characters

3. **Lecturer Deletion Issues**
   * Check module assignments
   * Verify MongoDB connection
   * Confirm lecturer ID format

### Support
For additional help:
* Review error logs
* Check database status
* Verify network connectivity

***

## Screenshots

**Students Page:**

![Students](https://github.com/user-attachments/assets/0acbc5d5-ed30-4469-bea8-f171c90e6137)

**Add Students Page:**

![Add Student](https://github.com/user-attachments/assets/c9f1ecb8-d484-41b9-9153-3319bfcf5727)

**Update Students Page:**

![Update Students](https://github.com/user-attachments/assets/771e5637-c0db-4144-bfad-0d005bc49803)

**Grades:**

![Grades](https://github.com/user-attachments/assets/e1c7b2e3-d5ca-4c68-a700-5e5db8b38cef)

**Lecturers:**

![Lecturers](https://github.com/user-attachments/assets/f109b27b-bb08-4139-8626-64ee24e3268f)

