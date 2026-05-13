# 🏆 Student Achievement Hub — Demo Version

A full-stack web app for tracking and showcasing student achievements.

---

## 📁 Project Structure

```
student-hub/
├── backend/
│   ├── server.js        ← Express API + static file server
│   └── package.json
├── frontend/
│   └── public/
│       └── index.html   ← Single-page frontend (all-in-one)
├── setup.sql            ← Optional: manual DB setup
└── README.md
```

---

## 🚀 Quick Start

### 1. Install Node.js Dependencies
```bash
cd backend
npm install
```

### 2. Configure MySQL (Optional)
The backend **auto-creates** the database and tables on startup.
If you prefer to set it up manually:
```bash
mysql -u root -p < setup.sql
```

Edit DB credentials in `backend/server.js` (top of file):
```js
const DB_CONFIG = {
  host: 'localhost',
  user: 'root',
  password: 'YOUR_PASSWORD',   // ← change this
  database: 'student_hub_demo',
};
```

> **No MySQL?** No problem! The backend automatically falls back to  
> **in-memory demo mode** — all features work, data resets on restart.

### 3. Start the Server
```bash
cd backend
node server.js
```

Open: **http://localhost:3000**

---

## 🔑 Demo Login Credentials

| Role      | Username  | Password |
|-----------|-----------|----------|
| Student   | student1  | 1234     |
| Student   | student2  | 1234     |
| Admin     | admin1    | 1234     |
| Recruiter | hr1       | 1234     |

---

## 📄 API Reference

| Method | Endpoint                  | Description                        |
|--------|---------------------------|------------------------------------|
| POST   | `/login`                  | Authenticate user, return role     |
| GET    | `/achievements?user_id=X` | Get achievements (optional filter) |
| POST   | `/add-achievement`        | Add new achievement                |
| PUT    | `/verify/:id`             | Mark achievement as verified       |
| GET    | `/verified-students?skill=X` | Get verified students (filter)  |
| GET    | `/db-status`              | Check MySQL connection status      |

---

## 🎨 Tech Stack

- **Frontend**: Vanilla HTML/CSS/JS (no build step!)
- **Backend**: Node.js + Express
- **Database**: MySQL 8+ (auto-fallback to in-memory)

---

## 🗄️ Database Schema

### `users`
| Column   | Type         | Notes              |
|----------|--------------|--------------------|
| id       | INT PK AUTO  |                    |
| name     | VARCHAR(100) |                    |
| username | VARCHAR(50)  | UNIQUE             |
| password | VARCHAR(50)  | Plain text (demo)  |
| role     | VARCHAR(20)  | student/admin/recruiter |
| skills   | TEXT         | Comma-separated    |

### `achievements`
| Column      | Type         | Notes                    |
|-------------|--------------|--------------------------|
| id          | INT PK AUTO  |                          |
| user_id     | INT FK       | → users.id               |
| title       | VARCHAR(100) |                          |
| description | TEXT         |                          |
| category    | VARCHAR(50)  |                          |
| status      | VARCHAR(20)  | pending / verified        |
| created_at  | TIMESTAMP    | Auto-set on insert        |

---

## ✨ Features

### Student Dashboard
- Profile overview with skills
- Achievement stats (total / verified / pending)
- Add new achievements (title, description, category)
- View all submissions with status badges

### Admin Dashboard
- View all student achievements in a sortable table
- Stats overview (total / verified / pending)
- One-click verification of pending achievements
- Pending review queue

### Recruiter Dashboard
- Browse students with verified achievements only
- Filter by skill (e.g. "Python", "React")
- Student cards with achievement list and skill tags
