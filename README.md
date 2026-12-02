
# Node.js + Express + MySQL2 Backend API

A backend API built with Node.js, Express.js, and MySQL2 for managing an e-commerce application.

## 1. Install Dependencies

Install the required packages:

```bash
npm install express mysql2 dotenv cors
```

Install development dependencies:

```bash
npm install --save-dev nodemon
```

## 2. Project Structure

```text
backend/
├── config/
│   └── db.js
├── controllers/
│   ├── authController.js
│   ├── productController.js
│   ├── categoryController.js
│   ├── cartController.js
│   └── orderController.js
├── middleware/
│   ├── authMiddleware.js
│   └── adminMiddleware.js
├── routes/
│   ├── authRoutes.js
│   ├── productRoutes.js
│   ├── categoryRoutes.js
│   ├── cartRoutes.js
│   └── orderRoutes.js
├── .env
├── .gitignore
├── package.json
└── server.js
```

## 3. Configure Environment Variables

Create a `.env` file in your backend root directory:

```env
PORT=5000

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=
DB_NAME=ecommerce
DB_PORT=3306
```

Update these values according to your MySQL database configuration.

## 4. Create MySQL Database

Open MySQL or phpMyAdmin and execute:

```sql
CREATE DATABASE ecommerce;

USE ecommerce;
```

## 5. Configure MySQL Connection

Create `config/db.js`:

```javascript
const mysql = require("mysql2/promise");
require("dotenv").config();

const pool = mysql.createPool({
  host: process.env.DB_HOST,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME,
  port: process.env.DB_PORT || 3306,
  waitForConnections: true,
  connectionLimit: 10,
  queueLimit: 0
});

module.exports = pool;
```

This creates a MySQL connection pool for handling database queries efficiently.

## 6. Test Database Connection

Create `server.js`:

```javascript
const express = require("express");
const cors = require("cors");
require("dotenv").config();

const db = require("./config/db");

const app = express();

app.use(cors());
app.use(express.json());

app.get("/", (req, res) => {
  res.json({
    message: "Backend API is running successfully"
  });
});

app.get("/api/test-db", async (req, res) => {
  try {
    const [rows] = await db.query("SELECT 1 AS connected");

    res.json({
      message: "MySQL database connected successfully",
      data: rows
    });
  } catch (error) {
    console.error(error);

    res.status(500).json({
      message: "Database connection failed"
    });
  }
});

const PORT = process.env.PORT || 5000;

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

Start your backend:

```bash
npm run dev
```

Test the database connection:

```text
http://localhost:5000/api/test-db
```

## 7. Create Database Tables

Example MySQL tables:

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    role ENUM('customer', 'admin') DEFAULT 'customer',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE categories (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) UNIQUE NOT NULL
);

CREATE TABLE products (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    price DECIMAL(10, 2) NOT NULL,
    stock INT DEFAULT 0,
    category_id INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (category_id) REFERENCES categories(id)
);
```

## 8. Example MySQL Queries with MySQL2

### Get all products

```javascript
const [products] = await db.query(
  "SELECT * FROM products"
);
```

### Get one product

```javascript
const [products] = await db.query(
  "SELECT * FROM products WHERE id = ?",
  [req.params.id]
);
```

### Insert a product

```javascript
const [result] = await db.query(
  "INSERT INTO products (name, price, stock) VALUES (?, ?, ?)",
  ["Laptop", 45000, 10]
);
```

### Update a product

```javascript
await db.query(
  "UPDATE products SET name = ?, price = ? WHERE id = ?",
  ["Dell Laptop", 50000, 1]
);
```

### Delete a product

```javascript
await db.query(
  "DELETE FROM products WHERE id = ?",
  [1]
);
```

Always use parameterized queries (`?`) to help prevent SQL injection.

## 9. API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Register customer |
| POST | `/api/auth/login` | Login |
| GET | `/api/auth/profile` | Get profile |
| GET | `/api/products` | Get all products |
| GET | `/api/products/:id` | Get one product |
| POST | `/api/products` | Create product (admin) |
| PUT | `/api/products/:id` | Update product (admin) |
| DELETE | `/api/products/:id` | Delete product (admin) |
| GET | `/api/categories` | Get categories |
| POST | `/api/categories` | Create category (admin) |
| DELETE | `/api/categories/:id` | Delete category (admin) |
| GET | `/api/cart` | Get shopping cart |
| POST | `/api/cart` | Add product to cart |
| PUT | `/api/cart/:id` | Update quantity |
| DELETE | `/api/cart/:id` | Remove cart item |
| POST | `/api/orders/checkout` | Checkout |
| GET | `/api/orders/my-orders` | Customer orders |
| GET | `/api/orders/admin/all` | All orders (admin) |

## 10. Package Scripts

Add these scripts to your `package.json`:

```json
"scripts": {
  "start": "node server.js",
  "dev": "nodemon server.js"
}
```

Run development server:

```bash
npm run dev
```

Run production server:

```bash
npm start
```

## 11. Security Recommendations

- Store database credentials in environment variables.
- Never upload `.env` to GitHub.
- Use bcrypt to hash passwords.
- Use JWT for authentication.
- Protect admin routes with role-based middleware.
- Validate and sanitize user inputs.
- Always use parameterized SQL queries.
- Use HTTPS in production.

## Technologies

- Node.js
- Express.js
- MySQL
- MySQL2
- JavaScript
- REST API
