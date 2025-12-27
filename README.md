# Java Spring Framework Project
**Student Name:** Tadiwa Austin Rinomhota 
**Student ID:** 73479
**Course:** Spring Framework Apps

---

## Project Overview
This repository contains two completed tasks demonstrating Spring Framework capabilities:
1.  **Task 1:** A Frontend Web Application using Spring MVC and Thymeleaf.
2.  **Task 2:** A Backend REST API using Spring Data JPA, H2 Database, and Swagger UI.

---

## Task 1: Frontend Web Application
This application uses a Spring Controller to serve dynamic HTML content.
* **Technology:** Spring Boot, Thymeleaf
* **Controller:** `HelloController.java` maps HTTP GET requests to a view.
* **Usage:**
    1.  Run the application.
    2.  Open browser to: `http://localhost:8080/greeting?name=Vistula`
    3.  The page displays a personalized greeting and a static image.

### Screenshot
![Task 1 Web Page](screenshots/task1_greeting.png)

---

## Task 2: REST API with Database
This application is a fully functional REST API for managing "Products". It connects to an in-memory H2 database and provides documentation via Swagger UI.

* **Base URL:** `http://localhost:8080/api/v1/products`
* **Documentation (Swagger):** `http://localhost:8080/swagger-ui/index.html`
* **Database Console:** `http://localhost:8080/console` (JDBC URL: `jdbc:h2:mem:testdb`)

### Use Cases & HTTP Methods
The application supports full CRUD (Create, Read, Update, Delete) operations:

#### 1. Create a Product (POST)
* **Endpoint:** `POST /api/v1/products`
* **Description:** Adds a new product to the database.
* **Request Body:** JSON `{"name": "Custom PC"}`
* **Response:** `201 Created`
![POST](screenshots/POST.png)

#### 2. Get All Products (GET)
* **Endpoint:** `GET /api/v1/products`
* **Description:** Retrieves a list of all products currently in the database.
* **Response:** `200 OK`
![GET](screenshots/GET.png)
![GET2](screenshots/GET(ID).png)

#### 3. Update a Product (PUT)
* **Endpoint:** `PUT /api/v1/products/{id}`
* **Description:** Updates the name of an existing product.
* **Request Body:** JSON `{"name": "Macbook", "id": 1}`
* **Response:** `200 OK` (or `404 Not Found` if ID does not exist).
![PUT](screenshots/PUT.png)

#### 4. Delete a Product (DELETE)
* **Endpoint:** `DELETE /api/v1/products/{id}`
* **Description:** Removes a product from the database permanently.
* **Response:** `204 No Content`
![DELETE](screenshots/DELETE.png)

---

### Evidence of Functionality
**Swagger UI Test (Success):**
![Swagger UI Testing](screenshots/task2_swagger.png)

**Database Verification (H2 Console):**
![H2 Database Content](screenshots/task2_db.png)
![H2 Database Content2](screenshots/task2_db2.png)
![H2 Database Content3](screenshots/task2_db3.png)