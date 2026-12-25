# 🔐 Authentication

A React + Express learning project for email login, Google sign-in and emailed one-time codes.

![React](https://img.shields.io/badge/React-18-61DAFB) ![Express](https://img.shields.io/badge/Express-API-000000) ![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248)

## Features

- Sign up and log in with email and password (bcrypt hashing, JWT)
- Google sign-in through Firebase Authentication
- Forgot-password screens with a 4-digit emailed code
- Profile screen with account deletion; profile and password updates are not working yet
- Light/dark theme and responsive navbar

**Tech:** React, Vite, Redux Toolkit, Tailwind CSS, Node.js, Express, MongoDB, Nodemailer

## Run locally

Needs Node.js, MongoDB, SMTP (port 465) and a Firebase project.

- `server/.env`: `DB_CONNECT`, `JWT_SECRET`, `HOST`, `USER`, `PASS`, `PORT` (optional)
- `client/.env`: `VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_MESSAGING_SENDER_ID`, `VITE_FIREBASE_APP_ID`, `VITE_ADMIN_EMAIL`
- Set your Firebase project in `client/src/firebase.js`, and use `http://localhost:8000` in `client/src/Api/axiosInstance.jsx`

```bash
cd server && npm install && npm run dev
cd client && npm install && npm run dev   # second terminal
```

On macOS/Linux `USER` is already set: use `USER=you@example.com npm run dev` for the server.

## Status

Learning project, not hardened for real accounts. Several pages are placeholders.

Built by [Sikandar Kumar](https://github.com/s-kumar00).
