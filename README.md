# E-Commerce Platform

## Overview
This is the CS308 course project. It is a feature-rich e-commerce platform. It includes both customer-facing and administrative functionalities, with robust logic. The platform is developed using a modern tech stack, focusing on performance, scalability, and maintainability.

It was built by a student team between November 2024 and January 2025. This repository is a cleaned-up copy that starts without the original commit history.

---

## Tech Stack

### Backend:
- **Language:** Java
- **Framework:** Spring Boot
- **Database:** MySQL
- **API Development:** RESTful APIs with Spring MVC

### Frontend:
- **Language:** JavaScript
- **Library:** React.js
- **Charting:** Chart.js
- **Styling:** Tailwind CSS + CSS

### Other Tools:
- **HTTP Client:** Axios
- **File Uploads:** Multipart file support for images

---

## Installation

### Prerequisites:
- Java 21
- Node.js 18+
- MySQL Server

### Steps:
1. **Clone the Repository:**
   ```bash
   git clone https://github.com/hilalsay/cs308-ecommerce.git
   cd cs308-ecommerce
   ```

2. **Backend Setup** (in the project root):
   - Create a database in MySQL:
     ```sql
     CREATE DATABASE shopapp;
     ```
     Hibernate runs with `ddl-auto=validate`, so the tables have to exist. To let it create them on an empty
     database, start once with `SPRING_JPA_HIBERNATE_DDL_AUTO=update`.
   - Set the credentials as environment variables. Nothing is stored in the code:

     | Variable | Meaning |
     | --- | --- |
     | `DB_URL` | JDBC address, default `jdbc:mysql://localhost:3306/shopapp` |
     | `DB_USERNAME`, `DB_PASSWORD` | Database user |
     | `MAIL_USERNAME`, `MAIL_PASSWORD` | Gmail address and app password that send invoice and refund e-mails |

   - Start the server:
     ```bash
     ./mvnw spring-boot:run
     ```

3. **Frontend Setup** (in `frontend/`):
   ```bash
   cd frontend
   npm install
   npm run dev
   ```
   The development server forwards `/api` requests to `http://localhost:8080`.

---

## Some API Endpoints

### Product Endpoints:
- `GET /api/products` - Fetch all products.
- `GET /api/products/in-stock` - Fetch in-stock products.
- `POST /api/products` - Add a new product with an image.
- `PUT /api/products/{id}` - Update product details.
- `DELETE /api/products/{id}` - Mark a product as deleted.

### Category Endpoints:
- `GET /api/categories` - Fetch all categories.
- `POST /api/categories` - Add a new category.
- `DELETE /api/categories/{id}` - Mark a category as deleted along with its products.

---

## Soft Deletion Logic
Instead of permanently deleting products or categories, this system marks them as deleted by setting a `deleted` flag to `true`. Deleted data is:
- Excluded from customer-facing views.

---

## Contribution Guidelines
1. Fork the repository.
2. Create a new branch for your feature or bug fix:
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. Commit and push your changes:
   ```bash
   git commit -m "Add your message here"
   git push origin feature/your-feature-name
   ```
4. Open a pull request and describe your changes.

---


