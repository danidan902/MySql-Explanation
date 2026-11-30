# Prisma Setup Guide

## 1. Create Your Prisma Schema

Define your `User`, `Product`, `Order`, and `Category` models in `prisma/schema.prisma`.

## 2. Validate Your Schema

Run the following command:

```bash
npx prisma validate
```

This checks your Prisma schema for errors.

## 3. Generate Prisma Client

Run:

```bash
npx prisma generate
```

This generates Prisma Client, allowing you to interact with your database using JavaScript.

## 4. Create Database Tables

Run:

```bash
npx prisma migrate dev --name init
```

This creates and applies your first database migration.

## 5. Use Prisma in Node.js

Example:

```javascript
const products = await prisma.product.findMany();
```

This retrieves all products from your database using Prisma Client.

npx prisma validate

Test-NetConnection gateway01.ap-northeast-1.prod.aws.tidbcloud.com -Port 4000
