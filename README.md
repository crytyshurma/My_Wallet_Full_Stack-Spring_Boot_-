<h1 align="center">💰 My Wallet - Full Stack Expense Tracker</h1>

<p align="center">
  <strong>A modern expense tracking web application built with Spring Boot, React.js, and MySQL.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Spring%20Boot-3.x-darkgreen?style=for-the-badge&logo=springboot">
  <img src="https://img.shields.io/badge/React-18-blue?style=for-the-badge&logo=react">
  <img src="https://img.shields.io/badge/MySQL-8-orange?style=for-the-badge&logo=mysql">
  <img src="https://img.shields.io/badge/JWT-Authentication-red?style=for-the-badge">
  <img src="https://img.shields.io/badge/Maven-Build-purple?style=for-the-badge&logo=apachemaven">
</p>

---

## 📸 Application Demo

<p align="center">
  <img src="screenshots/dashboard.png" alt="Expense Tracker Dashboard" width="1000">
</p>

---

# ✨ Features

## 🔐 Authentication & Security
- User Registration & Login
- JWT Authentication
- Email Verification
- Forgot Password & Password Reset
- Role-Based Access Control (User & Admin)
- Secure Password Encryption using Spring Security

---

## 💸 Expense Management

- Add, Edit and Delete Transactions
- Income & Expense Tracking
- Category-wise Transaction Management
- Search, Filter & Pagination
- Monthly Expense Summary
- Dashboard Statistics
- Budget Tracking
- Recurring & Upcoming Transactions

---

## 👤 User Features

- Personalized Dashboard
- Profile Management
- Monthly Financial Overview
- Category-wise Expense Analysis
- Transaction History

---

## 👨‍💼 Admin Features

- Manage Users
- Manage Categories
- Manage Transactions
- Monitor Application Data
- Administrative Dashboard

---

# 🛠 Tech Stack

### Backend
- Spring Boot
- Spring Security
- Spring Data JPA
- Hibernate
- JWT Authentication
- Maven

### Frontend
- React.js
- CSS
- Axios

### Database
- MySQL

### Tools
- Git & GitHub
- IntelliJ IDEA / VS Code
- Postman

---

# 📂 Project Structure

```
Expense-Tracker
│
├── backend
│   ├── src
│   ├── pom.xml
│
├── frontend
│   ├── src
│   ├── package.json
│
└── README.md
```

---

# 🚀 Getting Started

## 1️⃣ Clone Repository

```bash
git clone https://github.com/<your-username>/Expense-Tracker.git

cd Expense-Tracker
```

---

## 2️⃣ Create Database

```sql
CREATE DATABASE expensetracker;
```

---

## 3️⃣ Configure Backend

Update

```
backend/src/main/resources/application.properties
```

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/expensetracker
spring.datasource.username=YOUR_DB_USERNAME
spring.datasource.password=YOUR_DB_PASSWORD

spring.mail.username=YOUR_EMAIL
spring.mail.password=YOUR_GOOGLE_APP_PASSWORD

app.jwtSecret=YOUR_SECRET_KEY
```

---

## 4️⃣ Run Backend

```bash
cd backend

mvn spring-boot:run
```

Backend runs on

```
http://localhost:8080
```

---

## 5️⃣ Run Frontend

```bash
cd frontend

npm install

npm start
```

Frontend runs on

```
http://localhost:3000
```

---

# 🗄 Database Initialization

The application automatically creates database tables on startup.

Populate the **Category** table with Income and Expense categories before creating transactions.

Example categories:

### Income
- Salary
- Freelancing
- Investment

### Expense
- Food
- Shopping
- Transport
- Bills
- Healthcare
- Education
- Entertainment
- Rent
- Travel
- Other

---

# 📸 Screenshots

> Add screenshots of:

- Login Page
- Registration Page
- Dashboard
- Add Transaction
- Expense Analytics
- User Management
- Admin Dashboard

---

# 🔒 Security

- JWT Authentication
- BCrypt Password Hashing
- Spring Security
- Email Verification
- Role-Based Authorization

---

# 📈 Future Improvements

- Export Transactions to PDF/Excel
- Dark Mode
- Budget Alerts
- Email Notifications
- Expense Charts & Analytics
- Mobile Responsive UI
- Docker Support
- Cloud Deployment

---

# 🤝 Contributing

Contributions are welcome.

Feel free to fork the repository and submit a Pull Request.

---

# ⭐ If you found this project useful

Give it a ⭐ on GitHub!