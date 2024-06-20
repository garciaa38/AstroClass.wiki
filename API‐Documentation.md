# 📋 Route Planning

## 🌍 Base URL
All routes begin with: `/api/...`

---

## Classes

### 🔍 View All Classes
- **GET** `/classes`

### ➕ Create New Class
- **POST** `/classes`

### 📝 Update Class
- **PUT** `/classes/{id}`

### 🗑️ Delete Class
- **DELETE** `/classes/{id}`

---

## Message Board Posts

### 🔍 View Message Board in a Class
- **GET** `/classes/{class_id}/board`

### ➕ Create New Post in a Message Board
- **POST** `/classes/{class_id}/board`

### 📝 Update Post
- **PUT** `/posts/{post_id}`

### 🗑️ Delete Post
- **DELETE** `/posts/{post_id}`

---
