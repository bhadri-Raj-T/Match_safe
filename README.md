# MatchSafe — Consent-Based Matchmaking Platform

A privacy-first, consent-based matchmaking platform with ephemeral 10-minute chats, real-time AI moderation, and mutual connection consent.

## 🏗️ Architecture

```
d:\Deeplearning_Project\
├── .env                    # Environment variables
├── .env.example            # Template
├── server/                 # Express + Socket.io backend
│   ├── package.json
│   └── src/
│       ├── index.js        # Entry point
│       ├── config/         # DB, env, socket setup
│       ├── db/             # Schema + setup script
│       ├── middleware/     # Auth, consent, moderation
│       ├── routes/         # REST API endpoints
│       ├── services/       # Business logic
│       └── socket/         # Real-time chat handler
├── client/                 # React + Vite frontend
│   ├── package.json
│   ├── index.html
│   ├── vite.config.js
│   ├── tailwind.config.js
│   └── src/
│       ├── App.jsx         # Root + routing
│       ├── stores/         # Zustand state management
│       ├── services/       # API + Socket.io client
│       ├── pages/          # Login, Onboarding, Chat, etc.
│       ├── components/     # Reusable UI components
│       └── utils/          # Helpers
```

## 🚀 Getting Started

### Prerequisites
- **Node.js** 18+ and npm
- **PostgreSQL** 13+

### 1. Install Dependencies
```bash
cd server && npm install
cd ../client && npm install
```

### 2. Configure Environment
Edit `.env` in the project root with your credentials:
- `DATABASE_URL` — PostgreSQL connection string
- `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` — from Google Cloud Console
- `AES_KEY` — 256-bit hex key for phone encryption
- `JWT_SECRET` / `JWT_REFRESH_SECRET` — random 32+ char secrets

### 3. Setup Database
```bash
cd server && npm run db:setup
```

### 4. Run Development Servers
```bash
# Terminal 1 — Backend
cd server && npm run dev

# Terminal 2 — Frontend
cd client && npm run dev
```

Open `http://localhost:5173` in your browser.

## 🎯 Design Choices

### Why `@xenova/transformers` instead of Python?
- Single Node.js runtime = simpler deployment
- No IPC overhead between Node and Python
- ONNX/WebAssembly models run natively in Node.js
- Models: `all-MiniLM-L6-v2` (embeddings), `distilbert-sst-2` (sentiment), `toxic-bert` (toxicity)

### Why in-memory `Map` for chat sessions?
- Chat is **ephemeral by design** — sessions last max 10 minutes
- Zero persistence = zero privacy risk
- Maps are fast for small concurrent session counts
- Easy cleanup on disconnect/timeout

### Why float arrays instead of pgvector?
- No extension dependency = simpler PostgreSQL setup
- Cosine similarity computed in JavaScript works fine for moderate user base
- Can migrate to pgvector later for scale

### Why AES-256-GCM for phone encryption?
- Authenticated encryption prevents tampering (unlike ECB/CBC)
- Industry standard for data-at-rest encryption
- IV + auth tag stored alongside ciphertext

### Zero-storage privacy model
- ❌ No chat message tables
- ❌ No chat logs anywhere
- ❌ No failed match records
- ✅ Messages exist only in Socket.io event memory during active session
- ✅ Session destroyed immediately on end/timeout/toxicity

## 🛡️ Safety Rules
1. **One active chat per user** — enforced by consent middleware
2. **AI moderation on every message** — sentiment + toxicity analysis
3. **Toxic = instant termination** — session destroyed, both users disconnected
4. **Negative sentiment = user warning** — popup asking if they want to continue
5. **10-minute timer** — auto-destroys session
6. **Mutual consent only** — both users must accept to create a connection
7. **No reconnecting to rejected users** — excluded from future matches
