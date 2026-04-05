
## 📌 Overview
This project is a backend system for a finance dashboard. It allows users to manage financial records and view summary analytics based on roles and permissions.

## 🚀 Features

### 👤 User Management
- Create users
- Assign roles (ADMIN, ANALYST, VIEWER)
- Manage user status

### 💰 Financial Records
- Add income/expense records
- Update & delete records
- Filter by type and category

### 📊 Dashboard APIs
- Total Income
- Total Expense
- Net Balance
- Category-wise totals
- Monthly trends

---

## 🛠 Tech Stack
- Java
- Spring Boot
- Spring Data JPA
- MySQL

---

## 🔗 API Endpoints

### 👤 Users
- POST /users
- GET /users

### 💰 Records
- POST /records
- GET /records
- GET /records/type?type=INCOME
- GET /records/category?category=Food

### 📊 Dashboard
- GET /dashboard/summary
- GET /dashboard/category
- GET /dashboard/monthly

---

## 🧪 Sample Request

```json
{
  "amount": 5000,
  "type": "INCOME",
  "category": "Salary",
  "date": "2026-04-05",
  "notes": "Salary"
}