
# Prisma + TiDB Cloud Setup Guide

A step-by-step guide to configuring Prisma ORM with TiDB Cloud (MySQL-compatible database) in a Node.js backend application.

## 1. Install Prisma

Install Prisma CLI and Prisma Client:

```bash
npm install prisma@6.19.3 @prisma/client@6.19.3
```

## 2. Initialize Prisma

Run the following command:

```bash
npx prisma init
```

This creates the Prisma configuration and schema files.

## 3. Configure Database Connection

Add your TiDB Cloud connection string to your `.env` file:

```env
DATABASE_URL="mysql://USERNAME:PASSWORD@HOST:4000/DATABASE_NAME?sslaccept=strict"
```

Replace `USERNAME`, `PASSWORD`, `HOST`, and `DATABASE_NAME` with your actual TiDB Cloud credentials.

## 4. Create Your Prisma Schema

Open `prisma/schema.prisma` and define your database models.

Example:

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "mysql"
  url      = env("DATABASE_URL")
}
```

Add your application models, such as:

- User
- Product
- Category
- Cart
- Order
- OrderItem

## 5. Validate Your Schema

Run the following command:

```bash
npx prisma validate
```

This checks your Prisma schema for errors.

## 6. Generate Prisma Client

Run:

```bash
npx prisma generate
```

This generates Prisma Client, allowing you to interact with your database using JavaScript.

## 7. Test TiDB Cloud Connection

On Windows PowerShell, run:

```powershell
Test-NetConnection YOUR_TIDB_HOST -Port 4000
```

Check the result:

```text
TcpTestSucceeded : True
```

`True` means the database host is reachable through port 4000. It does not verify your database credentials.

## 8. Create Database Tables

Run:

```bash
npx prisma migrate dev --name init
```

This creates and applies your first database migration.

## 9. Use Prisma in Node.js

Import Prisma Client into your backend:

```javascript
const { PrismaClient } = require("@prisma/client");

const prisma = new PrismaClient();
```

Example: Retrieve all products.

```javascript
const products = await prisma.product.findMany();
```

Example: Create a product.

```javascript
const product = await prisma.product.create({
  data: {
    name: "Laptop",
    price: 45000,
    stock: 10
  }
});
```

## 10. API Endpoints

Here is the first version of the backend API:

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

## 11. Useful Prisma Commands

| Command | Description |
|---|---|
| `npx prisma -v` | Check Prisma version |
| `npx prisma validate` | Validate schema |
| `npx prisma generate` | Generate Prisma Client |
| `npx prisma migrate dev --name init` | Create migration |
| `npx prisma migrate status` | Check migration status |
| `npx prisma studio` | Open Prisma Studio |
| `npx prisma db pull` | Pull database schema |
| `npx prisma migrate deploy` | Apply migrations in production |

## 12. Production Deployment

Before deploying your backend:

1. Configure your production database connection.
2. Set the `DATABASE_URL` environment variable on your hosting provider.
3. Generate Prisma Client:

   ```bash
   npx prisma generate
   ```

4. Apply production migrations:

   ```bash
   npx prisma migrate deploy
   ```

5. Never upload your `.env` file or database credentials to GitHub.

## 13. Important Notes

- TiDB Cloud is compatible with the MySQL protocol.
- Prisma uses the MySQL provider to connect to TiDB.
- Ensure your TiDB cluster is running and accessible.
- Check your database credentials and SSL configuration.
- Test migrations against your TiDB cluster before production deployment.
- If your hosting provider does not support Prisma, consider using the `mysql2` package directly.

## Technologies

- Node.js
- Express.js
- Prisma ORM
- MySQL
- TiDB Cloud
- JavaScript
