#  MERN To-Do App ⏰

A modern full-stack To-Do application built using the MERN stack with task scheduling, CRUD operations, and a beautiful UI with dark mode support.

---

##  Features

*  Add tasks with **time range (Start → End)**
*  Automatic **AM / PM time formatting**
*  View all tasks dynamically
*  Edit existing tasks
*  Delete tasks
*  Dark Mode Toggle
*  Colorful animated UI (Glassmorphism design)
*  Data stored in MongoDB

---

## 🛠️ Tech Stack

### Frontend

* React.js
* HTML5
* CSS3 (Custom Styling + Animations)

### Backend

* Node.js
* Express.js

### Database

* MongoDB

---

## 📂 Project Structure

```id="b6rzl8"
mern-todo-app/
│
├── backend/
│   ├── server.js
│   └── models/
│
├── frontend/
│   ├── src/
│   │   ├── App.js
│   │   ├── App.css
│   └── public/
│
└── README.md
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository

```id="x9q3nm"
git clone https://github.com/ravi1683/mern-todo-app2.git
cd mern-todo-app2
```

---

### 2️⃣ Run Backend

```id="8c2x0m"
cd backend
npm install
node server.js
```

Server runs at:

```id="4n6v6n"
http://localhost:5000
```

---

### 3️⃣ Run Frontend

```id="yb94i4"
cd frontend
npm install
npm start
```

App runs at:

```id="d1gk3l"
http://localhost:3000
```

---

## 🔗 API Endpoints

| Method | Endpoint       | Description   |
| ------ | -------------- | ------------- |
| GET    | /api/tasks     | Get all tasks |
| POST   | /api/tasks     | Add new task  |
| PUT    | /api/tasks/:id | Update task   |
| DELETE | /api/tasks/:id | Delete task   |


---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub!
