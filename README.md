# Campus Notification System

A small full-stack campus notification application with a React interface and an Express/MongoDB API. It demonstrates how students can browse notifications, filter them by category, track unread items, and manage notification state.

## Features

### Frontend
- React single-page interface built with Vite.
- Material UI components and responsive layout.
- Filter notifications by **Placement**, **Result**, **Event**, or **All**.
- Paginated notification list.
- Unread notification count.
- Mark a notification as read or delete it.

### Backend
- Express REST API backed by MongoDB and Mongoose.
- List notifications with type filtering and pagination.
- Create, mark as read, and delete notifications.
- Separate endpoints for unread notifications and priority-sorted notifications.
- Lightweight in-memory response cache.
- Request logging middleware.
- Sample records are inserted automatically when the database is empty.

## Tech stack

| Part | Technologies |
|---|---|
| Frontend | React, Vite, Material UI, Axios |
| Backend | Node.js, Express |
| Database | MongoDB, Mongoose |
| Utilities | dotenv, in-memory cache, request logger |

## Project structure

```text
Campus-Evaluation-FS/
├── notification-app-be/
│   ├── config/              # MongoDB connection
│   ├── controllers/         # Notification API logic
│   ├── docs/                # Architecture and query notes
│   ├── middleware/          # Request logger and cache
│   ├── models/              # Mongoose notification model
│   ├── routes/              # Express routes
│   ├── services/            # Queue simulation
│   ├── server.js
│   └── package.json
└── notification-app-fe/
    ├── src/
    │   ├── api/
    │   ├── components/
    │   ├── hooks/
    │   └── pages/
    └── package.json
```

## Run locally

You will need Node.js and npm. The backend attempts to connect to the MongoDB URI in its environment configuration. If the configured MongoDB connection is unavailable, it falls back to a temporary in-memory MongoDB instance; data in that fallback is lost when the process stops.

### 1. Start the backend

Open a terminal:

```bash
cd notification-app-be
npm install
```

Create `.env` in `notification-app-be/`:

```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/campus-notifications
```

Start the API:

```bash
npm run dev
```

The API listens on `http://localhost:5000`. On startup, it seeds example notifications if the connected database is empty. These are demonstration records and may contain historical dates; do not treat them as current campus announcements.

### 2. Start the frontend

In a second terminal, from the repository root:

```bash
cd notification-app-fe
npm install
npm run dev
```

Vite prints the local frontend URL in the terminal (usually `http://localhost:5173`).

The frontend currently uses `http://localhost:5000` as its API base URL in `src/api/notifications.js`. Update that value when connecting it to a backend hosted elsewhere.

## API reference

Base URL: `http://localhost:5000`

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | API health response |
| GET | `/notifications` | List notifications; supports `type`, `page`, and `limit` |
| POST | `/notifications` | Create a notification |
| GET | `/notifications/unread` | Return unread notifications and count |
| GET | `/notifications/top?n=10` | Return top notifications ordered by priority |
| PUT | `/notifications/:id/read` | Mark a notification as read |
| DELETE | `/notifications/:id` | Delete a notification |

### Example filter

```http
GET /notifications?type=Placement&page=1&limit=10
```

## Implementation notes

- The cache is process-local and short-lived; it is not shared across multiple server instances.
- `services/notificationQueue.js` is a basic in-memory batching simulation. It does not provide durable jobs or send real email, push, or SMS notifications. A production implementation would need a persistent queue and actual delivery providers.
- The frontend API URL is currently configured in source code rather than read from a frontend environment variable.

## Author

Darshan Gowda C.
