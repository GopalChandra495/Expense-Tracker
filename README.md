# Expense Tracker MERN

A full-stack expense tracking application built with the MERN stack (MongoDB, Express, React, Node.js). This application allows users to easily track their income and expenses, manage transactions, and maintain a clear financial overview.

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Node](https://img.shields.io/badge/Node.js-v12+-green)
![Express](https://img.shields.io/badge/Express-v4.17+-blue)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-green)
![React](https://img.shields.io/badge/React-v16+-blue)

## 🌟 Features

- **Add Transactions**: Quickly add income or expense transactions with descriptions and amounts
- **View Transaction History**: See all your transactions in a chronological list
- **Delete Transactions**: Remove transactions from your history
- **Real-time Updates**: Live balance calculation based on all transactions
- **Responsive Design**: Works seamlessly on desktop and mobile devices
- **Clean UI**: Simple and intuitive user interface
- **RESTful API**: Well-structured backend API for transaction management

## 🏗️ Project Architecture

### Tech Stack

**Backend:**
- Node.js - Runtime environment
- Express.js - Web application framework
- MongoDB - NoSQL database
- Mongoose - MongoDB object modeling
- Morgan - HTTP request logger
- Dotenv - Environment variable management
- Colors - Colored console output
- Nodemon - Auto-restart server during development

**Frontend:**
- React - UI library
- Context API - State management
- Axios - HTTP client for API calls

## 📁 Project Structure

```
expense-tracker-mern/
│
├── client/                          # React frontend application
│   ├── public/
│   ├── src/
│   │   ├── components/              # React components
│   │   ├── context/                 # Context API for state management
│   │   ├── App.js
│   │   └── index.js
│   ├── package.json
│   └── README.md
│
├── config/                          # Configuration files
│   ├── db.js                        # MongoDB connection setup
│   └── config.env                   # Environment variables (not committed)
│
├── models/                          # Database models
│   └── Transaction.js               # Transaction schema
│
├── controllers/                     # Route controllers (business logic)
│   └── transactions.js              # Transaction controller with CRUD operations
│
├── routes/                          # API routes
│   └── transactions.js              # Transaction routes
│
├── server.js                        # Express server setup & entry point
├── package.json                     # Backend dependencies
├── LICENSE                          # MIT License
└── README.md                        # This file
```

## 🚀 Quick Start

### Prerequisites

- Node.js (v12 or higher)
- npm or yarn
- MongoDB Atlas account or local MongoDB installation

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/expense-tracker-mern.git
cd expense-tracker-mern
```

2. **Install backend dependencies**
```bash
npm install
```

3. **Install frontend dependencies**
```bash
cd client
npm install
cd ..
```

4. **Setup environment variables**
Create a `config/config.env` file in the root directory:
```env
PORT=5000
NODE_ENV=development
MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/expense-tracker?retryWrites=true&w=majority
```

### Running the Application

**Development Mode (Backend + Frontend)**
```bash
npm run dev
```
This runs both the Express server and React development server concurrently.

**Backend Only**
```bash
npm run server
```
Runs on `http://localhost:5000`

**Frontend Only**
```bash
npm run client
```
Runs on `http://localhost:3000`

**Production Build**
```bash
cd client
npm run build
cd ..
npm start
```

## 📡 API Endpoints

### GET /api/v1/transactions
Retrieve all transactions
```bash
curl http://localhost:5000/api/v1/transactions
```

### POST /api/v1/transactions
Create a new transaction
```bash
curl -X POST http://localhost:5000/api/v1/transactions \
  -H "Content-Type: application/json" \
  -d '{"text": "Groceries", "amount": -50}'
```

### DELETE /api/v1/transactions/:id
Delete a specific transaction
```bash
curl -X DELETE http://localhost:5000/api/v1/transactions/5f7c8d1a2b3c4d5e6f7g8h9i
```

## 💾 Database Schema

### Transaction Model
```javascript
{
  text: String,           // Description of the transaction
  amount: Number,         // Positive for income, negative for expenses
  createdAt: Date         // Timestamp when transaction was created
}
```

## 📝 License

MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

Gopal Chandra

---
