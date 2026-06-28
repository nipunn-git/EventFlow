# EventFlow — Event Registration & Ticketing Platform

A full-stack event registration and ticketing platform built with React (Vite), Node.js/Express, Firebase, and Razorpay (test mode).

---

## Tech Stack

**Frontend:** React 18 + Vite, React Router, plain CSS  
**Backend:** Node.js, Express.js  
**Database:** Firebase Firestore  
**Payments:** Razorpay (Test Mode)  
**Tickets:** QR Code generation via the `qrcode` npm package

---

## Project Structure

```
eventflow/
├── backend/          # Express API
│   ├── config/       # Firebase config
│   ├── controllers/  # Route handlers
│   ├── middleware/   # JWT auth middleware
│   ├── routes/       # API routes
│   ├── server.js     # Entry point
│   ├── seed.js       # Sample data seeder
│   └── .env.example
│
└── frontend/         # React + Vite app
    ├── src/
    │   ├── components/
    │   ├── hooks/
    │   ├── pages/
    │   │   └── admin/
    │   ├── styles/
    │   └── utils/
    └── .env.example
```

---

## Setup Guide

### 1. Firebase Setup

1. Go to [Firebase Console](https://console.firebase.google.com/) and create a new project.
2. Enable **Firestore Database** (start in test mode for development).
3. Go to **Project Settings → Service Accounts → Generate new private key**.
4. Download the JSON file — you'll need values from it for your `.env`.

### 2. Razorpay Setup

1. Create an account at [razorpay.com](https://razorpay.com).
2. Go to **Settings → API Keys → Generate Test Key**.
3. Copy the **Key ID** and **Key Secret**.

### 3. Backend Setup

```bash
cd backend
cp .env.example .env
```

Fill in your `.env`:

```env
PORT=5000

# From Firebase service account JSON
FIREBASE_PROJECT_ID=your-project-id
FIREBASE_PRIVATE_KEY_ID=your-private-key-id
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\nYOUR_FULL_KEY\n-----END PRIVATE KEY-----\n"
FIREBASE_CLIENT_EMAIL=firebase-adminsdk-xxxxx@your-project.iam.gserviceaccount.com
FIREBASE_CLIENT_ID=your-client-id

# Razorpay test keys
RAZORPAY_KEY_ID=rzp_test_xxxxxxxxxx
RAZORPAY_KEY_SECRET=your_secret_here

# Admin login credentials
ADMIN_EMAIL=admin@eventflow.com
ADMIN_PASSWORD=admin123

# Change this in production
JWT_SECRET=some_long_random_string_here
```

Install and run:

```bash
npm install
npm run seed     # Optional: seed sample events
npm run dev      # Start with nodemon (auto-reload)
# or
npm start        # Start without auto-reload
```

The API runs at `http://localhost:5000`.

### 4. Frontend Setup

```bash
cd frontend
cp .env.example .env
```

Fill in your `.env`:

```env
VITE_API_URL=http://localhost:5000/api
VITE_RAZORPAY_KEY_ID=rzp_test_xxxxxxxxxx
```

Install and run:

```bash
npm install
npm run dev
```

The frontend runs at `http://localhost:5173`.

---

## API Endpoints

### Public
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/events` | List all active events |
| GET | `/api/events/:id` | Get event details |
| POST | `/api/registrations/event/:eventId` | Register for an event |
| GET | `/api/registrations/tickets/email/:email` | Get tickets by email |
| GET | `/api/registrations/tickets/:id` | Get ticket by ID |
| POST | `/api/payment/create-order` | Create Razorpay order |
| POST | `/api/payment/verify` | Verify payment signature |

### Admin (requires JWT)
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/admin/login` | Admin login |
| GET | `/api/admin/verify` | Verify token |
| GET | `/api/events/admin/all` | All events (incl. deleted) |
| POST | `/api/events` | Create event |
| PUT | `/api/events/:id` | Update event |
| DELETE | `/api/events/:id` | Soft-delete event |
| GET | `/api/registrations` | All registrations |
| POST | `/api/registrations/validate-ticket` | Validate & mark attendance |

---

## Features

### User Side
- Home page with featured events and "how it works" section
- Events listing with search and category filter
- Event detail page with registration form
- Razorpay test payment integration
- Ticket page with QR code after successful payment
- My Tickets page — look up tickets by email

### Admin Side
- Login with JWT auth
- Dashboard with stats (events, registrations, revenue, attendance)
- Create, edit, and delete events
- View all registrations with event and search filters
- Attendance validation — enter a ticket ID or paste QR scan result to mark attendance

---

## Default Admin Credentials

```
Email:    admin@eventflow.com
Password: admin123
```

Change these in your backend `.env` file for any non-local deployment.

---

## Test Payment

Use Razorpay test card details:
- **Card Number:** 4111 1111 1111 1111
- **Expiry:** Any future date
- **CVV:** Any 3 digits
- **OTP:** 1234 (if prompted)

---

## Notes

- Firebase Firestore indexes: if you get an index error in the console, Firestore will provide a direct link to create the required composite index. Click it and wait ~1 minute.
- The `FIREBASE_PRIVATE_KEY` in `.env` must keep the `\n` characters (not actual newlines) — the backend converts them automatically.
- QR codes are stored as base64 data URLs in Firestore. For production, consider storing them in Firebase Storage instead.
