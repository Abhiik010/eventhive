# EventHive — Full-Stack Event Ticketing & Booking Platform

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-Vite-61DAFB?logo=react&logoColor=black)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-UI-06B6D4?logo=tailwindcss&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-SQLite-D71F00)

EventHive is an end-to-end event discovery, ticketing, and seat-booking web application built by **Abhishek Kanojia**. It combines a modular **FastAPI + SQLAlchemy** REST API with a responsive **React (Vite) + Tailwind CSS** single-page frontend.

---

## Core Capabilities

- **Dual-Mode Authentication & OTP Verification:** Supports mobile OTP registration synchronized with user-defined passwords, email/mobile password login, bcrypt/passlib credential hashing, and JWT bearer authentication.
- **Event Discovery & Live Filtering:** Browse upcoming concerts, conferences, and experiences with category/search filtering and detailed event views.
- **Interactive Ticket Checkout & Promo Codes:** Reserve tickets through a multi-step booking modal with dynamic quantity selection, promo code validation, and instant price recalculation.
- **User Dashboard & Profile Management:** Dedicated views for **My Bookings** (ticket history and booking status) and **Profile** (account details and identity overview).
- **Admin & Organizer Controls:** Manage event listings, ticket inventory, and promotional discounts from a protected **Admin** panel.

---

## Architecture & Directory Layout

- **backend/app/main.py** — FastAPI application factory, CORS middleware, router mounting, and startup database initialization.
- **backend/app/api/routers/** — Modular route handlers for authentication, events, ticket bookings, and promo code validation.
- **backend/app/schemas/** — Pydantic request/response contracts with strict field validation.
- **backend/app/services/** — Decoupled business logic for user authentication (uth_service.py), OTP generation/verification (otp_service.py), and booking workflows.
- **frontend/src/api/** — Centralized HTTP client and typed API endpoint wrappers.
- **frontend/src/components/** — Reusable UI primitives and the interactive ticket booking modal (BookModal.jsx).
- **frontend/src/pages/** — Route-level views (EventsPage, AuthPages, MyBookingsPage, ProfilePage, AdminPage).
- **docs/** — Project specifications, architecture notes, and developer guides.

---

## API Endpoints Overview

| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :--- |
| POST | /api/auth/send-otp | Generate and dispatch a 6-digit verification OTP | No |
| POST | /api/auth/register | Verify OTP and create user account with password | No |
| POST | /api/auth/login | Authenticate via email or mobile number and return JWT | No |
| GET | /api/events | List all published events with filtering | No |
| POST | /api/promo/validate | Validate promo code and compute discount | Yes |
| POST | /api/bookings | Create a new ticket booking | Yes |
| GET | /api/bookings/me | Retrieve authenticated user's booking history | Yes |

---

## Local Development Setup

### Prerequisites
- Python 3.12+
- Node.js 18+ and npm

### 1. Start the FastAPI Backend
1. Open PowerShell and navigate to ackend/.
2. Create and activate a virtual environment: python -m venv .venv followed by .\.venv\Scripts\Activate.ps1.
3. Install dependencies: pip install -r requirements.txt.
4. Launch the API server: python -m uvicorn app.main:create_app --factory --reload.
5. API runs at http://127.0.0.1:8000 and interactive Swagger docs are available at http://127.0.0.1:8000/docs.

### 2. Start the React Frontend
1. Open a second PowerShell terminal and navigate to rontend/.
2. Install packages: 
pm install.
3. Launch the Vite dev server: 
pm run dev.
4. Web application runs at http://localhost:5173.

---

## Engineering Highlights & Roadmap

- **Current Implementation:** Clean separation between API routers, Pydantic schemas, and service classes; local SQLite persistence (eventhive.db) excluded from Git tracking via .gitignore.
- **Planned Enhancements:**
  - Migrate OTP storage from in-memory dictionaries to Redis or a TTL-indexed database table for horizontal multi-worker scaling.
  - Add automated pytest and React Testing Library suites for authentication, OTP expiry, and booking concurrency edge cases.
  - Containerize frontend and backend services with Docker for cloud deployment on Vercel and Render.

---

## Author

**Abhishek Kanojia** — [GitHub (@Abhiik010)](https://github.com/Abhiik010)
