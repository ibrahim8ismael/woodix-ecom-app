Woodix - Cursor AI Rules
Project Context

You are working on Woodix, an e-commerce platform specializing in CNC MDF wood products. The project is built as a Next.js 14 application with TypeScript, targeting end-users (B2C) who can browse products, select sizes and colors, add to cart, and order with Cash on Delivery. An integrated Admin Dashboard allows product, order, and user management.

Business Model & Strategy
Target Audience

Primary: B2C customers (individual buyers in Egypt and regional markets).

Secondary: Designers, decorators, and small businesses who need MDF products.

Geographic: Arabic and English speaking markets.

Business Streams

E-commerce Storefront: Direct sales of MDF wood products.

Custom Orders: Optional future expansion for personalized sizes/types.

Admin Dashboard: Internal management for products, users, and orders.

Revenue Model

Direct Product Sales (main MVP focus).

Future scope: custom designs, bulk orders, and business partnerships.

Key Platform Features

Product catalog with images, sizes, colors, and descriptions.

Multi-language support (English and Arabic).

Cart and checkout system.

Orders with status management.

Admin dashboard for CRUD operations.

Image uploads (Cloudinary).

Technology Stack

Framework: Next.js 14 (App Router).

Language: TypeScript.

Database: MongoDB (Mongoose).

Styling: Tailwind CSS.

Auth: Email + Password (JWT with HttpOnly cookie).

Storage: Cloudinary for images.

MVP Scope

✅ Auth (register/login/logout).

✅ Products CRUD (admin).

✅ Storefront (products list & detail).

✅ Cart + Checkout.

✅ Orders CRUD (admin).

✅ Multi-language (EN/AR).

✅ Cloudinary image upload.

❌ No online payments (Cash on Delivery only).

❌ No analytics (basic order list only).

Development Guidelines

Database connection in lib/db.ts.

Auth helpers in lib/auth.ts.

Cloudinary config in lib/cloudinary.ts.

Reusable utilities in utils/.

Protect /admin/** routes with role check.

Customers only access their own orders.

Code Quality

Clean, readable TypeScript.

Proper naming conventions.

Consistent formatting.

Loading and error states implemented.

Input validation with Zod or custom.

Performance

Optimize product images with Next.js Image.

Implement caching for product list.

Keep MVP lightweight, minimal dependencies.

Git & Deployment

Use clear, descriptive commit messages.

Use feature branches.

Test locally before deploying.

Keep dependencies updated.