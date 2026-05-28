# 🍔 Online Food Ordering System

An Online Food Ordering System built using **Spring Boot, JSP, Hibernate, and PostgreSQL**.
This project allows users to browse food items, add products to cart, place orders, and manage food delivery through an admin dashboard.

---

# 🚀 Features

## 👤 User Features

* User Registration & Login
* Browse Food Categories
* Search Food Items
* Add to Cart
* Place Orders
* View Order History
* Forgot Password Functionality

## 🛠️ Admin Features

* Admin Login
* Add / Update / Delete Food Items
* Manage Categories
* View Customer Orders
* Update Delivery Status
* Dashboard for Order Management

---

# 🏗️ Tech Stack

* Java
* Spring Boot
* Hibernate / JPA
* JSP
* PostgreSQL
* Maven
* Bootstrap
* HTML / CSS / JavaScript

---

# 🗄️ Database

This project was originally based on MySQL and later migrated to PostgreSQL.

Database Used:

* PostgreSQL

---

# ⚙️ Setup Instructions

## 1️⃣ Clone Repository

```bash
git clone https://github.com/shubham11045/Food-delivery-app.git
```

---

## 2️⃣ Open Project

Open the project in:

* IntelliJ IDEA
* Eclipse
* VS Code

---

## 3️⃣ Configure PostgreSQL

Create a PostgreSQL database:

```sql
CREATE DATABASE food_delivery_app;
```

Update `application.properties`:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/food_delivery_app
spring.datasource.username=postgres
spring.datasource.password=your_password
spring.datasource.driver-class-name=org.postgresql.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
```

---

## 4️⃣ Run Project

Run:

```bash
mvn spring-boot:run
```

OR run the main Spring Boot application file from IDE.

---

# 🌐 Application URLs

## Home Page

```text
http://localhost:8080/
```

## Admin Login

```text
http://localhost:8080/adminlogin
```

## User Login

```text
http://localhost:8080/userlogin
```

---

# 📸 Screenshots

<img width="1907" height="870" alt="image" src="https://github.com/user-attachments/assets/86935675-275d-44e7-8449-29f27779b6e4" />
<img width="1901" height="871" alt="image" src="https://github.com/user-attachments/assets/de1a51c5-a4c0-46ad-805c-fa25b1325c8d" />



---

# 📌 Future Improvements

* Online Payment Gateway
* JWT Authentication
* Email Notifications
* Cloud Image Storage
* Docker Deployment
* React Frontend

---

# 👨‍💻 Author

Shubham Gupta

GitHub:
https://github.com/shubham11045
