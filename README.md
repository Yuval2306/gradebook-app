# 📘 Gradebook Web App

A full‑stack web application for managing **students, courses, grades, and reports**, built with:

- **Node.js + Express** (Backend REST API)
- **AngularJS 1.8** (Frontend SPA)
- **PostgreSQL / SQLite** (Database)
- **JWT Authentication**
- **Render.com Deployment**

---

## 🚀 Features

### 🔐 Authentication & Authorization
- JWT-based login system  
- Password hashing with bcrypt  
- Role-based permissions:
  - Admin – full control
  - Teacher – manage students & grades
  - Student – view grades only

---

## 🧑‍🏫 Admin Features
- Create / delete courses  
- Add teachers & link them to courses  
- Import & export data (CSV, PDF reports)

---

## 👨‍🏫 Teacher Features
- Add student grades  
- Manage evaluations (exams, assignments)
- Generate PDF summary reports (client-side)
- Export CSV/Excel (client-side)

---

## 👨‍🎓 Student Features
- View grades  
- View personal evaluations and final average  

---

### 🌐 Deployment
- Frontend: Render Static Site  
- Backend: Render Web Service  
- Database: Render PostgreSQL  

---

## 🏗 System Architecture

```
Frontend  →  AngularJS (1.8)
Backend   →  Node.js + Express
Database  →  PostgreSQL on Render (production)
           SQLite locally (automatic fallback)
Hosting   →  Render (Web Service + Postgres)
```

---

## 📁 Project Structure

```
gradebook-app-main/
│
├── backend/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── app.js
│   ├── migrate-names.js
│   ├── gradingapp.db (local SQLite)
│   └── package.json
│
├── frontend/
│   ├── css/
│   ├── js/
│   │   ├── controllers/
│   │   ├── services/
│   │   ├── app.js
│   │   └── debug.js
│   ├── views/
│   ├── index.html
│   └── package.json
│
└── README.md
```

---

## 🔌 API Overview

> ⚠️ *Note:* PDF/CSV generation is **client-side**, not server-side.

| Method | Endpoint               | Description                     |
|--------|------------------------|---------------------------------|
| POST   | `/api/auth/login`      | Login (JWT)                     |
| GET    | `/api/students`        | Get all students                |
| GET    | `/api/students/:id`    | Get student details             |
| POST   | `/api/grades`          | Add grade                       |
| GET    | `/api/grades/:id`      | Get student grades              |
| GET    | `/api/health`          | Health check                    |

---

## 🧪 Demo Accounts

| Role | Email | Password |
|------|--------|----------|
| Admin | admin@gradebook.com | admin123 |
| Teacher | teacher@gradebook.com | teacher123 |
| Student | student@gradebook.com | student123 |

---

## 🖥 Running Locally

### 1️⃣ Start Backend  
```bash
cd backend
npm install
npm start
```

Backend runs at:  
👉 `http://localhost:3000/api`

---

### 2️⃣ Start Frontend  
```bash
cd frontend
npx http-server -p 8080
```

Frontend runs at:  
👉 `http://localhost:8080`

Frontend automatically detects **local mode**.

---

## ☁ Deployment Links

### 🌍 Production app:
```
https://gradebook-app-0.onrender.com
```

---

## 🛡 Tech

- Node.js / Express  
- AngularJS 1.8  
- PostgreSQL / SQLite  
- JWT Authentication  
- Render.com hosting  
- HTML / CSS / JS  
- PDFKit (PDF export)  
- JSON2CSV (CSV export)

---

## 🛡 Security
- JWT authentication with expiration
- Password hashing with bcrypt
- Protected routes using Express middleware
- LocalStorage token handling with AngularJS
- CORS configured for production

---

## 👨‍💻 Author
**Yuval Boker**  
Full‑Stack & Software Developer  
