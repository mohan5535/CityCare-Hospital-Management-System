# CityCare Hospital Appointment Booking & Management System (HMS)

![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-15.2-000000?logo=nextdotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-4.21-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose_8-47A248?logo=mongodb&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-4.8-010101?logo=socketdotio&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

A concurrency-safe, full-stack **Hospital Management System** engineered with **Next.js 15 App Router**, **Express + TypeScript**, **MongoDB + Mongoose**, **Socket.io**, **Razorpay** order/webhook verification, **PDFKit** digital prescriptions, and **Google Gemini AI** clinical symptom triage.

---

## Table of Contents

- [Project Introduction](#project-introduction)
- [Problem Statement](#problem-statement)
- [Project Objectives](#project-objectives)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [Screenshots](#screenshots)
- [Architecture Diagram](#architecture-diagram)
- [Application Workflow](#application-workflow)
- [Project Directory Structure](#project-directory-structure)
- [Database Design](#database-design)
- [API Documentation](#api-documentation)
- [Installation Instructions](#installation-instructions)
- [Environment Variables](#environment-variables)
- [How to Run Locally](#how-to-run-locally)
- [Usage Examples & Real-World Scenarios](#usage-examples--real-world-scenarios)
- [Testing Instructions & Results](#testing-instructions--results)
- [Deployment Instructions](#deployment-instructions)
- [Security Considerations](#security-considerations)
- [Future Improvements](#future-improvements)
- [Contribution Guidelines](#contribution-guidelines)
- [License](#license)
- [Author](#author)

---

## Project Introduction

**CityCare HMS** models clinical hospital workflows end-to-end across five authenticated user roles (`SUPER_ADMIN`, `HOSPITAL_ADMIN`, `DOCTOR`, `RECEPTIONIST`, and `PATIENT`). It combines atomic time-slot reservation (preventing concurrent double-bookings), live OPD waiting-room token queues over Socket.io, Razorpay payment verification with raw-body webhook HMAC checks, downloadable PDF prescriptions, waitlist automation, and WebRTC teleconsultation room routing.

---

## Problem Statement

1. **Appointment Double-Booking Races:** Naive check-then-insert booking logic permits two patients to book the same doctor slot simultaneously under concurrent load.
2. **Waiting Room Privacy & Congestion:** Traditional OPD screens expose patient PII or lack real-time ETA tracking and automated backfill when appointments cancel.
3. **Unverified Clinical Practitioners & Fragile Webhooks:** Hospitals require administrative license verification before doctors accept bookings, plus idempotent payment webhook processing.

---

## Project Objectives

- Guarantee race-free slot locking using compound database uniqueness constraints (`(doctorId, date, startTime)`) and idempotency keys.
- Provide anonymized live OPD token queues and WebRTC teleconsultation signaling over **Socket.io**.
- Enforce 5-tier RBAC across patients, doctors, receptionists, and administrators alongside audit logging (`AuditLog`) and digital PDF prescription generation (`pdfkit`).

---

## Key Features

- **Concurrency-Safe Scheduling:** 10-minute atomic slot reservation (`LOCKED_PENDING_PAYMENT`), compound indexes, and idempotency keys preventing duplicate charges/bookings.
- **Real-Time OPD Token Queues:** Sequential queue token assignment, status transitions (`WAITING` → `CALLED` → `IN_CONSULTATION` → `COMPLETED`), and privacy-preserving public waiting displays.
- **Automated Waitlist Backfill:** Tracks prioritized waitlists (`WaitlistEntry`) and triggers 15-minute exclusive claim windows when slots open.
- **Razorpay Orders & Webhooks:** Server-side payment order creation, `rawBody` capture in `app.ts`, HMAC-SHA256 signature verification, and sandbox test fallback.
- **Doctor Verification & Digital Prescriptions:** Hospital admins verify pending doctors (`PATCH /api/doctors/admin/verify/:id`), while verified doctors issue prescriptions exported via `pdfkit` (`GET /api/prescriptions/:id/pdf`).
- **AI Symptom Triage & Teleconsultation:** `POST /api/ai/triage` (Gemini API + deterministic keyword fallback with emergency helpline guidance) and `/teleconsultation/[roomId]`.

---

## Technology Stack

| Layer | Verified Packages & Versions |
| :--- | :--- |
| **Frontend** | Next.js `15.2.0` (App Router), React `19.0.0`, TypeScript `5.8.2`, Tailwind CSS `3.4.17`, Framer Motion `12.4.7`, GSAP `3.12.7`, Lucide React `0.477.0`, `socket.io-client` `4.8.1` |
| **Backend API** | Node.js `22+`, Express `4.21.2`, TypeScript `5.8.2`, Mongoose `8.12.1`, Socket.io `4.8.1` |
| **Queues & Caching** | BullMQ `5.41.6`, `ioredis` `5.5.0` (optional in local dev; in-memory fallback when `REDIS_URL` is unset) |
| **Auth, Validation & Security** | `bcryptjs` `3.0.2`, `jsonwebtoken` `9.0.2`, `zod` `4.6.7`, `helmet` `8.0.0`, `cors` `2.8.5`, `morgan` `1.10.0` |
| **Payments & Documents** | `razorpay` `2.9.5`, `pdfkit` `0.20.2`, `swagger-ui-express` `5.0.1` |
| **Testing** | Vitest `4.1.12`, Supertest `7.0.0`, `mongodb-memory-server` `10.1.4` |

---

## Screenshots

No runtime browser screenshots have been committed yet. Visual assets currently stored in `frontend/public/images/` (`hero-doctor.jpg`, `hospital-interior.jpg`, `consultation.jpg`, `telehealth.jpg`) support the public landing and doctor catalog pages.

---

## Architecture Diagram

```mermaid
flowchart TB
    Client["Next.js 15 Frontend Portal\n(App Router • Port 3000/3001)"] -->|REST + Bearer JWT| API["Express + TypeScript Backend\n(Port 5002 default in env.ts)"]
    Client <-->|WebSocket Queue & WebRTC Signaling| Socket["Socket.io Server"]
    API --> Middlewares["Helmet / CORS / Zod Validation / RBAC"]
    Middlewares --> Services["Booking, Slot Locking, Queue, Waitlist, Payment, AI Triage, PDFKit"]
    Services --> Mongo[("MongoDB\n13 Mongoose Collections")]
    Services -.->|Optional Queue Jobs| Redis[("Redis + BullMQ")]
    Razorpay["Razorpay Gateway"] -->|Webhook + rawBody HMAC| API
```

---

## Application Workflow

1. **Identity & Practitioner Onboarding:** Patients register and log in cleanly; doctors register with pending verification status until approved by a `HOSPITAL_ADMIN` or `SUPER_ADMIN`.
2. **Department Discovery & Slot Locking:** Patients query doctors/slots (`/api/doctors`, `/api/availability/slots`) or run symptom triage (`/api/ai/triage`), then lock a slot atomically (`POST /api/appointments`).
3. **Payment Confirmation:** Frontend creates an order (`/api/payments/create-order`) and confirms via `/api/payments/verify` or Razorpay webhook (`/api/payments/webhook`).
4. **Live OPD Check-In & Consultation:** Receptionists/patients check in (`/api/queue/checkin`), Socket.io broadcasts anonymized token updates, and doctors issue PDF prescriptions (`/api/prescriptions`, `/api/prescriptions/:id/pdf`).

---

## Project Directory Structure

```text
CityCare-Hospital-Management-System/
├── LICENSE                         # MIT License
├── package.json                    # Root monorepo scripts (concurrent dev/build/test)
├── scripts/
│   └── dev.mjs                     # Concurrent full-stack dev launcher
├── backend/
│   ├── .env.example
│   ├── package.json
│   ├── tsconfig.json
│   ├── vitest.config.ts
│   ├── scripts/download-mongo.ts   # Helper for mongodb-memory-server binary setup
│   ├── src/
│   │   ├── app.ts                  # Express pipeline, rawBody capture, /health & /api/docs
│   │   ├── index.ts                # HTTP + Socket.io server bootstrap
│   │   ├── config/                 # db.ts & env.ts
│   │   ├── controllers/            # 13 REST controllers (auth, doctors, appointments, queue, etc.)
│   │   ├── middlewares/            # JWT auth/RBAC, Zod validator, centralized error handler
│   │   ├── models/                 # 13 Mongoose models (User, AppointmentSlot, Payment, etc.)
│   │   ├── routes/                 # 13 Express route modules under /api/*
│   │   ├── services/               # Booking, slot locking, queue, waitlist, payment, AI triage
│   │   ├── sockets/                # queueSocket.ts
│   │   ├── utils/                  # pdfGenerator.ts, auditLogger.ts, seeder.ts, etc.
│   │   └── validators/             # Zod schemas
│   └── tests/                      # 7 Vitest + Supertest integration test suites
└── frontend/
    ├── package.json
    ├── next.config.mjs
    ├── tailwind.config.js
    └── src/
        ├── app/                    # App Router pages (doctors, patient queue, doctor/admin dashboards, teleconsultation)
        ├── components/             # Landing sections, layout, providers
        ├── context/                # AuthContext.tsx
        └── lib/                    # api.ts & socket.ts
```

---

## Database Design

13 Mongoose models enforce clinical structure, atomic constraints, and auditability:
`User`, `PatientProfile`, `DoctorProfile`, `Department`, `DoctorAvailability`, `AppointmentSlot` (compound unique `(doctorId, date, startTime)` preventing double-booking), `Appointment`, `LiveQueue`, `WaitlistEntry`, `Payment`, `Prescription`, `Notification`, and `AuditLog`.

---

## API Documentation

Interactive documentation endpoint served at `GET /api/docs`. Core mounted route groups (`backend/src/app.ts`):

- **Health & Docs:** `GET /health`, `GET /api/docs`
- **Auth:** `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me`, `PUT /api/auth/me`
- **Departments & Doctors:** `GET/POST/PUT /api/departments`, `GET /api/doctors`, `GET /api/doctors/:id`, `GET /api/doctors/admin/all`, `PATCH /api/doctors/admin/verify/:id`, `PUT /api/doctors/:id`
- **Availability & Appointments:** `GET /api/availability/slots`, `/schedule/:doctorId`, `POST /api/availability/schedule`, `/block`, `POST /api/appointments`, `GET /api/appointments/my`, `GET /:id`, `POST /:id/check-in`, `/cancel`, `/reschedule`
- **Queue & Waitlist:** `GET /api/queue/public/:doctorId`, `POST /api/queue/checkin`, `POST /api/waitlist/join`, `/claim`, `GET /api/waitlist/my`
- **Payments, Prescriptions, AI, Uploads, Admin:** `POST /api/payments/create-order`, `/verify`, `/webhook`, `GET /history`; `POST /api/prescriptions`, `GET /:id/pdf`; `POST /api/ai/triage`; `POST /api/uploads`; `GET /api/admin/stats`, `/audit-logs`; `GET /api/notifications`

---

## Installation Instructions

```bash
git clone https://github.com/mohan5535/CityCare-Hospital-Management-System.git
cd CityCare-Hospital-Management-System
npm --prefix backend install
npm --prefix frontend install
```

---

## Environment Variables

Copy `backend/.env.example` to `backend/.env`. Note that `backend/.env.example` sets `PORT=5001` and `CLIENT_URL=http://localhost:3000`, whereas `backend/src/config/env.ts` defaults to `PORT=5002` and `CLIENT_URL=http://localhost:3001` if unset (`scripts/dev.mjs` documents backend port `5002`):

| Variable | Description | Example / Default |
| :--- | :--- | :--- |
| `NODE_ENV` | Execution mode (`development`, `test`, `production`) | `development` |
| `PORT` | Backend Express + Socket.io port | `5002` (or `5001` per `.env.example`) |
| `CLIENT_URL` | Allowed frontend origin for CORS | `http://localhost:3001` (or `3000`) |
| `MONGO_URI` | MongoDB connection URI | `mongodb://127.0.0.1:27017/hms` |
| `USE_IN_MEMORY_DB` | Set `true` for temporary isolated in-memory MongoDB | `false` |
| `JWT_SECRET`, `JWT_EXPIRES_IN` | `>=32`-char JWT signing secret & lifetime | *(random secret)*, `7d` |
| `REDIS_URL` | Redis URL for BullMQ queues (optional) | `redis://127.0.0.1:6379` |
| `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `RAZORPAY_WEBHOOK_SECRET` | Razorpay credentials & webhook HMAC key | Test keys |
| `GEMINI_API_KEY` | Optional Google Gemini key for `/api/ai/triage` | Optional |

---

## How to Run Locally

```bash
cp backend/.env.example backend/.env
# Align PORT=5002 and CLIENT_URL=http://localhost:3000 in backend/.env if using scripts/dev.mjs
npm run dev
```

Or run individually:

```bash
npm --prefix backend run dev
npm --prefix frontend run dev
```

Verify health: `curl http://localhost:5002/health` (or matching `PORT`).

---

## Usage Examples & Real-World Scenarios

### Scenario 1: Concurrent Outpatient Booking Without Double-Booking

Two patients attempting to reserve the same specialist slot (`doctorId`, `date`, `startTime`) trigger unique index enforcement on `AppointmentSlot`: only the first transaction locks the slot as `LOCKED_PENDING_PAYMENT` (10-minute hold), while subsequent concurrent requests fail cleanly with conflict status instead of creating overlapping bookings.

```bash
# 1. Discover verified specialists & available slots
curl http://localhost:5002/api/doctors
curl "http://localhost:5002/api/availability/slots?doctorId=<DOCTOR_ID>&date=2026-11-15"

# 2. Authenticate as a PATIENT, then create an appointment slot lock
curl -X POST http://localhost:5002/api/appointments \
  -H "Authorization: Bearer <PATIENT_JWT>" \
  -H "Content-Type: application/json" \
  -d '{"doctorId":"<DOCTOR_ID>","slotId":"<SLOT_ID>","reason":"Follow-up consultation"}'
```

### Scenario 2: Live OPD Waiting Room & Digital Prescription Export

Upon arrival, receptionists or patients trigger queue check-in (`POST /api/queue/checkin`), broadcasting anonymized token transitions (`WAITING` → `CALLED` → `IN_CONSULTATION` → `COMPLETED`) via Socket.io to waiting-room screens (`GET /api/queue/public/:doctorId`). After consultation, the verified doctor issues a prescription (`POST /api/prescriptions`) that the patient downloads as a formatted PDF (`GET /api/prescriptions/:id/pdf`).

---

## Testing Instructions & Results

The repository contains 7 integration test suites in `backend/tests/` configured with `vitest.config.ts` and `mongodb-memory-server`:
- `auth.test.ts`
- `doctorVerification.test.ts`
- `concurrencyBooking.test.ts`
- `queueAndTokens.test.ts`
- `paymentWebhook.test.ts`
- `doctorConsultationWorkflow.test.ts`
- `completeWorkflow.test.ts`

Execute locally after installing backend dependencies:

```bash
npm --prefix backend test
```

*(Note: Automated test suites were inspected directly in `backend/tests/`, not re-executed in the documentation audit workspace because dependencies were not installed.)*

---

## Deployment Instructions

1. Build backend TypeScript & Next.js production bundles:
   ```bash
   npm run build
   ```
2. Provision MongoDB Atlas (`MONGO_URI`), optional Redis (`REDIS_URL`), production Razorpay secrets, strong `JWT_SECRET`, and `ENABLE_DEMO_LOGINS=false`.
3. Start services: `npm --prefix backend start` and `npm --prefix frontend start`.

---

## Security Considerations

- **JWT & Hashing:** Uses `bcryptjs` + signed JWTs + `zod` request validation + `helmet`.
- **Audit Observations from Source Inspection:**
  1. `backend/src/app.ts` currently returns `callback(null, true)` on non-matching origins in CORS (`origin` check permissive fallback for local development); tighten CORS whitelist rejection before public production deployment.
  2. `helmet({ contentSecurityPolicy: false })` currently disables CSP in `app.ts`; enable explicit CSP directives before production release.
  3. `backend/src/config/env.ts` contains development fallback defaults for `JWT_SECRET` and Razorpay secrets; ensure production environments explicitly override all secrets.
  4. Review `uploadRoutes.ts` / `uploadController.ts` before exposing file uploads publicly.

---

## Future Improvements

- Fail fast in `env.ts` if fallback secrets are used when `NODE_ENV=production`.
- Restrict CORS callback cleanly to `config.CLIENT_URL` in production and enable strict Helmet CSP headers.
- Align root `package.json` (`"ISC"`) with the root `LICENSE` (`MIT`) and standardize `.env.example` ports (`5002`) with `env.ts` & `scripts/dev.mjs`.

---

## Contribution Guidelines

1. Fork the repo and create a topic branch (`git checkout -b fix/your-update`).
2. Install dependencies and run `npm --prefix backend test` and `npm run build` before opening a Pull Request.
3. Never commit `.env` files, real Razorpay keys, or Gemini API tokens.

---

## License

Licensed under the **MIT License** — see [`LICENSE`](./LICENSE) (`Copyright (c) 2026 mohan5535`). *(Note: root `package.json` still lists `"ISC"` in metadata.)*

---

## Author

- **Mohan Mandal**
- GitHub: [@mohan5535](https://github.com/mohan5535)
