# DarshanEase — Sacred Temple Darshan & Sanctuary Management

A full-stack web application built for **Skill Wallet** featuring a login-first 3-role gateway (**Yatri · Pilgrim / Customer**, **Mandir Samiti / Seller**, and **Seva Sanchalak / Render**), Email or Phone Number authentication (Password or OTP), photo uploads, live slot capacity tracking, privacy-first booking with special requirements, and QR-verified Digital Darshan e-Passes.

---

## Features by Module

### Login-First Gateway (`/` & `/login`)
- Unified 3-role selector (**Yatri · Pilgrim (Customer)**, **Mandir Samiti (Seller)**, **Seva Sanchalak (Render)**).
- Sign in using either **Email Address** or **Phone Number** + Password or 6-digit OTP.
- Instant quick-fill demo controls for evaluation.

### Module 1: Yatri / Devotee (User / Customer)
1. **Home Page** (`/home`) — Search temples, active festival advisories, clear 3-step instructions, and featured sanctuaries.
2. **Register Page** (`/register`) — Privacy-first Yatri & Mandir Samiti signup with optional profile photo upload.
3. **Login Page** (`/login`) — Role-based Email/Phone sign-in.
4. **Temples List Page** (`/temples`) — Search by temple, deity, or city and filter by state.
5. **Temple Details Page** (`/temples/:id`) — Multi-image gallery, address, timings, dress code, helpline phone/email, temple rules, clear visitor instructions, cancellation rules, and darshan pricing.
6. **Darshan Booking Page** (`/book/:templeId`) — Privacy-first booking flow (date, time slot, number of people, special requirements, optional pilgrim photo — zero Aadhaar or unnecessary personal data collected).
7. **My Bookings Page** (`/bookings`) — Filterable passes with special requirements, cancellation policy summary, and seat-releasing cancellation.
8. **Download Ticket Page** (`/ticket/:bookingId`) — Confirmation banner, Booking ID, scannable QR code, price paid, clear reporting instructions, cancellation rules, Print/Save PDF, and downloadable `.html` e-Pass.

### Module 2: Temple Organizer (Seller Studio)
1. **Organizer Registration & Login** (`/organizer/register`, `/organizer/login`)
2. **Organizer Dashboard** (`/organizer/dashboard`) — Sanctuary KPIs, temple list, and recent bookings.
3. **Add / Edit Temple** (`/organizer/temples/new`, `/organizer/temples/:id/edit`)
4. **Upload Temple Images** (`/organizer/images`) — Multi-photo upload, primary cover selection, and delete.
5. **Add Darshan Categories** (`/organizer/categories`)
6. **Set Ticket Prices** (`/organizer/pricing`) — Live ticket fare, service fee, and daily quota editor.
7. **View Bookings** (`/organizer/bookings`) — Search, filter, and check-in / complete bookings.

### Module 3: Admin Command Center
1. **Admin Login & Dashboard** (`/admin/login`, `/admin/dashboard`) — Platform-wide telemetry & revenue breakdown.
2. **View Users** (`/admin/users`)
3. **View Organizers** (`/admin/organizers`) — Approve pending trusts or suspend accounts.
4. **Update User Details** (`/admin/users/edit`, `/admin/users/:id/edit`) — Edit profile, role, status, password reset, and photo.
5. **Manage Platform Records** (`/admin/records`) — Control temples, bookings, categories, and festival notices.

---

## Tech Stack
- **Frontend:** React 19, Vite, React Router, Lucide Icons
- **Backend:** Node.js (`v22+` / `v26+`), Express 5, built-in `node:sqlite`, Multer (photo uploads), JWT + bcryptjs, QRCode

---

## Local Setup & Run

```bash
# 1. Install dependencies
npm run install:all

# 2. Build frontend production bundle
npm run build

# 3. Start full-stack server (serves API, uploads, and frontend on http://localhost:5000)
npm start
```

For separate frontend hot-reload during development:
- Terminal 1: `npm run dev:backend` (port `5000`)
- Terminal 2: `npm run dev:frontend` (port `5173`, proxying `/api` and `/uploads` to `5000`)

---

## Demo Accounts (Password: `Darshan@123`)

| Role | Email | Phone Number |
| :--- | :--- | :--- |
| **Yatri · Pilgrim (Customer)** | `devotee@darshanease.in` | `9876543210` |
| **Mandir Samiti (Seller)** | `organizer@darshanease.in` | `9123456780` |
| **Seva Sanchalak (Render)** | `admin@darshanease.in` | `9000000001` |
