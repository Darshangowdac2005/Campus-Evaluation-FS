# Campus Notification System — Design Notes

## Overview

The application has a React single-page frontend and an Express REST API backed by MongoDB/Mongoose.

```text
React + Vite + Material UI
          |
          | HTTP / JSON (Axios)
          v
     Express API
          |
   +------+------+
   |      |      |
Routes  Logger  Cache
   |
Controller + priority sorting
   |
 Mongoose models
   |
 MongoDB
```

## Main user flow

1. The frontend requests a paginated list of notifications.
2. Users can filter by Placement, Result, Event, or All.
3. The API returns notification records and pagination metadata.
4. Users can mark a notification as read or delete it.
5. The interface refreshes the list and unread count after an action.

## API surface

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/notifications` | List notifications with optional type filter and pagination |
| POST | `/notifications` | Create a notification |
| GET | `/notifications/unread` | Return unread notifications and count |
| GET | `/notifications/top?n=10` | Return priority-sorted notifications |
| PUT | `/notifications/:id/read` | Mark a notification as read |
| DELETE | `/notifications/:id` | Delete a notification |

## Data model

A notification contains:
- `studentId`
- `title`
- `message`
- `type` (Placement, Result, or Event)
- `isRead`
- `createdAt` and `updatedAt` timestamps

The schema defines indexes on `studentId + isRead + createdAt` and `type` to support common filtering and sorting operations.

## Performance helpers

- The API uses a short-lived, process-local in-memory cache for list responses.
- Cache entries are cleared after create, update, or delete operations.
- A small in-memory queue implementation demonstrates batched asynchronous processing. It is not a persistent queue and does not perform real email, push, or SMS delivery.

## Database behaviour

The backend tries the configured MongoDB URI first. If that connection fails, it falls back to an in-memory MongoDB server for local demonstration. Data in that fallback is not persistent.

## Scope and limitations

This is an educational prototype, not a production campus messaging service. It does not include a complete user authentication/authorization layer, a durable message broker, or integration with real email, push, and SMS providers. Sample notification records are illustrative and may contain historical dates.
