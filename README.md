# Secure Payment Portal

A QR / invoice based payment portal that adds a **multi-layer verification flow** on top of a normal payment step, to reduce QR code tampering and payment fraud. Built as a Cyber Security project around the idea of a *QR Code Integrity Verification System*.

Instead of sending a user straight to a payment page after a scan, the portal first verifies the device, generates an invoice, emails a one-time password (OTP), requires admin approval, and logs every action for an audit trail.

## Security flow

1. **Identity / Device check** – a device fingerprint and signature step before anything else.
2. **Invoice authentication** – an invoice is generated for the transaction.
3. **Admin approval** – an admin approves or rejects the invoice from the dashboard.
4. **Multi-factor (OTP)** – a one-time password is emailed and must be entered to continue.
5. **Payment** – the user is redirected to pay only after every check passes.

Other features: session timeout protection, rate limiting, CAPTCHA, activity monitoring and an admin dashboard that shows invoices, verified / pending counts and blocked attempts in real time.

## Tech stack

- **Backend:** Node.js, Express
- **Email/OTP:** Nodemailer (Gmail SMTP, or Ethereal for testing)
- **Frontend:** HTML, CSS, vanilla JavaScript (`index.html`, `admin.html`)

## Running it locally

```bash
npm install
cp .env.example .env    # then fill in your own values
npm start               # starts on http://localhost:3000
```

- Payment portal: `http://localhost:3000/`
- Admin dashboard: `http://localhost:3000/admin`

Set `NODE_ENV=development` to have the API also return the OTP in its response, so you can test the flow without a real inbox. If no real SMTP is configured, the server falls back to a Nodemailer **Ethereal** test account and prints a preview URL in the console (this needs internet access).

## Configuration

Copy `.env.example` to `.env` and set your own values. Use a Gmail **App Password**, not your account password.

> **Note:** `.env` is git-ignored. Never commit real credentials. If a password was ever committed, rotate it.

## Deployment

The backend (OTP email, invoice API, admin approval) needs a Node host such as Render, Railway or a VPS. GitHub Pages only serves the static front-end, so the verification API will not run there.
