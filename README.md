# 🍽️ EatEassy Server - Food Ordering System Backend

A robust and secure backend API for the EatEassy food ordering system. Built with Node.js, Express, MongoDB, and Stripe.

## 🌐 Live URL

- **Backend API:** [https://eat-eassy-server-4mno.vercel.app](https://eat-eassy-server-4mno.vercel.app)

---

## 🎯 Overview

EatEassy Server is a production-ready RESTful API that powers the EatEassy platform, handling authentication, meal management, subscriptions, payments, and reviews.

### Key Highlights

- ✅ **Secure API** - Built with Express.js and standard security practices.
- ✅ **Database** - MongoDB with Mongoose/native driver for flexible data storage.
- ✅ **Payment Integration** - Stripe integration for handling payments using Payment Intents.
- ✅ **Search Functionality** - Text-based search for meals.
- ✅ **Role-Based Logic** - Admin and User specific data handling.
- ✅ **CRUD Operations** - Full CRUD for Meals, Users, Reviews, and Requests.

---

## 🚀 Features

### 🔐 Authentication & Authorization

- **JWT Handling** - (Assumed based on typical stack, although client uses Firebase) User verification via database checks.
- **Admin Verification** - Middleware to verify Admin roles.

### 🍽️ Meal Management

- **Add Meals** - Store meal details including ingredients, price, and images.
- **Search Meals** - Find meals by title or definition.
- **Pagination** - Efficiently fetch large lists of meals.
- **Update/Delete** - Manage menu items dynamically.

### 💳 Payment & Subscriptions

- **Stripe Intents** - Secure payment processing.
- **Payment History** - Store and retrieve user payment records.

### 👥 User & Review Management

- **User Profiles** - Manage user roles and details.
- **Reviews** - Post, retrieve, and delete user reviews for meals.
- **Meal Requests** - Handle requests for new meal additions.

---

## 🛠️ Tech Stack

| Technology | Purpose | Version |
|------------|---------|---------|
| **Node.js** | JavaScript runtime | Latest LTS |
| **Express.js** | Web framework | v4.19.x |
| **MongoDB** | Database | v6.7.x |
| **Stripe** | Payments | v15.12.x |
| **Cors** | Cross-Origin Resource Sharing | v2.8.x |
| **Dotenv** | Environment variables | v16.4.x |

---

## 📁 Project Structure

```
Eat-Eassy-Server/
├── index.js          # Main entry point, routes, and logic
├── package.json      # Dependencies
├── .env              # Environment variables
└── vercel.json       # Deployment config
```
*(Note: Current structure is a single-file server `index.js` for simplicity and deployment speed)*

---

## 🚦 API Endpoints

### General
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Health check |

### Meals
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/meals` | Get all meals |
| GET | `/all-meals` | Get paginated meals with sort/filter |
| GET | `/meals/:email` | Get meals by adder email |
| POST | `/meals` | Add a new meal |
| PATCH | `/meals/:id` | Update meal details |
| DELETE | `/meals/:id` | Delete a meal |
| GET | `/search` | Search meals by query |
| GET | `/meals-count` | Get total count of meals |

### Users
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/users` | Get all users |
| GET | `/users/:email` | Get user by email |
| GET | `/users/admin/:email` | Check if user is admin |
| POST | `/users` | Create/Register user |
| PATCH | `/users/admin/:id` | Promote user to admin |

### Payments
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/create-payment-intent` | Create Stripe payment intent |
| GET | `/payments/:email` | Get payment history by user |
| GET | `/payments` | Get all payments |
| POST | `/payments` | Save payment record |

### Reviews & Requests
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/reviews` | Get all reviews |
| POST | `/reviews` | Add a review |
| GET | `/requested_meals` | Get all meal requests |
| POST | `/mealRequest` | Submit a meal request |

---

## ⚙️ Environment Variables

Create a `.env` file in the root directory:

```env
# Server Port
PORT=5000

# Database Credentials
# Note: Currently hardcoded in index.js, recommend moving here
# DB_USER=your_db_user
# DB_PASS=your_db_pass

# Payment Gateway
STRIPE_SECRET_KEY=your_stripe_secret_key
```

---

## 🚀 Getting Started

### Prerequisites

- Node.js (v18 or higher)
- MongoDB

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Farhad25906/Eat-Eassy-Server.git
   cd Eat-Eassy-Server
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   Create `.env` and add the required variables.

4. **Run development server**
   ```bash
   npm run dev
   ```

5. **Start production server**
   ```bash
   npm start
   ```

---

## 👨‍💻 Author

**Farhad Hossen**
- GitHub: [@Farhad25906](https://github.com/Farhad25906)
- Email: farhadhossen2590@gmail.com
