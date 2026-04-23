# Snappy – Real-Time Chat Application

> A production-grade real-time messaging platform built with the MERN stack, leveraging WebSocket technology for seamless peer-to-peer communication.

![Login](./images/snappy_login.png)
![Chat Interface](./images/snappy.png)

---

## 🚀 Overview

Snappy is a full-stack real-time chat application demonstrating modern web architecture patterns. Built with React, Node.js, Express, and MongoDB, it implements bidirectional communication via Socket.io, user authentication with JWT, and containerized deployment with Docker. The application is designed for low-latency messaging in production environments.

---

## ✨ Features

- **Real-Time Messaging** – Instant message delivery using Socket.io WebSocket connections with automatic reconnection handling
- **User Authentication** – Secure JWT-based authentication with password hashing and session management
- **Contact Management** – Browse and manage user contacts with online/offline status indicators
- **Avatar Customization** – Set personalized avatars from an avatar API, persisted in MongoDB
- **Responsive UI** – Mobile-friendly React frontend with CSS Grid/Flexbox layouts
- **Docker Deployment** – Production-ready containerization with Docker Compose for easy orchestration
- **Scalable Architecture** – Modular backend controllers and RESTful API design for extensibility

---

## 🛠️ Tech Stack

### Frontend

- **React** – Component-based UI library with hooks
- **CSS3** – Modern styling with flexbox and grid
- **Socket.io Client** – WebSocket client library for real-time updates

### Backend

- **Node.js + Express** – Lightweight, event-driven runtime with HTTP server framework
- **Socket.io** – Bidirectional event-based communication layer
- **MongoDB** – NoSQL database for scalable document storage
- **JWT** – Stateless authentication mechanism

### DevOps

- **Docker** – Container orchestration for consistent environments
- **Docker Compose** – Multi-container application definition and lifecycle management

---

## 📐 Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                    Client (React)                        │
│          • Authentication • Message UI • Avatar          │
└────────────┬────────────────────────────────────┬────────┘
             │                                    │
             │ HTTP + WebSocket                   │
             │ (Socket.io)                        │
             ▼                                    ▼
┌────────────────────────────┐    ┌──────────────────────┐
│  Express Server (Node.js)  │    │    Socket.io        │
│  • Auth Routes             │    │    • Real-time      │
│  • Message Routes          │    │      Events         │
│  • User Routes             │    │    • Broadcasting   │
└────────────┬───────────────┘    └──────────────────────┘
             │
             │ TCP Connection
             ▼
        ┌──────────────┐
        │  MongoDB     │
        │  • Users     │
        │  • Messages  │
        └──────────────┘
```

**Communication Flow:**

1. Client authenticates via JWT token
2. WebSocket connection established with Socket.io handshake
3. Messages transmitted bidirectionally in real-time
4. Offline messages retrievable from MongoDB on reconnection

---

## 📋 Prerequisites

- **Node.js** v14+ ([Download](https://nodejs.org/))
- **MongoDB** v4.4+ ([Community Edition](https://www.mongodb.com/docs/manual/installation/))
- **Docker** & **Docker Compose** (optional, for containerized deployment)

---

## 🚀 Quick Start

### Option 1: Local Development

Clone and configure:

```bash
git clone https://github.com/koolkishan/chat-app-react-nodejs
cd chat-app-react-nodejs
```

Configure environment variables:

```bash
# Frontend
cp public/.env.example public/.env

# Backend
cp server/.env.example server/.env
```

Install dependencies and start:

```bash
# Terminal 1 - Backend
cd server
npm install
npm start

# Terminal 2 - Frontend
cd public
npm install
npm start
```

Open http://localhost:3000 in your browser.

### Option 2: Docker Deployment

```bash
docker compose build
docker compose up
```

Access the application at http://localhost:3000

---

## 📂 Project Structure

```
.
├── public/                    # React Frontend
│   ├── src/
│   │   ├── components/        # Reusable UI components
│   │   ├── pages/             # Page-level components (Login, Register, Chat)
│   │   ├── utils/             # API route constants
│   │   └── App.js
│   └── package.json
│
├── server/                    # Node.js Backend
│   ├── controllers/           # Business logic (userController, messageController)
│   ├── models/                # Mongoose schemas (User, Message)
│   ├── routes/                # API endpoints (auth, messages)
│   ├── index.js               # Express server & Socket.io setup
│   └── package.json
│
└── docker-compose.yml         # Container orchestration
```

---

## 🔐 Environment Configuration

Create `.env` files with the following variables:

**Backend (`server/.env`):**

```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/snappy
JWT_SECRET=your_jwt_secret_key
```

**Frontend (`public/.env`):**

```env
REACT_APP_API_BASE_URL=http://localhost:5000
```

---

## 🎯 Future Improvements

- **Message Encryption** – End-to-end encryption for privacy-sensitive deployments
- **Typing Indicators & Read Receipts** – Enhanced UX with real-time presence signals
- **Group Messaging** – Support for multi-user conversations with room management
- **Message Search & History** – Full-text search capabilities with MongoDB text indexes

---

## 📝 License

This project is open source. See LICENSE file for details.

---

## 📧 Contact & Support

For questions, issues, or contributions, please open an issue on GitHub or reach out via email.

---

**Built with ❤️ for developers who value real-time communication**
