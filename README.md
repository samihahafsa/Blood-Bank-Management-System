#Blood Bank Management System
# Blood Bank Management System

A database-driven desktop application designed to streamline blood bank operations through donor management, recipient requests, blood inventory tracking, donation records, and compatibility checking.

## Overview

Managing blood donations and inventory requires accurate records, timely updates, and reliable donor-recipient matching. Manual record-keeping can make it difficult to monitor donor eligibility, track blood availability, identify compatible blood types, and prevent inventory wastage.

The **Blood Bank Management System** provides a centralized platform to manage these operations efficiently. It combines a graphical desktop interface with database operations to maintain organized records, enforce essential validation rules, and support informed decisions during blood bank operations.

## Key Features

### 1. Donor Management
- Register and maintain donor information.
- Store personal details, contact information, and blood groups.
- Track donation history and donor eligibility.
- Apply a 56-day interval between whole-blood donations.

### 2. Recipient Management
- Maintain recipient and patient records.
- Submit blood requests with required blood groups.
- Record hospital information and request urgency.
- Track request status and relevant dates.

### 3. Blood Inventory Management
- Maintain available blood units by blood group.
- Track collection dates and expiry dates.
- Identify units approaching expiry.
- Generate low-stock alerts for blood groups with insufficient inventory.

### 4. Donation Management
- Record completed, scheduled, and deferred donations.
- Store donation dates and hemoglobin levels.
- Maintain donation history.
- Update blood inventory when a donation is successfully completed.

### 5. Blood Compatibility Matching
- Use blood group compatibility rules to identify suitable donors.
- Support donor-recipient matching through database queries.
- Help staff identify potential compatible blood groups.

### 6. Request Prioritization
- Organize pending requests according to urgency.
- Support prioritization of critical and urgent requests.
- Maintain request records for tracking and management.

### 7. Expiry and Stock Monitoring
- Identify blood units approaching their expiry dates.
- Highlight units expiring within the next seven days.
- Monitor inventory levels and flag low-stock blood groups.

### 8. Reports and Data Management
- Maintain organized donation and inventory records.
- Support monthly donation summaries.
- Generate stock summaries by blood group.

## Database Concepts Implemented

The project applies fundamental database management concepts, including:

- Relational database design
- Primary keys and foreign keys
- Data validation and integrity constraints
- SQL DDL and DML operations
- JOIN queries
- ENUM and CHECK constraints
- Date arithmetic and eligibility validation
- Stored procedures and database views
- Triggers for automatic inventory updates

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Desktop GUI | PySide6 |
| Database | SQLite |
| Database Query Language | SQL |
| Development Environment | Visual Studio Code |

## System Architecture

The application follows a modular structure that separates the graphical interface, database operations, and individual management modules.

- **Presentation Layer:** Provides the desktop interface for users.
- **Database Layer:** Handles data storage, retrieval, validation, and updates.
- **Functional Modules:** Manage donors, donations, recipients, requests, inventory, and reports.

## Project Structure

```text
Blood-Bank-Management-System/
│
├── main.py
├── database.py
├── auth_view.py
├── dashboard_view.py
├── donors_view.py
├── donations_view.py
├── inventory_view.py
├── patient_views.py
├── requests_view.py
├── reports_view.py
├── theme.py
│
├── assets/
├── requirements.txt
└── README.md
```

## Installation and Setup

### Prerequisites
- Python 3.10 or later
- pip (Python package manager)

### 1. Clone the Repository

```bash
git clone https://github.com/samihahafsa/Blood-Bank-Management-System
```

### 2. Navigate to the Project Directory

```bash
cd Blood-Bank-Management-System
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

**Windows PowerShell:**

```powershell
.\venv\Scripts\Activate.ps1
```

### 5. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 6. Run the Application

```bash
python main.py
```

## Project Objectives

- Digitize blood bank record management.
- Improve donor eligibility tracking.
- Organize blood inventory and expiry monitoring.
- Support blood group compatibility checking.
- Prioritize urgent recipient requests.
- Reduce manual record-keeping errors and unnecessary blood wastage.
- Apply practical database concepts to a real-world management problem.

## Academic Information

**Course:** CSE 208 – Database Systems Lab  
**Project:** Blood Bank Management System  
**Institution:** Bangladesh University of Business and Technology (BUBT)

### Project Contributors

- Sadia Afrin Badhon
- Fahria Jannat
- Samiha Hafsa Sneha



---

*Developed as an academic database systems project to demonstrate practical applications of relational database design, SQL operations, and desktop application development.*
