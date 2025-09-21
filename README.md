EarnQuick — Full App (MVP)
==========================

This archive contains a minimal frontend (Vite + React) and backend (Node + Express + SQLite) to run locally.

Structure:
- backend/
  - server.js
  - migrations.sql
  - package.json
  - .env.example
- frontend/
  - index.html
  - package.json
  - src/
    - main.jsx
    - App.jsx

How to run (locally)
--------------------
1. Backend
   - cd backend
   - npm install
   - copy .env.example to .env and set JWT_SECRET (optional)
   - node server.js
   - The server will listen on PORT (default 4000). It will create database.sqlite and run migrations if migrations.sql exists.

2. Frontend
   - cd frontend
   - npm install
   - set API URL (if backend not on localhost:4000) by creating a file .env with VITE_API_URL=http://your-backend-url
   - npm run dev
   - Open the dev URL shown by Vite (usually http://localhost:5173)

Notes
-----
- This is an MVP for demo and development. For production: secure secrets, use HTTPS, use a managed DB, add input validation and rate limiting, and integrate real payout gateways (Razorpay/Paytm/Stripe).