![CyberTrust banner](banner.svg)

# 🛡️ CyberTrust

A demo banking web app that explores simple transaction security features, with multilingual text and voice support.

## Screenshots

| Login | Sign up |
| :---: | :---: |
| ![Login page](<login(1).png>) | ![Sign-up page](signup.png) |
| **Dashboard** | **Account** |
| ![Dashboard](dashboard.png) | ![Account page](account.png) |

## Transaction flow

```mermaid
flowchart LR
    A[💳 Enter amount] --> B{Above ₹15,000?}
    B -- Yes --> C[🔐 Enter pattern]
    B -- No --> D{Enough balance<br>for a debit?}
    C -- Correct --> D
    C -- Wrong --> E[❌ Alert]
    D -- Yes or credit --> F[✅ Success + 🔔 notification]
    D -- No --> E
```

## Features

- Interface text in English, Kannada, Hindi and Telugu (on the main screens)
- Voice prompts using the browser’s speech synthesis
- Sign-up page with a simulated 3-digit OTP
- Debit and credit transactions with balance and history
- Extra pattern check for amounts above ₹15,000
- AutoPay app selection
- Transaction notifications
- Account page with spoken balance and a simulated bank OTP check

## Tech stack

- Frontend: HTML, CSS, JavaScript (data stored in `localStorage`)
- Backend: Node.js, Express, CORS

## Project structure

```
backend/     Express server (server.js)
frontend/    Web pages and scripts
```

## Getting started

### Frontend

Open `frontend/login.html` in a modern browser. To explore the features directly, open `frontend/dashboard.html`.

The demo pattern for large transactions is `123`.

### Backend

```bash
cd backend
npm install
npm start
```

The server runs at `http://localhost:3000`.

`POST /check` with `{ "amount": 20000 }` returns a `risk` score and a `status` (`Safe` or `Blocked`). The score includes a random factor to simulate risk detection.

## Limitations

This is a prototype and is not suitable for real financial use.

- The frontend is not yet connected to the backend.
- Sign-up does not save the user or pattern yet, so login redirects back to sign-up.
- All checks run in the browser, and the OTPs are simulated.
