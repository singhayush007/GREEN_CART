# 🛒 GreenCart — Full Stack Grocery E-Commerce Platform

<div align="center">

![GitHub stars](https://img.shields.io/github/stars/singhayush007/greencart?style=flat-square)
![GitHub forks](https://img.shields.io/github/forks/singhayush007/greencart?style=flat-square)
![GitHub issues](https://img.shields.io/github/issues/singhayush007/greencart?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)
![Made with React](https://img.shields.io/badge/Stack-React_19_+_Node.js_+_MongoDB-61DAFB?style=flat-square&logo=react&logoColor=white)

**A production-ready full-stack grocery e-commerce platform with seller dashboard, Cloudinary image uploads, Razorpay payments, JWT authentication, and COD support.**

[🐛 Report Bug](https://github.com/singhayush007/greencart/issues) · [✨ Request Feature](https://github.com/singhayush007/greencart/issues)

</div>

---

## 📸 Screenshot

<div align="center">
  <img src="client/src/assets/greencart.png" alt="GreenCart E-Commerce Screenshot" width="100%" style="border-radius: 12px; border: 1px solid #e5e7eb;" />
</div>

---

## 📋 Table of Contents

- [About](#-about)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Folder Structure](#️-folder-structure)
- [Getting Started](#-getting-started)
- [Environment Variables](#-environment-variables)
- [Running the App](#️-running-the-app)
- [API Endpoints](#-api-endpoints)
- [Deployment](#️-deployment)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🧠 About

**GreenCart** is a complete full-stack grocery e-commerce platform built with React 19 and Node.js/Express. It features a buyer-facing storefront where users can browse products by category, manage a cart, save delivery addresses, and pay via Razorpay or Cash on Delivery. A seller/admin panel allows product management, image uploads via Cloudinary, and order tracking.

---

## ✨ Features

- 🔐 **JWT Authentication** — Secure signup/login for both buyers and sellers with cookie-based sessions
- 🛒 **Shopping Cart** — Add, update, and remove items with persistent cart synced to MongoDB
- 🏪 **Seller Dashboard** — Add/manage products, view and fulfill orders
- 📦 **Order Management** — Place orders via COD or Razorpay; track status from seller dashboard
- 💳 **Razorpay Payments** — Full payment flow with server-side signature verification
- 🖼️ **Cloudinary Uploads** — Sellers upload product images directly to Cloudinary CDN via Multer
- 📍 **Address Management** — Save and manage multiple delivery addresses
- 🗂️ **Product Categories** — Browse products by category with filtering
- ⭐ **Best Sellers** — Highlighted top products on the homepage
- 📱 **Responsive Design** — Fully mobile-friendly with Tailwind CSS v4
- 🚀 **Vite + React 19** — Fast HMR dev experience with React Router v7

---

## 🛠 Tech Stack

| Category | Technology |
|----------|-----------|
| Frontend | React 19, Vite 6 |
| Routing | React Router v7 |
| Styling | Tailwind CSS v4 |
| Backend | Node.js, Express.js |
| Database | MongoDB (Atlas), Mongoose |
| Authentication | JWT, bcryptjs, cookie-parser |
| Image Uploads | Cloudinary, Multer |
| Payments | Razorpay |
| HTTP Client | Axios |
| Notifications | React Hot Toast |
| Dev Server | Nodemon |

---

## 🗂️ Folder Structure

```
greencart/
│
├── client/                          # React frontend (Vite)
│   └── src/
│       ├── assets/                  # Images, icons, static assets
│       ├── components/              # Shared UI components
│       │   ├── Navbar.jsx
│       │   ├── Footer.jsx
│       │   ├── MainBanner.jsx
│       │   ├── BestSeller.jsx
│       │   ├── Categories.jsx
│       │   ├── ProductCard.jsx
│       │   ├── Login.jsx
│       │   ├── NewsLetter.jsx
│       │   ├── BottomBanner.jsx
│       │   └── seller/
│       │       └── SellerLogin.jsx
│       ├── context/
│       │   └── AppContext.jsx       # Global state (cart, user, products)
│       ├── pages/                   # Buyer pages
│       │   ├── Home.jsx
│       │   ├── AllProducts.jsx
│       │   ├── ProductCategory.jsx
│       │   ├── ProductDetails.jsx
│       │   ├── Cart.jsx             # Cart + Razorpay checkout
│       │   ├── MyOrders.jsx
│       │   ├── AddAddress.jsx
│       │   └── seller/              # Seller dashboard pages
│       │       ├── SellerLayout.jsx
│       │       ├── AddProduct.jsx
│       │       ├── ProductList.jsx
│       │       └── Orders.jsx
│       ├── App.jsx
│       └── main.jsx
│
├── server/                          # Node.js + Express backend
│   ├── configs/
│   │   ├── db.js                    # MongoDB connection
│   │   ├── cloudinary.js            # Cloudinary setup
│   │   └── multer.js                # Multer file upload config
│   ├── controllers/
│   │   ├── userController.js
│   │   ├── sellerController.js
│   │   ├── productController.js
│   │   ├── cartController.js
│   │   ├── addressController.js
│   │   └── orderController.js       # COD + Razorpay logic
│   ├── middlewares/
│   │   ├── authUser.js
│   │   └── authSeller.js
│   ├── models/
│   │   ├── User.js
│   │   ├── Product.js
│   │   ├── Order.js
│   │   └── Address.js
│   ├── routes/
│   │   ├── userRoute.js
│   │   ├── sellerRoute.js
│   │   ├── productRoute.js
│   │   ├── cartRoute.js
│   │   ├── addressRoute.js
│   │   └── orderRoute.js
│   ├── server.js                    # Express entry point
│   └── .env                         # Environment variables
```

---

## 🚀 Getting Started

### Prerequisites

- Node.js 18+
- npm
- A [MongoDB Atlas](https://cloud.mongodb.com) cluster (free tier)
- A [Cloudinary](https://cloudinary.com) account (free tier)
- A [Razorpay](https://dashboard.razorpay.com) account (test mode)

### 1. Clone the repository

```bash
git clone https://github.com/singhayush007/greencart.git
cd greencart
```

### 2. Install dependencies

```bash
# Backend
cd server && npm install

# Frontend
cd ../client && npm install
```

---

## 🔐 Environment Variables

### `server/.env`

```env
PORT=4000
JWT_SECRET=your_jwt_secret

# Admin / Seller credentials
SELLER_EMAIL=admin@greencart.com
SELLER_PASSWORD=your_password

# MongoDB Atlas
MONGODB_URI=mongodb+srv://<user>:<password>@cluster0.mongodb.net/?appName=Cluster0

# Cloudinary — https://cloudinary.com/console
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Razorpay — https://dashboard.razorpay.com/app/keys
RAZORPAY_KEY_ID=rzp_test_...
RAZORPAY_KEY_SECRET=your_secret

NODE_ENV=development
```

### `client/.env`

```env
VITE_BACKEND_URL=http://localhost:4000
VITE_CURRENCY=₹
VITE_RAZORPAY_KEY_ID=rzp_test_...
```

---

## ▶️ Running the App

Open two terminals:

```bash
# Terminal 1 — Backend (runs on http://localhost:4000)
cd server
npm run server

# Terminal 2 — Frontend (runs on http://localhost:5173)
cd client
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

### Seller Panel

Go to [http://localhost:5173/seller](http://localhost:5173/seller) and log in with your `SELLER_EMAIL` and `SELLER_PASSWORD` to add products and manage orders.

---

## 📡 API Endpoints

### User Auth
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/user/register` | Register new user |
| POST | `/api/user/login` | Login user |
| GET | `/api/user/is-auth` | Verify auth token |
| GET | `/api/user/logout` | Logout user |

### Seller Auth
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/seller/login` | Seller login |
| GET | `/api/seller/is-auth` | Verify seller token |
| GET | `/api/seller/logout` | Seller logout |

### Products
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/product/add` | Add product (seller) |
| GET | `/api/product/list` | Get all products |
| GET | `/api/product/single` | Get single product |
| DELETE | `/api/product/delete` | Delete product (seller) |

### Orders
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/order/cod` | Place order (Cash on Delivery) |
| POST | `/api/order/razorpay` | Create Razorpay order |
| POST | `/api/order/verifyRazorpay` | Verify Razorpay payment signature |
| GET | `/api/order/user` | Get user's orders |
| GET | `/api/order/seller` | Get all orders (seller) |

### Cart
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/cart/update` | Update cart items |
| GET | `/api/cart/get` | Get user cart |

### Address
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/address/add` | Add delivery address |
| GET | `/api/address/get` | Get user addresses |

---

## ☁️ Deployment

### Backend — Vercel / Railway

The server includes a `vercel.json` for easy Vercel deployment:

1. Push the `server/` folder to GitHub
2. Import on [Vercel](https://vercel.com) or [Railway](https://railway.app)
3. Add all environment variables from `server/.env`
4. Deploy

### Frontend — Vercel

1. Push the `client/` folder to GitHub
2. Import on [Vercel](https://vercel.com)
3. Set `VITE_BACKEND_URL` to your deployed backend URL
4. Deploy — Vercel auto-deploys on every push to `main`

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

---

<div align="center">
  Copyright 2026 © GreenCart. All Rights Reserved.
</div>
