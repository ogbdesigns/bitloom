
# Bitloom — Full Stack Demo (Node.js + SQLite)

> A working demo for a crypto "investment" tracking dashboard with registration/login, deposit proof upload, withdrawals, admin approvals, and transaction history.

## ⚠️ Important
- This demo **does not** connect to any blockchain or move real funds.
- All deposits/withdrawals are **requests** that an admin must approve manually.
- Do your own legal and compliance checks if you plan to use this beyond testing.

## ▶️ Quick Start

1. **Install Node.js 18+** on your machine.
2. Unzip the project, open a terminal in the project root and run:

```bash
npm install
cp .env.example .env   # (Windows: copy .env.example .env)
npm run dev
```

Then open: http://localhost:4000

## 🔐 Default Admin
- Email: `admin@bitloom.local`
- Password: `admin123`
Log in via `/login.html` and visit `/admin.html` to approve transactions.
Change these in `.env` before going live.

## 💾 Data & Files
- SQLite file: `backend/db/database.sqlite` (auto-created on first run)
- Uploaded proofs: `backend/uploads/`

## 🧩 API Endpoints (selected)
- `POST /api/auth/register` — `{ name, email, password }`
- `POST /api/auth/login` — `{ email, password }`
- `POST /api/auth/logout`
- `GET /api/me`
- `GET /api/balance`
- `GET /api/deposit/address` — returns the USDT (TRC20) address
- `POST /api/deposit` — form-data: `amount`, `proof` (file)
- `POST /api/withdraw` — JSON: `amount`, `dest_wallet`
- `GET /api/transactions`
- **Admin:**
  - `GET /api/admin/transactions`
  - `POST /api/admin/transactions/:id/approve`
  - `POST /api/admin/transactions/:id/reject`

## 🧱 Stack
- Backend: Node.js, Express, JWT (cookies), Multer (uploads)
- DB: SQLite (no external server required)
- Frontend: Vanilla HTML/CSS/JS

## 🚀 Deploy Notes
- Serve behind HTTPS and set `secure: true` for auth cookies.
- Put uploads behind an auth check or move to a private bucket if needed.
- Add rate limiting, CSRF protection, email verification, 2FA, etc. for production.



## OTP login
- After entering correct email & password, an email OTP is sent to the user's registered email. The user must submit the OTP via the UI to complete login.
- Configure SMTP using `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` in `.env` to enable real emails. Otherwise OTPs are logged to server console (dev mode).
