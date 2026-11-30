# BEZ BEAUTY COLLEGE Website

A responsive React + Express + MongoDB starter for BEZ BEAUTY COLLEGE.

## Requirements
- Node.js 20+
- MongoDB (local or Atlas)

## Run locally
1. Open a terminal in `server`, run `npm install`, copy `.env.example` to `.env`, set `MONGODB_URI` and a strong `JWT_SECRET`, then run `npm run dev`.
2. Open another terminal in `client`, run `npm install`, then `npm run dev`.
3. Visit the Vite URL (usually http://localhost:5173).
4. Create the first admin account using the one-time setup endpoint described below.

## First admin
POST `http://localhost:5000/api/auth/setup` with JSON:
`{"name":"College Admin","email":"admin@example.com","password":"Use-A-Strong-Password-Here"}`

The setup endpoint only works while no admin account exists. Remove or disable this endpoint after creating the first administrator in production.

## Production checklist
- Use HTTPS and set a strong, unique JWT_SECRET.
- Restrict CORS to the deployed frontend origin.
- Use MongoDB Atlas or a secured MongoDB server with backups.
- Add rate limiting, email delivery, audit logging, and Cloudinary credentials before production.
- Configure a real campus address, official email, social links, course details, and approved photos.
- Do not publish student photos or testimonials without permission.

## API
- `GET /api/courses`, `GET /api/news`
- `POST /api/applications`, `POST /api/contact`
- `POST /api/auth/setup` (one-time), `POST /api/auth/login`
- Protected admin routes under `/api/admin` for applications, courses, news and gallery.
