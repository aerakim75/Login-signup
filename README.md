# 🔐 Login-Signup System (Express + React, No Database)

A simple **username-password login system** built with **Express (Node.js)** for backend and **React** for frontend.  
👉 This version does **not use any database**. Users are stored temporarily in memory (array).  
⚠️ Once the server restarts, all registered users are cleared.

---

## 🚀 Features
- ✅ Signup with username & password  
- ✅ Prevent duplicate usernames  
- ✅ Login authentication with middleware  
- ✅ User sessions stored in memory (not permanent)  
- ✅ Postman testing support  
- ✅ React frontend for UI  

---

## 📂 Project Structure
login-signup-system/
├── backend/
│   ├── server.js
│   ├── routes/authRoutes.js
│   ├── middleware/authMiddleware.js
│   └── data/users.js
└── frontend/
    ├── package.json
    └── src/
        ├── App.js
        ├── components/LoginForm.js
        ├── components/SignupForm.js
        └── index.js

## Postman

POST http://localhost:5000/auth/signup
POST http://localhost:5000/auth/login

## ✅ Tech Stack

Backend: Node.js, Express

Frontend: React

Testing: Postman

Enrollment no.: 1401/INFI25/029
