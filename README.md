<div align="center">

# 🌐 BhashaShikho

### Real-time language exchange platform — connect, chat, and video call with native speakers around the world.

[![Live Demo](https://img.shields.io/badge/🚀_Live_Demo-bhashashikho.vercel.app-4f46e5?style=for-the-badge)](https://bhashashikho.vercel.app)
[![Backend API](https://img.shields.io/badge/⚙️_Backend_API-Render-059669?style=for-the-badge)](https://bhashashikho-backend.onrender.com)
[![Architecture](https://img.shields.io/badge/🏗️_Architecture-ARCHITECTURE.md-8b5cf6?style=for-the-badge)](./ARCHITECTURE.md)
[![API Docs](https://img.shields.io/badge/📘_API_Docs-API_DOCUMENTATION.md-f59e0b?style=for-the-badge)](./API_DOCUMENTATION.md)

![React](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Stream](https://img.shields.io/badge/Stream-005FFF?style=flat-square&logo=stream&logoColor=white)

</div>

> ℹ️ **Note:** The backend runs on Render's free tier and is kept awake via periodic uptime monitoring, so cold-start delays are minimized. In the rare case of a delay, the first request may take a few seconds longer while the server spins up.

---

## ✨ Highlights

| | |
|---|---|
| 🌐 | Real-time messaging with typing indicators & reactions |
| 📹 | 1-on-1 video calls with screen sharing |
| 🔐 | JWT authentication with `httpOnly` cookies & protected routes |
| 🌍 | Multi-theme UI built for a global language-exchange audience |
| 🧑‍🤝‍🧑 | Friend requests & recommendations based on language preferences |
| ⚡ | Modern stack: React + Express + MongoDB + TailwindCSS + TanStack Query |
| 🚨 | Centralized error handling across frontend & backend |
| 🎯 | Real-time chat & video powered by [Stream](https://getstream.io) |

---

## 🛠️ Tech Stack

<table>
<tr>
<td valign="top" width="50%">

### 🎨 Frontend
- ⚛️ **React** (Vite)
- 🎨 **TailwindCSS** + DaisyUI
- 🔄 **TanStack Query** (React Query)
- 🐻 **Zustand** — global state (theme)
- 🧭 **React Router**
- 💬 **Stream Chat & Video SDKs**

</td>
<td valign="top" width="50%">

### ⚙️ Backend
- 🟢 **Node.js** + Express
- 🍃 **MongoDB** + Mongoose
- 🔑 **JWT** for authentication
- 🔒 **bcryptjs** for password hashing
- 📡 **Stream** (Chat & Video API)

</td>
</tr>
</table>

---

## 📂 Project Structure

```
BhashaShikho/
├── 🖥️ backend/
│   ├── src/
│   │   ├── controllers/    # Route logic (auth, chat, user)
│   │   ├── middleware/     # Auth middleware (JWT verification)
│   │   ├── models/         # Mongoose schemas (User, FriendRequest)
│   │   ├── routes/         # Express route definitions
│   │   ├── lib/            # DB connection, Stream client setup
│   │   └── server.js       # App entry point
│   └── .env
│
└── 💻 frontend/
    ├── src/
    │   ├── components/     # Reusable UI (Navbar, Sidebar, etc.)
    │   ├── pages/           # Route-level pages (Home, Chat, Call, Profile...)
    │   ├── hooks/            # Custom React Query hooks
    │   ├── lib/               # Axios instance & API functions
    │   ├── store/             # Zustand stores (theme)
    │   └── constants/         # Static data (languages, themes)
    └── .env
```

---

## 🚀 Getting Started

### 📋 Prerequisites

- 🟢 [Node.js](https://nodejs.org/) v18 or higher
- 🍃 A [MongoDB Atlas](https://www.mongodb.com/atlas) account (or local MongoDB instance)
- 📡 A free [Stream](https://getstream.io/) account for Chat & Video API keys

---

### 1️⃣ Clone the repository

```bash
git clone https://github.com/<your-username>/BhashaShikho.git
cd BhashaShikho
```

### 2️⃣ Backend setup

```bash
cd backend
npm install
```

Create a `.env` file inside `backend/`:

```env
PORT=5001
NODE_ENV=development

MONGO_URI=your_mongodb_connection_string

JWT_SECRET_KEY=your_jwt_secret

STEAM_API_KEY=your_stream_api_key
STEAM_API_SECRET=your_stream_api_secret
```

> ⚠️ **Heads up:** the variable names above intentionally read `STEAM_API_KEY` (not a typo — matches what the codebase currently expects). If you rename them in code, keep `.env` and `stream.js` in sync.

Run the backend:

```bash
npm run dev
```

🟢 Server starts on `http://localhost:5001`

### 3️⃣ Frontend setup

```bash
cd frontend
npm install
```

Create a `.env` file inside `frontend/`:

```env
VITE_STREAM_API_KEY=your_stream_api_key
```

Run the frontend:

```bash
npm run dev
```

🟢 App available at `http://localhost:5173`

### 4️⃣ Get your Stream API keys

1. Sign up at [getstream.io](https://getstream.io/)
2. Create a new app in the Stream dashboard
3. Copy the **API Key** and **API Secret** into your backend `.env`
4. Copy the same **API Key** into your frontend `.env` as `VITE_STREAM_API_KEY`

---

## ☁️ Deployment

| Layer | Platform | URL |
|---|---|---|
| 🖼️ Frontend | [Vercel](https://vercel.com) | [bhashashikho.vercel.app](https://bhashashikho.vercel.app) |
| ⚙️ Backend | [Render](https://render.com) | [bhashashikho-backend.onrender.com](https://bhashashikho-backend.onrender.com) |
| 🍃 Database | [MongoDB Atlas](https://www.mongodb.com/atlas) | — |
| 📶 Uptime Monitoring | [UptimeRobot](https://uptimerobot.com) | Pings the backend every 5 minutes to reduce cold-start delays |

> 🔐 Environment variables for both services are configured directly in the Render and Vercel dashboards — never committed to the repo. See `.env.example` files for the required keys.

---

## 🎯 Features Overview

| Feature | Description |
|---|---|
| 🔑 Sign Up / Login | Email & password auth with JWT stored in HTTP-only cookies |
| 🧾 Onboarding | New users set up their profile (bio, native/learning language, location, avatar) |
| 👤 Profile | View and edit your profile anytime without redoing onboarding |
| 🤝 Friend Recommendations | See other onboarded users matching your language-learning needs |
| 📩 Friend Requests | Send, receive, and accept friend requests |
| 💬 Real-time Chat | 1-on-1 messaging powered by Stream Chat |
| 📹 Video Calls | Start a video call directly from a chat, share a join link |
| 🎨 Theming | 30+ color themes, persisted via Zustand |

---

## 📜 Available Scripts

**Backend** (`backend/package.json`)
```bash
npm run dev     # Start server with nodemon (auto-restart on changes)
```

**Frontend** (`frontend/package.json`)
```bash
npm run dev      # Start Vite dev server
npm run build    # Production build (outputs to /dist)
npm run preview  # Preview the production build locally
```

---

## 🔮 Future Enhancements

Planned improvements to make the platform more complete and production-ready:

- 👥 **Group Video Calls** — extend beyond 1-on-1 calls to support multiple participants in a single call room
- 🔔 **Real-time Notifications** — add Socket.io or Stream's real-time events so friend requests and messages appear instantly, without a refetch
- 🔍 **Message Search & Chat History Export** — allow users to search past conversations
- ✅ **Read Receipts & Online Status** — show when a message has been seen, and live online/offline indicators for friends
- 📲 **Push Notifications** — browser/mobile push for new messages and friend requests
- 📈 **Language Proficiency Levels** — let users specify skill level (beginner/intermediate/fluent), improving match quality
- 🧠 **Advanced Matching Algorithm** — recommend users based on shared interests, timezone overlap, or mutual connections
- 🚫 **Block & Report Users** — safety features for a public-facing platform
- ✉️ **Email Verification & Password Reset** — currently missing from the auth flow
- 🛡️ **Rate Limiting & Input Sanitization** — harden API routes against abuse and injection attacks
- 🧪 **Unit & Integration Tests** — add coverage (Jest/Vitest + Supertest) for both frontend and backend
- 📱 **Mobile App** — React Native version for iOS/Android
- ♿ **Accessibility Improvements** — better screen-reader support (alt text, ARIA labels)
- 🧑‍💼 **Admin Dashboard** — moderate users, view analytics, manage reported content

---

<div align="center">

## 📄 License

This is a personal project. All rights reserved — not licensed for reuse or redistribution.

<br/>

**Made with ❤️ for language learners everywhere**

</div>