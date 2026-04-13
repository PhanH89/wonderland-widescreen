# 🎬 Wonderland Widescreen

A full-stack movie web application built with **Node.js**, **Express**, **MongoDB**, and **Passport.js** — based on Session 11 & 12 of the *Server-side Development with Node.js* (Aptech) ebook.

---

## 📁 Project Structure

```
wonderland-widescreen/
├── movie-list.js           ← Main server entry point
├── package.json
├── .env.example
├── .gitignore
├── Templates/              ← HTML front-end files
│   ├── wonderland.html         Home page (choose Admin/Guest login)
│   ├── movie-list.html         Admin dashboard
│   ├── add-movie-form.html     Add new movie
│   ├── book-seats-form.html    Book seats
│   ├── delete-movie-form.html  Delete a movie
│   └── update-seats-form.html  Update available seats
└── views/                  ← EJS login pages
    ├── admin-login.ejs
    └── login.ejs
```

---

## ⚙️ Setup & Installation

### 1. Install dependencies
```bash
npm install
```

### 2. Configure MongoDB

**Option A – Local MongoDB (default):**
Make sure MongoDB is running locally. The app connects to:
```
mongodb://127.0.0.1:27017/Movie
```

**Option B – MongoDB Atlas:**
Copy `.env.example` to `.env` and update your connection string:
```bash
cp .env.example .env
```
Then edit `MONGODB_URI` in `.env` with your Atlas connection string.

### 3. Create the MongoDB Collection

In MongoDB Compass or Atlas, create:
- **Database:** `Movie`
- **Collection:** `MovieCollection`

Insert a sample document to test:
```json
{
  "Movie name": "Avengers",
  "Screen no": "1",
  "Show time": "7:00 PM",
  "Available Seats": 100,
  "Actors": "Robert Downey Jr., Chris Evans",
  "Description": "A team of superheroes saves the world.",
  "Category": "Action"
}
```

### 4. Run the application
```bash
npm start
```

Visit: **http://localhost:3000**

---

## 👤 Login Credentials

| Role  | Username | Password |
|-------|----------|----------|
| Admin | `Admin`  | `12345`  |
| Guest | `abc`    | `123`    |
| Guest | `user1`  | `user`   |

---

## 🚀 Features

| Feature         | Admin | Guest |
|-----------------|:-----:|:-----:|
| View movies     | ✅    | ✅    |
| Book seats      | ✅    | ✅    |
| Add movie       | ✅    | ❌    |
| Delete movie    | ✅    | ❌    |
| Update seats    | ✅    | ❌    |

---

## 🛠️ Tech Stack

- **Backend:** Node.js, Express.js
- **Database:** MongoDB (via native MongoDB driver)
- **Authentication:** Passport.js (passport-local strategy)
- **Session:** express-session
- **Templating:** EJS (for login pages)
- **Frontend:** HTML, CSS, Vanilla JavaScript (Fetch API)

---

## 🌐 Deploy to Render

### Option A - Fastest way with `render.yaml`

1. Push this project to a GitHub repository
2. Make sure your MongoDB Atlas database is accessible from Render
3. In Render, click **New +** → **Blueprint**
4. Connect your GitHub repo
5. Render will detect `render.yaml`
6. Set secret value for `MONGODB_URI`
7. Click **Apply**

Render config included in this repo:

- Build Command: `npm install`
- Start Command: `npm start`
- Node version: `18.20.8`
- Required env vars: `MONGODB_URI`, `SESSION_SECRET`
- Optional env var: `MONGODB_DB_NAME=Movie`

### Option B - Create Web Service manually

1. Push this project to a GitHub repository
2. Go to [render.com](https://render.com) and create a **New Web Service**
3. Connect your GitHub repo
4. Use:
   - **Language:** `Node`
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
5. Add environment variables:
   - `MONGODB_URI` = your MongoDB Atlas connection string
   - `MONGODB_DB_NAME` = `Movie`
   - `SESSION_SECRET` = any long random string
6. Click **Deploy**

---

## 📚 Reference

Based on *Server-side Development with NodeJS* — Aptech Limited  
Session 11: Node.js in Action (Application Development) – I  
Session 12: Node.js in Action (Application Development) – II
