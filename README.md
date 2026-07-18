# 🔔 Notifications API

A scalable and secure notification management API built with **Node.js**, **Express.js**, and **MongoDB**. The API enables applications to create, manage, and deliver real-time notifications while tracking read/unread status for users.

## 🚀 Features

- 🔔 Create Notifications
- 📬 Retrieve User Notifications
- ✅ Mark Notifications as Read
- 📌 Mark All Notifications as Read
- 🗑️ Delete Notifications
- 🔍 Filter Notifications
- 📊 Notification Status Tracking
- 🔒 JWT Authentication
- 🛡️ Protected Routes
- ⚡ RESTful API Architecture
- ✅ Input Validation & Error Handling

---

# 🛠️ Tech Stack

### Backend

- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT Authentication
- bcrypt.js

### Tools

- Postman
- Git
- GitHub
- VS Code

---

# 📂 Project Structure

```
notifications-api/
│
├── config/
├── controllers/
├── middleware/
├── models/
├── routes/
├── utils/
├── .env
├── server.js
└── package.json
```

---

# ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/yourusername/notifications-api.git
```

Install dependencies

```bash
npm install
```

Run the development server

```bash
npm run dev
```

---

# 🔑 Environment Variables

Create a `.env` file.

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

---

# 📡 API Endpoints

## Authentication

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/auth/register | Register User |
| POST | /api/auth/login | Login User |

## Notifications

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/notifications | Get All Notifications |
| POST | /api/notifications | Create Notification |
| PUT | /api/notifications/:id/read | Mark Notification as Read |
| PUT | /api/notifications/read-all | Mark All as Read |
| DELETE | /api/notifications/:id | Delete Notification |

---

# 🔒 Security

- JWT Authentication
- Protected Routes
- Password Hashing
- Environment Variables
- Input Validation
- Centralized Error Handling

---

# 🌟 Future Improvements

- 📧 Email Notifications
- 📱 Push Notifications
- 🔔 WebSocket / Socket.IO Support
- Notification Preferences
- Scheduled Notifications
- Pagination
- Search & Filtering
- Admin Notification Panel

---

# 🤝 Contributing

Contributions are welcome! Feel free to fork the repository and submit a pull request.

---

# 📬 Contact

**Helya Saeed**

💼 LinkedIn: https://linkedin.com/in/your-linkedin

💻 GitHub: https://github.com/yourusername

🌐 Portfolio: https://yourportfolio.com

---

# ⭐ Support

If you found this project helpful, please consider giving it a **⭐ Star**.
