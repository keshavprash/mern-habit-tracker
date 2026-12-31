# MERN Habit Tracker

Full MERN app: MongoDB, Express, React, and Node.js. Create habits, mark completion for the past week, and delete habits. Data persists in MongoDB.

## Run

Requires Node.js 20+ and MongoDB running locally (or a MongoDB Atlas URI).

```bash
npm install
npm run install:all
cp server/.env.example server/.env
npm run dev
```

Open http://localhost:5173. On PowerShell, use `Copy-Item server/.env.example server/.env`. Set `MONGODB_URI` in `server/.env` for a remote database. The API listens on port 4000.

## API

`GET /api/health`, `GET /api/habits`, `POST /api/habits`, `PATCH /api/habits/{id}/toggle`, `DELETE /api/habits/{id}`.

This is a single-user demo. Add authentication before sharing a database among users.
