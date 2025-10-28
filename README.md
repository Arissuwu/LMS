# 📚 Library Management System

A full-stack **Library Management Web Application** built using **Node.js**, **Express**, and **MySQL**, designed to help manage books, users, and transactions in a digital library.  
It includes separate dashboards for **librarians** and **students**, with authentication, role-based access, and a modern minimal UI.

---

## 🚀 Features

### 👩‍🏫 Librarian Features
- 📊 Dashboard displaying:
  - Total Books  
  - Total Students  
  - Total Transactions  
- ➕ Add, ✏️ Edit, and ❌ Delete Books
- 👥 Manage Users (view and remove)
- 🔁 Manage Borrow and Return Transactions
- 💰 Automatic Fine Calculation (in ₹)
- 🌓 Dark Mode Toggle
- ✨ Minimal & Modern Design (smooth animations, responsive layout)

### 🎓 Student Features
- 📚 View available books
- 🔍 Search books by title, author, or category
- 🧾 See borrowing history and fines
- 🔑 Secure Login & Logout
- 🧠 Clean and easy-to-use student dashboard

---

## 🛠️ Tech Stack

| Layer | Technology Used |
|-------|------------------|
| **Frontend** | HTML5, CSS3, Vanilla JavaScript |
| **Backend** | Node.js, Express.js |
| **Database** | MySQL |
| **Authentication** | JSON Web Token (JWT) |
| **Styling** | Modern minimal aesthetic theme + responsive design |
| **Server Type** | Express Static Hosting |

---

## 🗂️ Folder Structure

Library-Management-System/
├── backend/
│ ├── package-lock.json
│ ├── package.json
│ ├── sync.js
│ ├── testconnection.js
│ ├── app.js
│ ├── .env
│ ├── /models
│ ├── /routes
│ ├── /middleware
│ └── /config
│
├── frontend/
│ ├── index.html
│ ├── login.html
│ ├── register.html
│ ├── student.html
│ ├── books.html
│ ├── users.html
│ ├── transactions.html
│ ├── style.css
│ └── script.js
│ └── login.js
│ └── register.js
│
├── screenshots/
│ ├── login.png
│ ├── librarian-dashboard.png
│ ├── student-dashboard.png
│
└── README.md


---

## ⚙️ How to Run the Project Locally

### 🧩 1. Clone or Download the Project
```bash
git clone https://github.com/Arissuwu/LMS.git

```

or just download the zip file and extract it.

🧱 2. Install Dependencies

Go to the backend folder and install all Node.js dependencies:

```bash
cd backend
npm install
```

🗄️ 3. Setup the Database (MySQL)

Open XAMPP / MySQL Workbench / phpMyAdmin

Create a new database named:

```bash
library_db
```

Update the .env file inside the backend folder with your credentials:

```bash
DB_HOST=localhost
DB_USER=root
DB_PASS=
DB_NAME=library_db
JWT_SECRET=your_secret_key
PORT=5000
```

(You can leave DB_PASS empty if you have no MySQL password.)

▶️ 4. Start the Backend Server

Run the Node.js server:
```bash
node app.js
```

or use nodemon for auto-reload:
```bash
npx nodemon app.js
```

🌐 5. Access the App

Once the server is running, open:
```bash
http://localhost:5000
```

The frontend and backend are fully integrated — you can directly log in, register, or access dashboards.

🧑‍💻 Developer Info

Developer: Aris Lassaint Syiem
🎓 B.Sc Computer Science Project — 2025
🏫 Library Management System (Full Stack Node.js Project)
