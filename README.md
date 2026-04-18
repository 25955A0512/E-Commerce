# 🛒 E-Commerce Backend (Spring Boot)

This project is a basic **E-commerce Backend Application** built using **Spring Boot**. It provides REST APIs for managing products and demonstrates core backend concepts.

---

## 🚀 Features

- Add new products  
- Get all products  
- Get product by ID  
- In-memory database using H2  
- RESTful API design  

---

## 🛠️ Tech Stack

- Java  
- Spring Boot  
- Spring Web  
- Spring Data JPA  
- H2 Database  
- Maven  

---

## 📂 Project Structure


controller → Handles API requests
service → Business logic
model → Entity classes
repository → Database interaction


---

## ⚙️ Setup & Run

1. Clone the repository  
git clone <your-repo-link>

2. Navigate to project  
cd WebApp

3. Run the application  

mvn spring-boot:run


---

## 🌐 API Endpoints

### Get All Products

GET /products


### Get Product by ID

GET /products/{id}


### Add Product

POST /products
Sample JSON:
```json
{
  "id": 101,
  "name": "Laptop",
  "price": 50000
}

🗄️ H2 Database Console
Access H2 console at:
http://localhost:8080/h2-console

JDBC URL:
jdbc:h2:mem:testdb
Username: sa
Password: (leave empty)

📌 Future Improvements
Add Update & Delete APIs
Integrate MySQL/PostgreSQL
Add Authentication (JWT)
Implement Order & Cart modules

🙌 Author
Laxman
Backend Developer (Learning Phase 🚀)

⭐ Note
This project is built for learning purposes to understand Spring Boot and backend development fundamentals.
