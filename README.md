<div align="center">

# 📚 College Library Management System

**A full-stack library management platform with role-based access, built with FastAPI, Streamlit and MySQL.**

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![License](https://img.shields.io/github/license/ARAGALAGOVARDHANREDDY/library-management-system)](LICENSE)

[Live Demo](https://library-management-system-samhmao4ktdhxn33vdwqkl.streamlit.app/) · [API Docs](https://library-management-system-1-lwom.onrender.com/docs) · [Report a Bug](https://github.com/ARAGALAGOVARDHANREDDY/library-management-system/issues)

</div>

---

## 📑 Table of Contents

- [About the Project](#-about-the-project)
- [Screenshots](#-screenshots)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Deployment](#-deployment)
- [Usage Guide](#-usage-guide)
- [API Overview](#-api-overview)
- [Sample Data](#-sample-data)
- [Security](#-security)
- [Roadmap](#-roadmap)
- [License](#-license)
- [Author](#-author)

---

## 📖 About the Project

The **College Library Management System** replaces manual registers and spreadsheets with a simple web application. Librarians manage the book catalogue and student records, students borrow and return books, and administrators control staff access. Every action is protected by login and role-based permissions.

The project is split into a **FastAPI** backend that handles business logic and security, and a **Streamlit** frontend that provides the user interface. Data is stored in **MySQL**, and the whole system runs on free cloud tiers.

> ⏳ The backend runs on Render's free plan, which sleeps when idle. The first request after a quiet period can take about a minute.

---

## 🖼️ Screenshots

<div align="center">

### Login Page
![Login Page](images/login.png)

### Dashboard
![Dashboard](images/dashboard.png)

</div>

---

## ✨ Features

- 🔐 **Secure authentication** with JWT tokens and bcrypt password hashing
- 👥 **Role-based access control** for Admin, Librarian and Student
- 📘 **Book catalogue** with add, edit, delete, browse and search by title, author and category
- 🧑‍🎓 **Member management** with unique Member IDs
- 📝 **Student self-registration** that works only when the email and Member ID match a record created by staff
- 🔄 **Borrow and return** with live tracking of available copies, protected against two users taking the last copy at once
- 📊 **Dashboard** with collection and borrowing statistics
- 🛡️ **Staff account management** for admins to create librarian and admin accounts

### Permissions by role

| Feature | Student | Librarian | Admin |
|---|:---:|:---:|:---:|
| View dashboard and books | ✅ | ✅ | ✅ |
| Borrow books | ✅ | – | – |
| Return books | ✅ | ✅ | ✅ |
| Manage books | – | ✅ | ✅ |
| Manage members | – | ✅ | ✅ |
| Manage staff accounts | – | – | ✅ |

---

## 🧱 Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Streamlit, Pandas, Requests |
| Backend | FastAPI, Uvicorn |
| ORM and driver | SQLAlchemy, PyMySQL |
| Database | MySQL (TiDB Cloud in production) |
| Authentication | python-jose (JWT), Passlib with bcrypt |
| Hosting | Streamlit Community Cloud, Render, TiDB Cloud |

---

## 🏗️ Architecture

```
┌──────────┐     ┌───────────────┐     ┌──────────────┐     ┌──────────────┐
│ Browser  │ ──▶ │ Streamlit UI  │ ──▶ │ FastAPI API  │ ──▶ │ MySQL / TiDB │
└──────────┘     │  (frontend/)  │     │  (backend/)  │     │  (library_db)│
                 └───────────────┘     └──────────────┘     └──────────────┘
```

The Streamlit app never touches the database directly. It sends HTTP requests to the FastAPI backend, which handles authentication, permissions and all data access.

---

## 📁 Project Structure

```
library-management-system/
├── backend/
│   ├── main.py            # FastAPI app, routers, dashboard endpoint
│   ├── auth.py            # Login, registration, JWT, role checks
│   ├── books.py           # Book CRUD and search
│   ├── members.py         # Member CRUD
│   ├── borrowing.py       # Borrow and return logic
│   ├── models.py          # SQLAlchemy tables
│   ├── schemas.py         # Pydantic request and response models
│   ├── database.py        # Database connection (SSL supported)
│   ├── create_admin.py    # CLI script to create the first admin
│   └── requirements.txt
├── frontend/
│   ├── app.py             # Streamlit user interface
│   └── api.py             # HTTP client for the backend
├── images/                # README screenshots
├── requirements.txt
├── LICENSE
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.10 or newer
- A MySQL server, or a free TiDB Cloud cluster

### 1. Clone and install

```bash
git clone https://github.com/ARAGALAGOVARDHANREDDY/library-management-system.git
cd library-management-system
pip install -r backend/requirements.txt
pip install streamlit pandas requests
```

### 2. Create the database

```sql
CREATE DATABASE library_db;
```

### 3. Configure the backend

Create `backend/.env`:

```env
DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=library_db
DB_SSL=false
SECRET_KEY=replace-with-a-long-random-string
```

Generate a strong secret key:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

### 4. Start the backend

```bash
cd backend
uvicorn main:app --reload
```

Tables are created automatically on first start. Open <http://127.0.0.1:8000/docs> to explore the API.

### 5. Create the first admin

```bash
cd backend
python create_admin.py
```

### 6. Start the frontend

Create `.streamlit/secrets.toml` in the project root:

```toml
API_BASE_URL = "http://127.0.0.1:8000"
```

Then run:

```bash
streamlit run frontend/app.py
```

---

## ☁️ Deployment

The project runs entirely on free tiers.

| Part | Service | Key settings |
|---|---|---|
| Database | **TiDB Cloud** (Starter, MySQL-compatible) | Port `4000`, TLS required, username carries a prefix such as `abc123.root` |
| Backend | **Render** Web Service | Root directory `backend`, build `pip install -r requirements.txt`, start `uvicorn main:app --host 0.0.0.0 --port $PORT` |
| Frontend | **Streamlit Community Cloud** | Main file `frontend/app.py`, secret `API_BASE_URL` set to the Render URL |

### Render environment variables

| Key | Example |
|---|---|
| `DB_HOST` | `gateway01.ap-southeast-1.prod.aws.tidbcloud.com` |
| `DB_PORT` | `4000` |
| `DB_USER` | `abc123.root` |
| `DB_PASSWORD` | your database password |
| `DB_NAME` | `library_db` |
| `DB_SSL` | `true` |
| `SECRET_KEY` | a long random string |

### Streamlit secret

```toml
API_BASE_URL = "https://your-backend.onrender.com"
```

After the first deploy, run `create_admin.py` once from your computer, using the same database settings, to create the admin account.

---

## 📖 Usage Guide

1. **Admin** logs in and creates librarian accounts under *Staff Accounts*.
2. **Librarian** adds books under *Books* and creates students under *Members*, each with a unique Member ID.
3. **Student** registers using the Member ID and email that the librarian entered, then logs in.
4. **Student** opens *Borrow Books* and borrows a title. Available copies drop by one.
5. **Student or staff** opens *Return Books* to return it. Available copies go back up.

---

## 🔌 API Overview

Interactive documentation is available at `/docs` on the backend.

| Group | Purpose |
|---|---|
| `/auth` | Register, login, current user, staff account creation |
| `/books` | Create, list, search, update and delete books |
| `/members` | Create, list, search, update and delete members |
| `/borrowings` | Borrow a book, list records, return a book |

Protected endpoints expect a `Bearer` token from the login endpoint. Tokens expire after 30 minutes by default (`ACCESS_TOKEN_EXPIRE_MINUTES`).

---

## 📦 Sample Data

A ready-made catalogue of **316 real textbooks and general-reading titles** (engineering, sciences, management and literature) can be loaded into the `books` table with a single SQL script. The table columns are:

```
id, title, author, category, total_copies, available_copies
```

---

## 🔒 Security

- Passwords are stored only as bcrypt hashes.
- Access is controlled with JWT tokens and role checks on every protected endpoint.
- `.env` and `.streamlit/secrets.toml` are excluded from version control, so never commit them.
- Use a long, random `SECRET_KEY` in production.
- Keep `bcrypt==4.0.1` pinned, because newer releases are incompatible with the Passlib version used here.

---

## 🛣️ Roadmap

- [ ] Due dates, overdue detection and fine calculation
- [ ] Borrowing limits per student and duplicate-borrow checks
- [ ] Email reminders for due and overdue books
- [ ] Book cover images and ISBN support
- [ ] CSV import and export from the admin panel

---

## 📄 License

Distributed under the terms of the [LICENSE](LICENSE) file.

---

## 👤 Author

**Aragala Govardhan Reddy**

[![GitHub](https://img.shields.io/badge/GitHub-ARAGALAGOVARDHANREDDY-181717?logo=github)](https://github.com/ARAGALAGOVARDHANREDDY)

<div align="center">

⭐ If you found this project useful, consider giving it a star.

</div>
