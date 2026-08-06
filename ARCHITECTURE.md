# BhashaShikho — Architecture

This document describes the system architecture of BhashaShikho, a MERN-stack language exchange platform where users connect, chat, and video call with language partners.

- **Live app:** https://bhashashikho.vercel.app
- **Backend API:** https://bhashashikho-backend.onrender.com
- **Repo:** aasthabajpai010/BhashaShikho

---

## 1. High-Level Overview

BhashaShikho follows a classic MERN architecture with a decoupled frontend and backend, plus a third-party service (Stream) handling real-time chat and video.

```mermaid
graph TD
    subgraph Client["Browser"]
        FE[React SPA<br/>Vite + TailwindCSS/DaisyUI]
    end

    subgraph Vercel["Vercel"]
        FE
    end

    subgraph Render["Render"]
        BE[Express API Server]
    end

    subgraph Atlas["MongoDB Atlas"]
        DB[(MongoDB)]
    end

    subgraph StreamCloud["Stream (getstream.io)"]
        StreamChat[Stream Chat API]
        StreamVideo[Stream Video API]
    end

    UptimeRobot[UptimeRobot<br/>pings every 5 min] -->|keep-alive| BE

    FE -->|REST calls, credentials: include<br/>JWT cookie| BE
    BE -->|Mongoose ODM| DB
    BE -->|generates tokens,<br/>upserts users| StreamChat
    FE -->|connects directly with token<br/>from backend| StreamChat
    FE -->|connects directly with token<br/>from backend| StreamVideo

    style FE fill:#4f46e5,color:#fff
    style BE fill:#059669,color:#fff
    style DB fill:#d97706,color:#fff
    style StreamChat fill:#db2777,color:#fff
    style StreamVideo fill:#db2777,color:#fff
```

**Key architectural decision:** the backend only *brokers* Stream access — it upserts Stream users and mints Stream tokens. Actual chat/video traffic (messages, WebSocket connections, video streams) flows directly between the browser and Stream's infrastructure, not through the Express server. This keeps the backend lightweight and avoids proxying real-time traffic.

---

## 2. Tech Stack

| Layer | Technology |
|---|---|
| Frontend framework | React 19 (Vite) |
| Styling | TailwindCSS + DaisyUI (32 selectable themes) |
| Client state (server) | TanStack Query (React Query) |
| Client state (UI/global) | Zustand (theme persisted to localStorage) |
| Routing | React Router v7 |
| Real-time chat | Stream Chat SDK (`stream-chat`, `stream-chat-react`) |
| Real-time video | Stream Video SDK (`@stream-io/video-react-sdk`) |
| Backend framework | Node.js + Express |
| Database | MongoDB (Atlas) via Mongoose |
| Auth | JWT, stored in an `httpOnly` cookie |
| Password hashing | bcryptjs |
| Hosting (frontend) | Vercel |
| Hosting (backend) | Render (free tier) |
| Uptime monitoring | UptimeRobot (5-min pings to avoid cold starts) |

---

## 3. Backend Architecture

### 3.1 Layered structure

```
backend/src/
├── models/         # Mongoose schemas — data layer
├── controllers/     # Business logic — one function per endpoint
├── routes/           # Express routers — map HTTP verb+path to controller
├── middleware/       # Cross-cutting concerns (auth)
├── lib/               # Infrastructure glue (DB connection, Stream client)
└── server.js          # App wiring, middleware registration, startup
```

This is a standard **routes → controllers → models** layering:
- **Routes** define the URL surface and attach middleware (e.g. `protectRoute`).
- **Controllers** contain the actual logic, talk to Mongoose models, and shape responses.
- **Models** define schema, validation, and instance methods (e.g. password hashing/matching on `User`).

### 3.2 Data model

```mermaid
erDiagram
    USER {
        ObjectId _id
        string fullName
        string email
        string password
        string bio
        string profilePic
        string nativeLanguage
        string learningLanguage
        string location
        boolean isOnboarded
        ObjectId[] friends
    }

    FRIEND_REQUEST {
        ObjectId _id
        ObjectId sender
        ObjectId recipient
        string status
    }

    USER ||--o{ FRIEND_REQUEST : "sends (sender)"
    USER ||--o{ FRIEND_REQUEST : "receives (recipient)"
    USER }o--o{ USER : "friends (self-ref array)"
```

- `User.friends` is a **denormalized array** of accepted friend IDs — chosen for fast reads (friend list, recommendation exclusion) at the cost of needing to update both users' arrays on accept.
- `FriendRequest` tracks the request lifecycle (`pending` → `accepted`); there's no `rejected` state currently — a request is simply left pending or accepted.

### 3.3 Authentication flow

```mermaid
sequenceDiagram
    participant B as Browser
    participant E as Express API
    participant M as MongoDB
    participant S as Stream

    B->>E: POST /auth/signup {email, password, fullName}
    E->>E: validate + bcrypt hash password
    E->>M: create User (random DiceBear avatar)
    E->>S: upsertStreamUser(id, name, image)
    E->>E: sign JWT (7d expiry)
    E-->>B: Set-Cookie: jwt=... (httpOnly, sameSite=strict)
    E-->>B: 201 {user}

    Note over B,E: Subsequent requests
    B->>E: any /api/* request (cookie sent automatically)
    E->>E: protectRoute middleware: verify JWT, load User
    E-->>B: proceed to controller
```

- JWT is **never exposed to JS** — it lives in an `httpOnly` cookie, mitigating XSS token theft.
- `protectRoute` middleware (`backend/src/middleware/auth.middleware.js`) is the single gatekeeper: verifies the token, loads the user (minus password), and attaches it to `req.user`.
- All `/api/users/*` routes apply `protectRoute` once at the router level (`router.use(protectRoute)`), rather than per-route.

### 3.4 API surface

| Group | Routes |
|---|---|
| Auth | `POST /auth/signup`, `POST /auth/login`, `POST /auth/logout`, `POST /auth/onboarding`, `GET /auth/me` |
| Users | `GET /users` (recommendations), `GET /users/friends`, `POST /users/friend-request/:id`, `PUT /users/friend-request/:id/accept`, `GET /users/friend-requests`, `GET /users/outgoing-friend-requests` |
| Chat | `GET /chat/token` (mints a Stream token for the logged-in user) |

(Full request/response shapes are in `API_DOCUMENTATION.md`.)

### 3.5 Server bootstrap

`server.js` connects to MongoDB **before** starting the HTTP listener (`await connectDB()` then `app.listen`), so the server never accepts traffic against a broken DB connection. In production, Express also serves the built frontend (`frontend/dist`) as static files with a catch-all route — a single deployable artifact if not split across Vercel/Render.

CORS is locked to an explicit allow-list (`allowedOrigins`) that switches based on `NODE_ENV`, with `credentials: true` required so the JWT cookie is included cross-origin.

---

## 4. Frontend Architecture

### 4.1 Structure

```
frontend/src/
├── pages/          # Route-level views (Home, Chat, Call, Profile, Friends, Onboarding, Auth)
├── components/      # Reusable UI (Navbar, Sidebar, MobileNav, FriendCard, ChatLoader, etc.)
├── hooks/             # Custom React Query hooks (useAuthUser, useLogin, useSignUp, useLogout)
├── lib/                # axios instance + typed API call functions
├── store/               # Zustand store (theme)
└── constants/            # Static data (LANGUAGES, THEMES, LANGUAGE_TO_FLAG)
```

### 4.2 Rendering / auth-gating flow

`App.jsx` is the routing root. Every protected route follows the same guard pattern:

```mermaid
flowchart TD
    Start([Route requested]) --> Loading{isLoading?}
    Loading -->|yes| PageLoader[Show PageLoader]
    Loading -->|no| Auth{isAuthenticated?}
    Auth -->|no| Login[Redirect → /login]
    Auth -->|yes| Onboarded{isOnboarded?}
    Onboarded -->|no| Onboard[Redirect → /onboarding]
    Onboarded -->|yes| Render[Render page inside Layout]
```

- `useAuthUser` (TanStack Query, `staleTime: 5min`, `refetchOnWindowFocus: false`) is the single source of truth for auth state across the app — every route reads from this same cached query rather than re-fetching.
- `isAuthenticated` and `isOnboarded` are derived, not stored separately, avoiding state-sync bugs.

### 4.3 Data-fetching pattern

All server communication goes through `lib/api.js` (thin async wrappers around a shared `axiosInstance`) and is consumed via **TanStack Query** hooks in pages/components:

- Reads: `useQuery` (`friends`, `users`, `outgoingFriendReqs`, `friendRequests`, `authUser`, `streamToken`)
- Writes: `useMutation`, followed by `queryClient.invalidateQueries(...)` to refetch affected reads (e.g. accepting a friend request invalidates both `friendRequests` and `friends`).

This means there's no manual client-side cache bookkeeping — mutations declare which queries they invalidate, and React Query handles refetching.

`axiosInstance` (`lib/axios.js`) points at `localhost:5001/api` in dev and the Render backend URL in production, switching on `import.meta.env.MODE`, and always sends `withCredentials: true` so the auth cookie travels with each request.

### 4.4 Real-time chat & video

```mermaid
sequenceDiagram
    participant B as Browser (ChatPage/CallPage)
    participant E as Express (/chat/token)
    participant S as Stream

    B->>E: GET /chat/token (JWT cookie)
    E->>E: generateStreamToken(userId)
    E-->>B: {token}
    B->>S: StreamChat.getInstance(apiKey).connectUser(user, token)
    B->>S: client.channel("messaging", channelId).watch()
    Note over B,S: Deterministic channelId = sorted([myId, theirId]).join("-")<br/>ensures both users land in the same channel
    S-->>B: real-time messages via WebSocket
```

- The Stream API **key** is public (shipped to the frontend as `VITE_STREAM_API_KEY`); the Stream API **secret** never leaves the backend — it's only used server-side to sign tokens.
- Video calls reuse the same token endpoint; `CallPage` joins a Stream Video `call` keyed by the chat channel ID, so a "start video call" message links directly to a callable room.

### 4.5 Layout composition

`Layout.jsx` composes `Sidebar` (desktop, `lg:` breakpoint) + `Navbar` + `MobileNav` (mobile bottom nav, hidden on `lg:`) around page content, toggled per-route via a `showSidebar` prop — e.g. `ChatPage` renders without the sidebar for a focused full-height chat view.

---

## 5. Deployment Architecture

```mermaid
graph LR
    Dev[Developer] -->|git push| GH[GitHub Repo]
    GH -->|auto-deploy| Vercel[Vercel<br/>frontend/dist]
    GH -->|auto-deploy| Render[Render<br/>backend Node service]
    Render -->|MONGO_URI| Atlas[(MongoDB Atlas)]
    Vercel -.->|env: VITE_STREAM_API_KEY| Vercel
    Render -.->|env: JWT_SECRET_KEY, MONGO_URI, STEAM_API_KEY/SECRET| Render
    UptimeRobot[UptimeRobot] -->|ping /5min| Render
    User[End User] -->|HTTPS| Vercel
    User -->|HTTPS/WSS| Render
    User -->|HTTPS/WSS direct| StreamCDN[Stream Infra]
```

- **Frontend** and **backend** are deployed independently (Vercel + Render), communicating over HTTPS with CORS + cookie-based auth — not a monorepo single-deploy in production, even though `server.js` *can* serve the built frontend if needed.
- **Cold starts:** Render's free tier spins down on inactivity. UptimeRobot pings the backend every 5 minutes to keep it warm and minimize first-request latency for real users.
- **Environment variables** are configured directly in the Vercel/Render dashboards, never committed — `.env.example` files document required keys for local setup.

---

## 6. Notable Design Decisions & Trade-offs

| Decision | Rationale / Trade-off |
|---|---|
| `friends` stored as array on `User` instead of a join collection | Faster reads for friend lists / recommendation filtering; requires two writes (both users) on accept |
| Stream handles chat/video transport directly | Backend never proxies message/media traffic — scales chat without scaling Express; but couples the app to Stream's availability |
| JWT in `httpOnly` cookie vs. `localStorage` | Immune to XSS token theft; requires CORS `credentials: true` and careful `sameSite`/`secure` cookie config across origins |
| Single `protectRoute` middleware for all user routes | Simple, consistent; any route needing partial auth (e.g. public profile view) would need to opt out explicitly |
| `STEAM_API_KEY` naming (not `STREAM_*`) | Intentional/historical naming kept consistent across `.env`, `stream.js`, and docs to avoid breaking config |
| DiceBear as avatar fallback | `ui-avatars`/similar services were unreliable on some networks; DiceBear proved stable |
| TanStack Query as the only client cache | No Redux/Context duplication of server state; UI state (theme) is the only thing in Zustand |

---

## 7. Known Gaps (from README roadmap)

These are explicitly *not yet* part of the architecture, for future reference:

- No real-time push for notifications (friend requests require a refetch, not sockets/webhooks)
- No group video calls (1-on-1 only)
- No block/report, email verification, or password reset flows
- No automated test suite (Jest/Vitest + Supertest planned)
- No rate limiting / input sanitization hardening on API routes