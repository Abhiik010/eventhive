# EventHive — Event Ticketing & Booking Platform

EventHive is a full-stack event discovery, ticketing, and booking web application built with **FastAPI**, **SQLAlchemy**, **React (Vite)**, and **Tailwind CSS**.

## Key Features

- **Authentication & OTP Verification:** Mobile OTP registration workflow paired with email/mobile + password login, hashed credentials, and JWT session handling.
- **Event Discovery & Booking:** Browse live events, apply promo codes at checkout, and reserve tickets through an interactive booking modal.
- **User Dashboard & Profile:** View booking history (My Bookings), manage account details (Profile), and access organizer/admin controls (Admin).
- **Responsive UI:** Built with React, Vite, and Tailwind CSS with form validation and show/hide password controls.

## Tech Stack

- **Backend:** Python 3.12, FastAPI, SQLAlchemy, SQLite (eventhive.db), Pydantic, JWT
- **Frontend:** React, Vite, Tailwind CSS, JavaScript (ES6+)

## Project Structure

- backend/app/api/routers/ — Auth, events, bookings, and promo endpoints
- backend/app/schemas/ — Pydantic request/response models
- backend/app/services/ — Auth and OTP business logic
- backend/app/main.py — FastAPI application factory
- frontend/src/api/ — API client and endpoint wrappers
- frontend/src/components/ — Booking modal and UI primitives
- frontend/src/pages/ — Events, Auth, MyBookings, Profile, and Admin pages

## Local Setup

1. **Backend (FastAPI):** Navigate to backend/, create and activate a virtual environment (.venv), install dependencies with pip install -r requirements.txt, and start the server with python -m uvicorn app.main:create_app --factory --reload (runs on http://127.0.0.1:8000).
2. **Frontend (React + Vite):** Navigate to frontend/, install packages with npm install, and run npm run dev (runs on http://localhost:5173).

## Future Improvements

- Persist OTP verification codes in Redis or a TTL-indexed database table for multi-worker deployments.
- Add automated integration tests covering registration, OTP verification, login, and promo code validation.
- Containerize backend and frontend services for cloud deployment.
