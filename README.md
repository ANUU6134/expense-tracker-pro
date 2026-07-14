# 💰 Expense Tracker Pro

> A modern full-stack personal finance management application built with **React, Node.js, Express, and MongoDB**. Expense Tracker Pro helps users securely manage their finances by tracking income and expenses, monitoring budgets, and visualizing financial data through an intuitive dashboard.

<p align="center">
  <img src="https://img.shields.io/badge/React-19-blue?logo=react" />
  <img src="https://img.shields.io/badge/Node.js-Backend-green?logo=node.js" />
  <img src="https://img.shields.io/badge/Express.js-API-black?logo=express" />
  <img src="https://img.shields.io/badge/MongoDB-Database-brightgreen?logo=mongodb" />
  <img src="https://img.shields.io/badge/JWT-Authentication-orange" />
  <img src="https://img.shields.io/badge/TailwindCSS-UI-38B2AC?logo=tailwindcss" />
  <img src="https://img.shields.io/badge/License-MIT-blue.svg" />
</p>

---

## 📖 Overview

Managing personal finances should be simple, secure, and insightful. Expense Tracker Pro provides users with an easy way to record income and expenses, monitor spending habits, and gain valuable financial insights through interactive charts and analytics.

The application follows a modern full-stack architecture, separating the frontend and backend while using secure JWT authentication to protect user data.

---

## ✨ Features

### Authentication

* Secure user registration
* User login & logout
* JWT-based authentication
* Password hashing using bcryptjs
* Protected API routes

### Financial Management

* Add income
* Add expenses
* Edit transactions
* Delete transactions
* Organize transactions by category
* Budget planning and tracking
* Search and filter transactions

### Analytics

* Interactive financial dashboard
* Monthly spending summaries
* Income vs Expense comparison
* Dynamic charts and graphs
* Financial insights

### User Experience

* Responsive design
* Modern user interface
* Toast notifications
* Date picker support
* Fast API communication using Axios

---

## 🛠 Tech Stack

### Frontend

* React 19
* React Router
* Tailwind CSS
* Axios
* Chart.js
* Recharts
* React Hot Toast
* React Icons
* React Datepicker
* Headless UI

### Backend

* Node.js
* Express.js
* JWT Authentication
* Express Validator
* bcryptjs
* CORS
* dotenv

### Database

* MongoDB
* Mongoose

---

## 🏗 System Architecture

```text
                  React Frontend
                         │
                   Axios Requests
                         │
                Express REST API
                         │
          JWT Authentication Middleware
                         │
                 Business Logic Layer
                         │
                 MongoDB + Mongoose
```

---

## 📁 Project Structure

```text
expense-tracker-pro/

├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── ...
│
├── backend/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── server.js
│   ├── package.json
│   └── ...
│
└── README.md
```

---

## 🚀 Installation

### Clone the repository

```bash
git clone https://github.com/ANUU6134/expense-tracker-pro.git
```

```bash
cd expense-tracker-pro
```

---

### Install Backend Dependencies

```bash
cd backend
npm install
```

---

### Install Frontend Dependencies

```bash
cd ../frontend
npm install
```

---

## ⚙ Environment Variables

Create a `.env` file inside the **backend** folder.

```env
PORT=5000

MONGO_URI=your_mongodb_connection_string

JWT_SECRET=your_secret_key

CLIENT_URL=http://localhost:3000
```

---

## ▶ Running the Project

### Backend

```bash
cd backend
npm run dev
```

### Frontend

```bash
cd frontend
npm start
```

---

## 🌐 API Overview

| Method | Endpoint              | Description           |
| ------ | --------------------- | --------------------- |
| POST   | /api/auth/register    | Register a new user   |
| POST   | /api/auth/login       | Authenticate user     |
| GET    | /api/transactions     | Retrieve transactions |
| POST   | /api/transactions     | Create transaction    |
| PUT    | /api/transactions/:id | Update transaction    |
| DELETE | /api/transactions/:id | Delete transaction    |

---

## 📊 Dashboard Highlights

* Financial overview
* Income tracking
* Expense tracking
* Budget monitoring
* Monthly summaries
* Interactive charts
* Spending trends
* Category analysis

---

## 🔒 Security

* JWT Authentication
* Password hashing with bcryptjs
* Input validation
* Protected API routes
* Environment variables for sensitive credentials

---

## 📱 Responsive Design

Expense Tracker Pro is designed to provide a seamless experience across:

* Desktop
* Laptop
* Tablet
* Mobile devices

---

## 🚀 Deployment

The application can be deployed using services such as:

* Render
* Railway
* Vercel (Frontend)
* MongoDB Atlas

---

## 🗺 Roadmap

Future improvements include:

* Email verification
* Password reset
* Recurring transactions
* Multi-currency support
* CSV and PDF export
* AI-powered spending insights
* Notifications and reminders
* Dark mode
* Profile customization

---

## 🤝 Contributing

Contributions, suggestions, and feature requests are welcome.

If you would like to contribute:

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Mohammed Hussen**

Full Stack Developer | Automation Developer | Python Enthusiast

GitHub: https://github.com/ANUU6134

---

⭐ If you found this project useful, consider giving it a star.
