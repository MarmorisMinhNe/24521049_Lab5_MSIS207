# Lab 5 – Real-Time & Agentic Web (uits3t-lab5-realtime-agentic)

**Language:** JavaScript everywhere.
- `client/` → React 19 + Vite (JSX, CSS, CSS Modules)
- `server/` → Node.js + Express 5 + Mongoose 8 (ES modules)

The project covers Exercises 0.1–3.2, Sprints 1–3 and Homeworks 1–3 in one app with three tabs: **Evidence**, **Reels** and **Chat**.

---

## 1. What you need

| Tool | Why | Required? |
|---|---|---|
| Node.js 20 or newer | runs client and server | Yes |
| MongoDB Atlas (free M0 cluster) | database. Change Streams need a replica set, and Atlas is one | Yes |
| Pusher Channels app (free) | live chat updates (WebSocket) | Optional for a first test |
| Firebase project with Google sign-in | real login | Optional for a first test (dev login works) |

## 2. Run it

**Terminal 1 – server**
```bash
cd server
npm install
cp .env.example .env        # Windows: copy .env.example .env
# edit .env: set MONGODB_URI to your Atlas connection string
npm run seed                # adds 14 SAMPLE reels
npm run dev                 # http://localhost:5000
```

**Terminal 2 – client**
```bash
cd client
npm install
cp .env.example .env        # Windows: copy .env.example .env
npm run dev                 # open http://localhost:5173
```

With only `MONGODB_URI` filled in, you can already use Evidence, Reels, endorsing, chat (no live push) and the AI tools. You'll be logged in as the dev user `Student`.
To get the full lab:
- Add the Pusher keys to both `.env` files → live chat (one WebSocket per room)
- Add the Firebase keys to `client/.env` and `FIREBASE_PROJECT_ID` to `server/.env` → real Google login. Turn on Google sign-in in the Firebase console, then set `ALLOW_DEV_AUTH=false`.

> ⚠️ Never commit `.env` files (-20 pts). `.gitignore` already excludes them.

## 3. Where each exercise is

| Part | Files |
|---|---|
| **Ex 0.1** Pure useReducer + Split Context | `client/src/context/appReducer.js`, `client/src/context/AppProvider.jsx`, `client/src/components/ThemeToggle.jsx` |
| **Ex 0.2** Zero-effect pagination + container queries | `client/src/components/EvidenceGrid.jsx`, `Pagination.jsx`, `client/src/styles/EvidenceGrid.css` |
| **Ex 1.1** 60fps reels + IntersectionObserver | `client/src/components/ReelCard.jsx`, `ReelsFeed.jsx`, `client/src/styles/Reels.css` |
| **Ex 1.2** Express 5 + Mongoose 8 atomic `$inc` | `server/models/EvidenceReel.js`, `server/routes/reels.js` (the basic version is in a comment) |
| **Ex 2.1** Leak-free WebSocket + Firebase v10+ | `client/src/hooks/useRealtimeRoom.js`, `client/src/lib/firebase.js` |
| **Ex 2.2** Change Streams + token-checked API | `server/changeStream.js`, `server/models/Message.js`, `server/routes/messages.js`, `server/middleware/verifyFirebaseToken.js` |
| **Ex 3.1** WebMCP read-only tool | `client/src/hooks/useEvidenceMcp.js` |
| **Ex 3.2** Consent gate, llms.txt, React refactor | `client/src/hooks/useWebMcpChatTools.js`, `client/src/agent/consentStore.js`, `client/public/llms.txt`, `client/src/components/SendButton.jsx` + `.module.css` |
| **Sprint 1** | Evidence tab (`EvidenceDashboard.jsx`) |
| **Sprint 2** | Reels tab + endorse button → `PATCH /api/v2/reels/:id/endorse` |
| **Sprint 3** | Chat tab + `sendSupportMessage` tool |
| **HW 1** Telemetry reels | `RecoilTelemetryHud.jsx`, `FilterBar.jsx`, `client/src/lib/telemetry.js`, `server/models/AppealSignature.js`, endorse-once logic in `server/routes/reels.js` (409 on repeat) |
| **HW 2** WebMCP copilot | `client/src/agent/webmcpRegistry.js` (3 tools + zod), `useAgentToolkit.js`, `ConsentDialog.jsx`, `AppealDrafts.jsx`, `client/public/llms.txt`, `client/public/robots.txt` |
| **HW 3** Multi-room chat + deploy | `ChatWorkspace.jsx`, `ChatRoom.jsx`, `client/src/styles/ChatWorkspace.css`, `server/config/rooms.js`, `verifyFirebaseToken.js` |

## 4. API

| Method | Path | Auth | Notes |
|---|---|---|---|
| GET | `/api/v2/reels?player=&stage=&page=&limit=` | – | 100 req/min |
| GET | `/api/v2/reels/:id/telemetry` | – | fps status, recoil, desync |
| GET | `/api/v2/reels/:id/ban-timeline` | – | clip time vs ban log time |
| PATCH | `/api/v2/reels/:id/endorse` | Bearer | atomic `$inc`, **409** if you already endorsed |
| POST | `/api/v2/reels/:id/signatures` | Bearer | same as above (slide 30 path) |
| GET | `/api/v2/rooms` | – | the 2 rooms |
| GET | `/api/v2/rooms/:roomId/messages` | – | last 100 |
| POST | `/api/v2/rooms/:roomId/messages` | Bearer | **401** without a valid token |

## 5. Testing the checks your instructor will look at

- **ThemeToggle never re-renders on page change (Sprint 1):** React DevTools → Profiler → record → click Next page. ThemeToggle should not show up.
- **Exactly 1 WebSocket (Sprint 3 / HW 3):** Chrome DevTools → Network → WS. Send 10–20 messages and there should still be one connection. Switching rooms closes the old one and opens one new one.
- **Atomic counter (Sprint 2):** click the heart quickly. The first click counts, and repeats return "You already endorsed this reel" (409).
- **Auto-pause:** scroll the Reels feed fast. Only the reel on screen plays.
- **WebMCP tools:** most browsers don't have `navigator.modelContext` yet. In `npm run dev`, an **Agent tools (dev)** panel appears in the top right and acts as the AI agent. Pick `draftCommunityAppeal` or `sendSupportMessage` and the approval dialog must appear before anything happens.
- **Lighthouse:** Chrome DevTools → Lighthouse → Accessibility. Aim for ≥ 95 (all buttons are ≥ 44×44px and the colors meet 4.5:1 contrast).

## 6. Deploying (HW 3)

- **Server:** Render / Railway → root `server`, start command `npm start`, add every `.env` value in the dashboard, set `NODE_ENV=production` and `ALLOW_DEV_AUTH=false`, and set `CLIENT_ORIGIN` to your client URL.
- **Client:** Vercel / Netlify → root `client`, build `npm run build`, output `dist`, set `VITE_API_URL` to your server URL plus the other `VITE_*` keys.
- In Firebase → Authentication → Settings → Authorized domains, add your client domain.

## 7. Notes

- The seed data is **sample** data (titles, numbers and video links are placeholders). Replace it with your own verified case data for HW 1.
- WebMCP is an experimental API. The slides show `requestUserInteraction()` in two different forms. This project calls `client.requestUserInteraction(callback)` when the host provides it, and otherwise shows its own approval dialog (`client/src/agent/consentStore.js`).
- `AI_FAILURE_AUDIT.md` is a template. Fill it with the mistakes **your** AI tools made (15% of the grade).
