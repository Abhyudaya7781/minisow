# MiniSOW – Full-Stack Web Application

MiniSOW is a **full-stack web application** inspired by business invoicing platforms like *123fakturera*.  
The project focuses on building a modern, responsive UI with multilingual support and a functional backend including authentication, product management, and database integration.

This project is being developed **incrementally (day-wise)** to demonstrate real-world development workflow.

---

## 🚀 Project Status

**Current State:** Actively developed  
**Type:** Full-Stack (Frontend + Backend)  
**Purpose:** Learning, internship portfolio, and full-stack practice

---

## ✨ Key Features

### 🧑‍💻 Frontend
- Built with **React + Vite**
- Fully responsive (desktop & mobile)
- Transparent navbar
- Multi-language UI with language selector
- Clean white card-based UI
- Smooth animations using **AOS**
- Centralized routing with React Router

### 🔐 Authentication
- User registration with complete business details
- Secure password hashing using **bcrypt**
- Login with JWT authentication
- JWT stored and managed on client side
- Redirects after successful login
- Forgot password flow (3-step verification)

### 📦 Pricelist Module
- Fetches products from backend API
- Editable product table (inline editing)
- Fields:
  - Product / Service name
  - In price
  - Price
  - VAT
  - Unit
  - Stock
  - Description
- Data persisted in PostgreSQL
- Demo data seeded using SQL
- Search and table controls included

### 🌐 Pages Implemented
- `/login`
- `/about`
- `/customers`
- `/contact`
- `/programs`
- `/more`
- `/pricelist`

---

## 🧱 Backend Features

- Node.js + Express
- PostgreSQL database (pg pool)
- JWT-based authentication
- Nodemailer integration (email via Gmail App Password)
- Modular backend structure:
  - Controllers
  - Routes
  - Database connection
- REST APIs for:
  - Authentication
  - Products
  - Translations

---

## 🗄 Database (PostgreSQL)

### Tables Used
- `users`
- `products`
- `translations`

### User Data Stored
- Business name
- Contact person
- Address
- Postal number
- City
- Email
- Phone number
- Password (hashed)
- Language preference

---

## 🧰 Tech Stack

### Frontend
- React (Vite)
- React Router
- Vanilla CSS
- AOS (Animate on Scroll)
- Font Awesome

### Backend
- Node.js
- Express
- PostgreSQL
- pg (connection pooling)
- bcrypt
- jsonwebtoken
- Nodemailer

---

## 📁 Project Structure

minisow-frontend
├── frontend
│ ├── src
│ ├── package.json
│ └── vite.config.js
│
├── backend
│ ├── routes
│ ├── controllers
│ ├── db
│ ├── server.js
│ └── package.json


---

## ▶️ Running the Project Locally

### Frontend
```bash
cd frontend
npm install
npm run dev
```

### Backend
cd backend
npm install
npm run dev
