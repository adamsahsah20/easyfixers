# 🔧 EasyFixers — Home Repair & Maintenance Platform

A full-stack web application that connects customers with verified 
home repair professionals (plumbers, electricians, and painters).

## 🛠️ Tech Stack

- **Backend:** Java 17, Spring Boot 3.4, Spring MVC
- **Security:** Spring Security 6, BCrypt password hashing, Session management
- **Database:** MySQL with Spring Data JPA & Hibernate (ORM)
- **Frontend:** HTML, CSS, Thymeleaf (server-side rendering)
- **Build Tool:** Maven

## ✨ Features

- Role-based authentication (Admin & Customer)
- Customer registration and secure login
- Browse verified fixers sorted by rating
- Book a service and choose a preferred fixer
- Admin dashboard with full CRUD operations
- Customers management, fixers management, bookings management
- Session management with logout

## 🗄️ Database

- MySQL with Hibernate auto table generation
- 5 entities: Customer, Fixer, Booking, AppUser, ServiceType
- One-to-Many relationships between entities
- BCrypt encrypted passwords

## 🚀 How to Run

1. Create MySQL database: `CREATE DATABASE easyfixersdb;`
2. Update `application.properties` with your MySQL password
3. Run `EasyFixersApplication.java`
4. Open `http://localhost:8080`

## 🔐 Default Credentials

| Role | Email | Password |
|------|-------|----------|
| Admin | admin@easyfixers.com | admin123 |
| Customer | ahmed@example.com | customer123 |
