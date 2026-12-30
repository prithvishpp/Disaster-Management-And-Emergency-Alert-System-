# Disaster Management and Emergency Alert System

A full-stack, responsive web application built with **React + Vite + Tailwind CSS**, **Node.js + Express + Socket.IO**, **MongoDB (Mongoose)**, **Google Maps API** (with interactive OpenStreetMap/Leaflet fallback), and **Firebase Cloud Messaging (FCM)**.

---

## Key Features

### User Features
- Secure registration & JWT login (`bcryptjs` hashed passwords, RBAC)
- Real-time disaster alerts via Socket.IO & browser/FCM push notifications
- GPS-based location tracking with permission prompt & manual area selector fallback
- Interactive Live Map showing danger radius circles, hospitals, shelters, police, and fire stations
- Nearby Safe Places sorted by Haversine distance with capacity & Google Maps directions
- One-tap Emergency SOS with pulsing red button, confirmation modal, map pin override, and live GPS sharing
- Rescue Request Status tracker with step-by-step timeline (`Pending → Acknowledged → Dispatched → En Route → Rescued`)
- 24/7 Emergency Contact helpline modal (`112`, `1078`, `108`, `101`, `100`, etc.)

### Admin Features
- Separate protected Admin Command Login (`/admin/login`)
- Overview analytics dashboard (KPI cards + Recharts charts + live combined operations map)
- Full CRUD for **Disaster Alerts** with click-on-map affected area selector & radius slider
- Targeted **Area Notification** broadcaster (in-app, real-time WebSocket, & Firebase FCM multicast)
- **SOS Request Management**: track requester coordinates on map, assign rescue team, update status & send notes
- **Registered Users** directory with privacy controls (only users who opted into location sharing expose last known coordinates)
- Full CRUD for **Safe Locations** (hospitals, shelters, relief camps, police & fire stations)

---

## Folder Structure

```text
Mini Project/
├── package.json                       # Convenience root scripts
├── .gitignore
├── README.md
├── scripts/
│   └── dev.js                         # Runs backend + frontend concurrently
├── server/
│   ├── package.json
│   ├── .env.example                   # Copy to server/.env
│   ├── server.js                      # Express + Socket.IO entry point
│   ├── config/
│   │   ├── env.js                     # Centralized env configuration
│   │   ├── database.js                # Mongoose connection + dev fallback
│   │   └── socket.js                  # Authenticated Socket.IO rooms
│   ├── models/                        # All 6 MongoDB Mongoose schemas
│   │   ├── User.js                    # Collection: Users
│   │   ├── Admin.js                   # Collection: Admins
│   │   ├── DisasterAlert.js           # Collection: DisasterAlerts
│   │   ├── EmergencyRequest.js        # Collection: EmergencyRequests
│   │   ├── SafeLocation.js            # Collection: SafeLocations
│   │   └── Notification.js            # Collection: Notifications
│   ├── repositories/
│   │   ├── memoryStore.js             # Seeded in-memory fallback (dev only)
│   │   └── index.js                   # Unified Mongoose / fallback data layer
│   ├── middleware/
│   │   ├── auth.js                    # JWT verify + role-based access control
│   │   ├── validate.js                # Zod request validation
│   │   ├── rateLimit.js               # API, auth, and SOS rate limiters
│   │   └── errorHandler.js            # Centralized JSON error handler
│   ├── validators/
│   │   └── schemas.js                 # Zod input schemas
│   ├── services/
│   │   ├── geoService.js              # Haversine distance & circle checks
│   │   ├── firebaseService.js         # Firebase Admin FCM multicast sender
│   │   └── mapsService.js             # Server-side Google Places & Geocode proxy
│   ├── controllers/                   # Business logic for all routes
│   ├── routes/                        # REST API route definitions
│   └── seed/
│       ├── sampleData.js              # Realistic Mumbai region sample dataset
│       └── seed.js                    # Standalone MongoDB seed script
└── client/
    ├── package.json
    ├── index.html
    ├── vite.config.js                 # Dev proxy for /api & /socket.io
    ├── tailwind.config.js
    ├── postcss.config.js
    ├── public/
    │   ├── sos-icon.svg
    │   └── firebase-messaging-sw.js   # FCM background notification worker
    └── src/
        ├── main.jsx
        ├── App.jsx                    # All 11 routes & protected guards
        ├── index.css
        ├── config/constants.js        # Colors, disaster types, helplines
        ├── services/                  # Axios API, Socket.IO, Firebase web helper
        ├── context/                   # AuthContext & RealtimeContext
        ├── utils/geo.js
        ├── components/
        │   ├── layout/                # Navbar, Footer, ProtectedRoute, FloatingSOSButton
        │   ├── common/                # AlertBadge, StatCard, LocationBanner, Contacts modal
        │   └── map/DisasterMap.jsx    # Unified Google Maps + Leaflet live map
        └── pages/                     # All 11 separate pages
```

---

## Frontend Pages (All 11 Routes)

| Route | Page | Access |
| --- | --- | --- |
| `/` | Home | Public |
| `/register` | User Registration | Public |
| `/login` | User Login | Public |
| `/alerts` | Disaster Alerts | Public |
| `/map` | Live Map | Public |
| `/safe-places` | Nearby Safe Places | Public |
| `/dashboard` | User Dashboard | User (JWT) |
| `/sos` | Emergency SOS | User (JWT) |
| `/rescue-status` | Rescue Request Status | User (JWT) |
| `/admin/login` | Admin Login | Public |
| `/admin` | Admin Dashboard | Admin (JWT) |

---

## MongoDB Collections & Relationships

All 6 collections use `2dsphere` geospatial indexes on GeoJSON `Point` coordinates (`[longitude, latitude]`):

1. **`Users`** — User profile, `passwordHash`, `bloodGroup`, `emergencyContact`, `lastLocation`, `locationSharingEnabled`, `fcmTokens`
2. **`Admins`** — Separate admin accounts, `department`, `badgeId`, `permissions`
3. **`DisasterAlerts`** — `type`, `severity`, `status`, `areaName`, `affectedLocation`, `radiusKm`, `safetyInstructions`, `evacuationRequired`, `issuedBy → Admins`
4. **`EmergencyRequests`** — `user → Users`, `disasterType`, `urgency`, `peopleCount`, `location`, `liveTrackingActive`, `status`, `assignedTeam`, `statusHistory[]`
5. **`SafeLocations`** — `name`, `category` (`hospital`, `shelter`, `police`, `fire_station`, `safe_zone`, `relief_camp`), `location`, `capacity`, `currentOccupancy`, `amenities[]`, `managedBy → Admins`
6. **`Notifications`** — `title`, `message`, `type`, `severity`, `recipient → Users (or null for broadcast)`, `alertRef → DisasterAlerts`, `requestRef → EmergencyRequests`, `targetArea`, `deliveryChannel`, `readBy[]`

---

## REST API Endpoints

### Auth & User Location (`/api/auth`)
- `POST /api/auth/register` — Register new user account
- `POST /api/auth/login` — User login (returns JWT)
- `POST /api/auth/admin/login` — Admin login (returns JWT)
- `GET /api/auth/me` — Get current authenticated account
- `PATCH /api/auth/me/location` — Update user GPS location & sharing preference *(user)*
- `POST /api/auth/me/fcm-token` — Save Firebase device token *(user)*

### Disaster Alerts (`/api/alerts`)
- `GET /api/alerts` — List alerts (supports `status`, `type`, `severity`, `search`, `lat`, `lng`, `nearbyOnly`)
- `GET /api/alerts/:id` — Get alert details
- `POST /api/alerts` — Create alert + optional area notification *(admin)*
- `PUT /api/alerts/:id` — Update alert *(admin)*
- `DELETE /api/alerts/:id` — Delete alert *(admin)*

### Emergency SOS (`/api/sos`)
- `POST /api/sos` — Submit SOS request *(user)*
- `GET /api/sos/my` — List current user's rescue requests *(user)*
- `GET /api/sos/:id` — Get single request *(owner or admin only)*
- `PATCH /api/sos/:id/location` — Update live coordinates for active SOS *(owner)*
- `PATCH /api/sos/:id/cancel` — Cancel active SOS *(owner)*
- `GET /api/sos` — List all SOS requests *(admin)*
- `PATCH /api/sos/:id/status` — Update status, assign team & notify user *(admin)*

### Safe Locations (`/api/safe-locations`)
- `GET /api/safe-locations` — List safe places sorted by distance when `lat`/`lng` supplied
- `POST /api/safe-locations` — Add safe location *(admin)*
- `PUT /api/safe-locations/:id` — Update safe location *(admin)*
- `DELETE /api/safe-locations/:id` — Delete safe location *(admin)*

### Notifications (`/api/notifications`)
- `GET /api/notifications/my` — User notifications + unread count *(user)*
- `PATCH /api/notifications/:id/read` — Mark notification read *(user)*
- `PATCH /api/notifications/read-all` — Mark all read *(user)*
- `GET /api/notifications` — List sent notification history *(admin)*
- `POST /api/notifications/send` — Send targeted area notification *(admin)*

### Admin & Maps Proxy
- `GET /api/admin/overview` — KPI stats, chart aggregations, integration health *(admin)*
- `GET /api/admin/users` — Registered users list *(admin)*
- `GET /api/maps/public-config` — Public browser-safe runtime config (no secrets)
- `GET /api/maps/nearby-places` — Server-side proxy to Google Places Nearby Search
- `GET /api/maps/reverse-geocode` — Server-side proxy to Google Geocoding API
- `GET /api/health` — Service & database mode health check

---

## Configuration Guide

### 1. Create Environment File
Copy `server/.env.example` to `server/.env` and generate a strong `JWT_SECRET` (minimum 32 characters).

### 2. Configure MongoDB
- **Option A — MongoDB Atlas (Recommended):**
  1. Create a free cluster at https://www.mongodb.com/atlas
  2. Create a database user & allow your IP in **Network Access**.
  3. Copy the connection string into `server/.env`:
     ```env
     MONGODB_URI=mongodb+srv://<user>:<password>@cluster0.xxxxx.mongodb.net/disaster_management?retryWrites=true&w=majority
     ```
- **Option B — Local MongoDB:**
  Install MongoDB Community Server and set:
  ```env
  MONGODB_URI=mongodb://127.0.0.1:27017/disaster_management
  ```
- **Zero-Setup Dev Fallback:**
  If `MONGODB_URI` is unreachable and `ENABLE_MEMORY_FALLBACK=true` in development, the backend automatically starts with seeded in-memory collections so you can test every feature immediately.

### 3. Configure Google Maps API (No Keys in Frontend Code!)
1. Go to Google Cloud Console → enable **Maps JavaScript API**, **Places API**, and **Geocoding API**.
2. Create two restricted keys:
   - **Server Key** (restrict to your server IP & Places/Geocoding APIs):
     ```env
     GOOGLE_MAPS_SERVER_API_KEY=your_server_key
     ```
     Used **only** by the backend proxy (`/api/maps/nearby-places` and `/api/maps/reverse-geocode`). Never sent to the browser.
   - **Browser Key** (restrict by HTTP referrer, e.g. `http://localhost:5173/*`, and Maps JavaScript API only):
     ```env
     GOOGLE_MAPS_BROWSER_API_KEY=your_browser_key
     ```
     Served dynamically at runtime via `/api/maps/public-config`. When omitted, the app automatically renders an interactive **Leaflet / OpenStreetMap** map with full marker, radius circle, and click-to-pin functionality.

### 4. Configure Firebase Push Notifications (FCM)
1. Create a project in https://console.firebase.google.com/
2. **Backend (Admin SDK):** Project Settings → Service Accounts → *Generate New Private Key*, then copy into `server/.env`:
   ```env
   FIREBASE_PROJECT_ID=your-project-id
   FIREBASE_CLIENT_EMAIL=firebase-adminsdk-xxxxx@your-project-id.iam.gserviceaccount.com
   FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"
   ```
3. **Frontend (Web Push):** Project Settings → General → Your Web App + Cloud Messaging → Web Push certificates:
   ```env
   FIREBASE_WEB_API_KEY=...
   FIREBASE_WEB_AUTH_DOMAIN=...
   FIREBASE_WEB_MESSAGING_SENDER_ID=...
   FIREBASE_WEB_APP_ID=...
   FIREBASE_WEB_VAPID_KEY=...
   ```
   When Firebase credentials are omitted, real-time notifications still work immediately through **Socket.IO + Browser Notifications** and the backend logs simulated FCM dispatches.

---

## Installation & Running Locally

```bash
# 1. Install all dependencies (root, server, and client)
npm run install:all

# 2. Configure backend environment
cp server/.env.example server/.env
# (On Windows PowerShell: Copy-Item server\.env.example server\.env)

# 3. Seed MongoDB with sample alerts, safe places, users, SOS & admin
# (Skip if using the automatic in-memory fallback)
npm run seed

# 4. Run both backend (port 5000) and frontend (port 5173) together
npm run dev
```

Or run them separately in two terminals:
```bash
npm run dev:server   # http://localhost:5000
npm run dev:client   # http://localhost:5173
```

---

## Demo Test Accounts

| Role | Email | Password |
| --- | --- | --- |
| **User** | `priya@example.com` | `User@12345` |
| **Admin** | `admin@disasteralert.org` | `Admin@12345` |

---

## Security Highlights
- Passwords hashed with `bcryptjs` (salt rounds: 10)
- Separate `Users` and `Admins` collections with strict JWT & role-based middleware (`requireRole('admin')`)
- Zod input validation on every write route
- Privacy guard on `GET /api/sos/:id` (only the requester or an admin can view exact SOS coordinates)
- `helmet`, restricted CORS, and rate limiting on `/api`, `/api/auth`, and `/api/sos`
- Zero hardcoded API keys or secrets inside frontend source code
