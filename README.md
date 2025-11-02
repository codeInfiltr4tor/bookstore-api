# 📚 Bookstore API

A simple **Spring Boot REST API** for managing books.  
Built as a learning project to understand **Spring Boot**, **Spring Data JPA**, and **PostgreSQL** integration.

---

## ⚙️ Tech Stack

- **Java 17**
- **Spring Boot 3**
- **Spring Web**
- **Spring Data JPA**
- **PostgreSQL**
- **Maven**
- **Swagger UI** (API Documentation)

---

## 🚀 Features

- Add new books
- View all books
- Fetch a single book by ID
- Update book details
- Delete a book
- Integrated Swagger UI for easy testing


---

## 🛠️ Setup & Run Locally

### 1️⃣ Clone the repository
```bash
git clone https://github.com/codeInfiltr4tor/bookstore-api.git
cd bookstore-api
```

### 2️⃣ Configure PostgreSQL

Create a new database:
```declarative
CREATE DATABASE bookdb;
```

Then update your src/main/resources/application.properties:

```
spring.datasource.url=jdbc:postgresql://localhost:5432/bookdb
spring.datasource.username=bookuser
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
```
### 3️⃣ Run the application
```declarative
mvn spring-boot:run
```

---
## 🔍 API Endpoints
Method | Endpoint | Description
------ | -------- | -------
GET | /api/books | Get all books
GET | /api/books/{id} | Get book by ID
POST | /api/books | Add new book
PUT | /api/books/{id} | Update existing book
DELETE | /api/books/{id} | Delete a book

## 🧪 Test with Swagger UI
```declarative
Once the app is running, open:
👉 http://localhost:8080/swagger-ui.html
```
---
## 🧰 Tools Used

* Postman — for API testing
* DBeaver — for PostgreSQL database management
* IntelliJ IDEA — as IDE
---
## 🧑‍💻 Author

Rahmat Ali Shaikh\
🎥 Building projects in Java, Spring Boot & Web Development

