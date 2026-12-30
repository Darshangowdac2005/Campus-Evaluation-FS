# Campus Notification API

Express and MongoDB backend for the Campus Notification System.

## Features

- Create and list notifications.
- Filter notification lists by type and paginate results.
- Mark notifications as read and delete them.
- Fetch unread notifications and their count.
- Fetch priority-sorted notifications.
- Mongoose persistence with a short-lived in-memory response cache.
- Request logging middleware.
- Automatic insertion of sample notifications when the database is empty.

## Requirements

- Node.js and npm.
- MongoDB running locally or a MongoDB connection URI.

## Setup

From this directory:

```bash
npm install
```

Create a `.env` file:

```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/campus-notifications
```

Start the API in development mode:

```bash
npm run dev
```

The service listens on `http://localhost:5000`. The server calls `autoSeed()` at startup, which inserts example records only when the database is empty.

### Database fallback

The connection helper first attempts the configured `MONGO_URI`. If that connection fails, it starts a temporary `mongodb-memory-server` instance. Data stored in this fallback database is ephemeral and is lost when the process exits. Use a persistent MongoDB database for data that must survive restarts.

## API endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | API health response |
| GET | `/notifications` | List notifications; supports `type`, `page`, and `limit` |
| POST | `/notifications` | Create a notification |
| GET | `/notifications/unread` | List unread notifications and return their count |
| GET | `/notifications/top?n=10` | Return top notifications by priority |
| PUT | `/notifications/:id/read` | Mark a notification as read |
| DELETE | `/notifications/:id` | Delete a notification |

### Notification types

The controller accepts these values when creating or filtering notifications:

- `Placement`
- `Result`
- `Event`

A create request requires `studentId`, `title`, `message`, and `type`.

## Implementation notes

- The response cache is in-memory, has a short TTL, and is local to one Node.js process.
- `services/notificationQueue.js` is a demonstration queue that processes in-memory batches. It is not a durable job queue and does not send real email, push, or SMS messages.
- Sample notification entries are illustrative and may contain historical dates.

## Scripts

| Command | Purpose |
|---|---|
| `npm run dev` | Start with Node's watch mode |
| `npm start` | Start the API |
| `npm run seed` | Run the sample seeding script |

