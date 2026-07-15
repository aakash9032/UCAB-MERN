# 🚖 UCAB - MERN Stack Cab Booking System

A full-stack Cab Booking Web Application developed using the MERN Stack (MongoDB, Express.js, React.js, Node.js). The application allows users to register, log in, browse available cars, book rides, and manage bookings, while administrators can manage users, cars, and bookings through a dedicated dashboard.

---

## 🚀 Features

### 👤 User Module

- User Registration & Login
- Secure JWT Authentication
- View Available Cars
- Book a Cab
- View My Bookings
- Responsive User Dashboard

### 👨‍💼 Admin Module

- Admin Registration & Login
- Dashboard with Statistics
- Dashboard Charts
- Add New Cars
- Edit Car Details
- Delete Cars
- View Registered Users
- View All Bookings
- Upload Car Images

---

## 🛠 Tech Stack

### Frontend
- React.js
- React Router DOM
- Bootstrap
- Axios
- Recharts

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT Authentication
- Bcrypt
- Multer

### Database
- MongoDB Atlas

---

## 📂 Project Structure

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
└── README.md
```

---

## 📸 Screenshots

### Landing Page

![Landing Page](screenshots/landing.png)

### User Login

![User Login](screenshots/User_Login.png)

### User Dashboard

![User Dashboard](screenshots/User_Home.png)

### Available Cars

![Available Cars](screenshots/User_Cabs.png)

### My Bookings

![My Cars](screenshots/User_MyBookings.png)

### Admin Dashboard

![Admin Dashboard](screenshots/Admin_Dashboard.png)

### Manage Cars

![Manage Cars](screenshots/Admin_ManageCars.png)

### Users

![Users](screenshots/Users.png)

### Bookings

![Bookins](screenshots/Admin_Bookings.png)

---

## ⚙ Installation

### Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/UCAB-MERN.git
```

### Install Client

```bash
cd client
npm install
npm run dev
```

### Install Server

```bash
cd server
npm install
node src/server.js
```

---

## 🔐 Environment Variables

Create a `.env` file inside the `server` folder.

```env
MONGO_URI=Your_MongoDB_Connection_String
JWT_SECRET=Your_JWT_Secret
```

---

## 🌟 Future Enhancements

- Online Payments
- Live Driver Tracking
- Google Maps Integration
- Ride History Analytics
- Driver Ratings & Reviews
- Email Notifications
- Mobile App

---

## 👨‍💻 Author

**Aakash**

B.Tech – Computer Science Engineering

---

## ⭐ If you like this project

Give this repository a ⭐ on GitHub.