# 🚖 UCAB - MERN Stack Cab Booking System

UCAB is a full-stack Cab Booking Web Application developed using the **MERN Stack (MongoDB, Express.js, React.js, and Node.js)**. The application provides a secure and user-friendly platform where users can register, log in, browse available cars, and book rides, while administrators can efficiently manage users, cars, and bookings through a dedicated dashboard.

---

# 🎯 Project Objective

The objective of UCAB is to digitize the traditional cab booking process by providing a secure, responsive, and easy-to-use web application. The system improves booking efficiency for users while offering administrators complete control over vehicle management, user management, and ride bookings.

---

# 🎥 Demo Video

https://drive.google.com/file/d/1rF2GcsJU5PAFi9-Vz8lJIi7RqqhtW83_/

---

# 📄 Project Documentation (Phase Wise Templates)

https://drive.google.com/drive/folders/1kqChWvT-y5iZ3QBPj5Hq8407ekGWgjpe

---

# 🚀 Features

## 👤 User Module

- User Registration
- User Login
- Secure JWT Authentication
- View Available Cars
- Book a Cab
- View Booking History
- Responsive User Interface

## 👨‍💼 Admin Module

- Admin Registration
- Admin Login
- Dashboard with Statistics
- Dashboard Charts
- Add New Cars
- Edit Car Details
- Delete Cars
- Upload Car Images
- View Registered Users
- View All Bookings

---

# 🛠 Technology Stack

## Frontend

- React.js
- React Router DOM
- Bootstrap
- Axios
- Recharts

## Backend

- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT Authentication
- Bcrypt
- Multer

## Database

- MongoDB Atlas

---

# 🏗 System Architecture

```
React.js Frontend
        │
        ▼
 REST API (Axios)
        │
        ▼
Express.js + Node.js
        │
        ▼
MongoDB Atlas
```

---

# 🔒 Security Features

- JWT Authentication
- Password Encryption using Bcrypt
- Protected API Routes
- Role-Based Access Control

---

# 📋 CRUD Operations

### User

- Create Account
- Login
- View Cars
- Book Ride
- View Booking History

### Admin

- Add Cars
- Update Car Details
- Delete Cars
- Manage Users
- View All Bookings

---

# 📂 Project Structure

```
UCAB-MERN/
│
├── client/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── server/
│   ├── src/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── config/
│   │   └── server.js
│   │
│   ├── uploads/
│   └── package.json
│
├── screenshots/
├── video-demo/
├── Phase Wise Templates/
└── README.md
```

---

# 📸 Screenshots

## Landing Page

![Landing Page](UCAB-MERN/Screenshoots/Landing.png)

## User Login

![User Login](screenshots/User_Login.png)

## User Dashboard

![User Dashboard](screenshots/User_Home.png)

## Available Cars

![Available Cars](screenshots/User_Cabs.png)

## Book Ride

![Book Ride](screenshots/User_BookRide.png)

## My Bookings

![My Bookings](screenshots/User_MyBookings.png)

## Admin Dashboard

![Admin Dashboard](screenshots/Admin_Dashboard.png)

## Manage Cars

![Manage Cars](screenshots/Admin_ManageCars.png)

## Users

![Users](screenshots/Users.png)

## Bookings

![Bookings](screenshots/Admin_Bookings.png)

---

# ⚙ Installation Guide

## Clone Repository

```bash
git clone https://github.com/aakash9032/UCAB-MERN.git
```

## Install Client

```bash
cd client
npm install
npm run dev
```

## Install Server

```bash
cd server
npm install
node src/server.js
```

---

# 🔐 Environment Variables

Create a `.env` file inside the **server** folder.

```env
PORT=5000
MONGO_URI=YOUR_MONGODB_CONNECTION_STRING
JWT_SECRET=YOUR_SECRET_KEY
```

---

# 📦 API Modules

- Authentication APIs
- User APIs
- Admin APIs
- Car Management APIs
- Booking APIs
- Image Upload APIs

---

# 🌟 Future Enhancements

- Online Payment Gateway
- Live Driver Tracking
- Google Maps Integration
- Driver Ratings & Reviews
- Email Notifications
- Ride Fare Estimation
- Mobile Application

---

# 📄 Documentation Included

This repository contains:

- Source Code
- Project Screenshots
- Demo Video
- Phase Wise Templates
- README Documentation

---

# 👨‍💻 Author

**Aakash**

B.Tech – Computer Science Engineering

---

# ⭐ Support

If you found this project helpful, please consider giving this repository a ⭐ on GitHub.
