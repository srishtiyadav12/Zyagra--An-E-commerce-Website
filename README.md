# 🛒 Zyagra — An E-Commerce Website

Zyagra is a full-stack grocery e-commerce web application built with the MERN stack (MongoDB, Express.js, React, Node.js). It allows customers to browse products, manage a cart and wishlist, place orders, and track them — while giving admins a dedicated dashboard to manage products, orders, and users.

---

## 📁 Project Structure

```
Zyagra--An-E-commerce-Website-main/
├── Client/          # React frontend (Vite)
│   └── src/
│       ├── components/   # Reusable UI components
│       ├── context/      # Auth & Cart context providers
│       ├── pages/        # All page-level components
│       └── style/        # CSS stylesheets
└── Server/          # Node.js + Express backend
    ├── models/      # Mongoose data models
    ├── routes/      # API route handlers
    └── server.js    # Entry point
```

---

## 🚀 Features

### Customer Side
- 🏠 **Home Page** — Hero slider, product categories, and featured products
- 🛍️ **Product Listing** — Browse and filter all available products
- 🛒 **Cart** — Add/remove items, manage quantities
- ❤️ **Wishlist** — Save products for later
- 💳 **Checkout** — Place orders with shipping details
- 📦 **My Orders** — View order history and status
- 👤 **Profile** — View and manage account details
- 🔐 **Auth** — Register and login with JWT-based authentication

### Admin Side
- 🔑 **Admin Login** — Separate admin authentication
- 📊 **Admin Dashboard** — Analytics charts (Chart.js), product management, order management, and user overview
- 🛡️ **Protected Routes** — Admin pages are guarded and inaccessible to regular users

---

## 🧰 Tech Stack

| Layer      | Technology                                      |
|------------|-------------------------------------------------|
| Frontend   | React 19, React Router v7, Axios, React Icons   |
| Charts     | Chart.js, react-chartjs-2                       |
| Build Tool | Vite                                            |
| Backend    | Node.js, Express.js 5                           |
| Database   | MongoDB (via Mongoose)                          |
| Auth       | JSON Web Tokens (JWT), bcryptjs                 |
| Dev Tool   | Nodemon                                         |

---

## 🗃️ Database Models

- **User** — `fullName`, `email`, `phone`, `password` (hashed), `shippingAddress`, `role`
- **Product** — `name`, `image`, `description`, `price`, `quantity`, `category`
- **Order** — order details linked to users and products
- **Admin** — separate admin credentials model

---

## ⚙️ Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or above)
- [MongoDB](https://www.mongodb.com/) (local or Atlas)
- npm

---

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/Zyagra--An-E-commerce-Website.git
cd Zyagra--An-E-commerce-Website
```

---

### 2. Set Up the Backend (Server)

```bash
cd Server
npm install
```

Create a `.env` file in the `Server/` directory:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
PORT=5001
```

Start the server:

```bash
npm start
```

The backend will run at `http://localhost:5001`.

---

### 3. Set Up the Frontend (Client)

```bash
cd ../Client
npm install
npm run dev
```

The frontend will run at `http://localhost:5173` (default Vite port).

---

## 🔌 API Endpoints

| Method | Endpoint               | Description              |
|--------|------------------------|--------------------------|
| POST   | `/api/users/register`  | Register a new user      |
| POST   | `/api/users/login`     | Login user               |
| GET    | `/api/users/userdetails` | Get user details       |
| GET    | `/api/products`        | Get all products         |
| POST   | `/api/products`        | Add a product (admin)    |
| GET    | `/api/orders`          | Get orders               |
| POST   | `/api/orders`          | Place an order           |
| POST   | `/api/admins/login`    | Admin login              |

---

## 📄 Pages Overview

| Route            | Page                  | Access       |
|------------------|-----------------------|--------------|
| `/`              | Home Page             | Public       |
| `/products`      | Product Listing       | Public       |
| `/login`         | User Login            | Public       |
| `/signup`        | User Registration     | Public       |
| `/cart`          | Cart                  | User         |
| `/wishlist`      | Wishlist              | User         |
| `/checkout`      | Checkout              | User         |
| `/myorders`      | My Orders             | User         |
| `/profile`       | User Profile          | User         |
| `/about`         | About Page            | Public       |
| `/contact`       | Contact Page          | Public       |
| `/support`       | Support Page          | Public       |
| `/admin/login`   | Admin Login           | Public       |
| `/admin`         | Admin Dashboard       | Admin only   |

---

## 🤝 Contributing

1. Fork the project
2. Create a feature branch (`git checkout -b feature/YourFeature`)
3. Commit your changes (`git commit -m 'Add YourFeature'`)
4. Push to the branch (`git push origin feature/YourFeature`)
5. Open a Pull Request
