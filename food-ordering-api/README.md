# 🍔 Food Ordering Backend API

RESTful backend service for food ordering, authentication, and order management built using Spring Boot.

This project demonstrates layered architecture, JWT security, and database integration — similar to real production systems.

---

## 🚀 Features

- User login with JWT authentication  
- Role-based API authorization  
- Create and view food orders  
- Automatic total price calculation  
- Clean Controller → Service → Repository structure  
- MySQL integration using JPA  
- Maven project  
- Git-friendly structure  

---

## 🧠 Architecture

```
Client
 → Controller
 → Service (Business Logic)
 → Repository (DB Access)
 → MySQL
```

Security is handled using JWT tokens.

---

## 🛠 Tech Stack

- Java 17  
- Spring Boot  
- Spring Security  
- Spring Data JPA  
- MySQL  
- Maven  
- Lombok  

---

## 📁 Project Structure

```
controller   → API endpoints  
service      → business logic  
repository   → database operations  
entity       → JPA models  
security     → JWT & security config  
```

---

## ⚙️ Setup & Installation

### 1️⃣ Clone the repository

```bash
git clone https://github.com/your-username/food-ordering-api.git
cd food-ordering-api
```

---

### 2️⃣ Create Database

Create a MySQL database named:

```
foodapp
```

---

### 3️⃣ Update DB Credentials

Open:

```
src/main/resources/application.properties
```

Change:

```properties
spring.datasource.username=YOUR_USERNAME
spring.datasource.password=YOUR_PASSWORD
```

---

### 4️⃣ Run the application

Using Maven:

```bash
mvn spring-boot:run
```

Or run `FoodAppApplication.java` from IDE.

Server will start at:

```
http://localhost:8080
```

---

## 🔐 Authentication Flow

1. User logs in via `/auth/login`  
2. Server verifies credentials  
3. JWT token is generated  
4. Token must be sent in request headers to access protected APIs  

Example:

```
Authorization: Bearer <your-token>
```

---

## 📬 API Endpoints

### Login
```
POST /auth/login
```

Params:
```
email
password
```

---

### Create Order
```
POST /orders
```

Body:
```json
{
  "itemName": "Pizza",
  "quantity": 2
}
```

---

### Get All Orders
```
GET /orders
```

---

## 🧪 Testing

You can test APIs using:

- Postman  
- cURL  

---

## 🎯 Learning Goals of Project

This project helps understand:

- REST API development  
- JWT authentication  
- Role-based access  
- Database design  
- Layered architecture  
- Real-world backend flow  

---

## 👨‍💻 Author

**Bittu Saurabh**  
Backend Developer | Java & Spring Boot Enthusiast
