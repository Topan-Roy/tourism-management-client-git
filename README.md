# 🌍 Tourism Management System

A full-featured role-based tourism management web application built with **React**, **Firebase**, **Express**, and **MongoDB**. This system allows tourists to book packages, share stories, and interact with tour guides, while admins manage everything from one dashboard.

## 🚀 Live Link

> 🔗 [https://tourism-management-syste-e2926.web.app/]

---

## 📦 Features

### 👥 User Roles
- **Tourist** – View and book packages, write stories, manage bookings.
- **Tour Guide** – Manage assigned tours, share and manage stories.
- **Admin** – Manage users, tour guides, packages, applications, and stories.

### 🧳 Tourism Features
- Browse and book **tour packages** with image galleries.
- Meet **random guides** with profile links.
- Explore **tourist stories** with Facebook sharing.

### 📝 Booking System
- Book tours with a **date picker** and status flow: `pending → in-review → accepted/rejected`.
- Stripe integration for **secure payments**.
- View and manage **My Bookings** with Pay/Cancel options.

### 🧑‍💻 Admin Dashboard
- Dashboard with total payments, packages, guides, clients, stories.
- Manage users by role (search + filter).
- Manage candidate applications (accept/reject).

### 📖 Story System
- Add/Edit/Delete stories with multiple photos.
- MongoDB `$push` and `$pull` used for image management.
- React Share for Facebook sharing.

---

## 🛠️ Tech Stack

### 🔧 Frontend
- **React 19**
- **Vite**
- **Tailwind CSS + DaisyUI**
- **React Router v7**
- **React Hook Form**
- **Framer Motion**
- **Swiper**
- **Stripe.js + React Stripe**

### 🔥 Backend
- **Express.js**
- **MongoDB (tourismDB)**  
  Collections: `packages`, `guides`, `bookings`, `users`, `stories`, `applications`
- **Firebase Admin SDK**
- **JWT Auth**

### 🔐 Authentication
- Firebase Email/Password
- Google Sign-In
- Role-based route protection (Tourist / Guide / Admin)

---

## 📁 Project Structure (Frontend)

