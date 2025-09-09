# 🔐 Login & Signup System (React + Supabase)

A modern **authentication system** built with **React + Vite + Supabase**.  
This project includes a secure **Login, Signup, and Dashboard** page with authentication flow using Supabase Auth.  

---

## 🚀 Features

- ✅ User **Signup** with email & password  
- ✅ User **Login** with email & password  
- ✅ **Google Authentication** using Supabase OAuth  
- ✅ Protected routes (only logged-in users can access dashboard)  
- ✅ **Logout** functionality with session handling  
- ✅ Reusable `Button.jsx` component with multiple styles  
- ✅ Professional UI (React + Tailwind CSS)  

---

## 🛠️ Tech Stack

- **Frontend:** React, Vite, Tailwind CSS  
- **Backend/Auth:** Supabase Auth (Email + Google OAuth)  
- **Routing:** React Router v6  
- **State Management:** React Context API  

---

## 📂 Project Structure

signup-login/
│-- src/
│ │-- auth/
│ │ └── AuthContext.jsx
│ │
│ │-- components/
│ │ └── Button.jsx
│ │ ├── input.jsx
│ │ ├── GoogleButton.jsx
│ │-- pages/
│ │ ├── LoginForm.jsx
│ │ ├── SignUpForm.jsx
│ │ └── Dashboard.jsx
│ │
│ ├── App.jsx
│ └── main.jsx
│
│-- .gitignore
│-- package.json
│-- vite.config.js
│-- README.md
