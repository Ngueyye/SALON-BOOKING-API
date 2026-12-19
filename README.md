# SALON-BOOKING-API
Backend rest API for booking nail and lash appioniments,with JWT auth,email notifications,and AI -generated aftercare tips.
# Salon Booking API

A backend REST API that lets clients book nail and lash appointments online and lets salon admins manage services and bookings. It prevents double bookings, sends email confirmations, and uses an AI service to generate friendly reminders and aftercare tips.

> **Status:** In development

## Features

- **Authentication:** register and log in with JWT, with client and admin roles
- **Services management:** admins create, update, and delete services with price and duration
- **Booking engine:** view available time slots, book, reschedule, and cancel; overlapping bookings are rejected
- **Email notifications:** confirmation and cancellation emails through Resend
- **AI-generated tips:** reminders and aftercare advice through the Groq API
- **Validation and error handling:** validated inputs and consistent error responses

## Tech Stack

| Area | Technology |
|------|------------|
| Runtime / Framework | Node.js with Express |
| Database | MongoDB with Mongoose |
| Authentication | JWT and bcrypt |
| Email service | Resend |
| AI service | Groq API |
| Tools | dotenv, Git and GitHub, Postman |

## Getting Started

### Prerequisites

- Node.js (v18 or later)
- MongoDB (local install or a MongoDB Atlas account)
- A Resend API key and a Groq API key

### Installation

```bash
git clone https://github.com/YOUR-USERNAME/salon-booking-api.git
cd salon-booking-api
npm install
npm run dev
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/auth/register | Create a new account |
| POST | /api/auth/login | Log in and receive a JWT |
| GET | /api/services | List all services |
| POST | /api/services | Create a service (admin only) |
| GET | /api/appointments/available | View available time slots for a service and date |
| POST | /api/appointments | Book an appointment |
| GET | /api/appointments/me | View my appointments |
| PATCH | /api/appointments/:id | Reschedule or cancel an appointment |
| GET | /api/appointments/:id/tips | Get AI-generated aftercare tips |

Example requests and responses: _to be added as endpoints are built._

## Database Design (MongoDB collections)

| Collection | Main fields |
|------------|-------------|
| users | name, email, passwordHash, role, createdAt |
| services | name, description, price, durationMinutes |
| appointments | userId, serviceId, startTime, endTime, status, notes, createdAt |
| notifications | appointmentId, type, message, sentAt |

## Folder Structure

```
salon-booking-api/
├── src/
│   ├── routes/
│   ├── controllers/
│   ├── services/
│   ├── models/
│   └── middleware/
├── .gitignore
├── package.json
└── README.md
```

## Security

- Passwords hashed with bcrypt
- Routes protected with JWT and role checks
- Input validation on all requests

## Author

Adole Ngueyye
