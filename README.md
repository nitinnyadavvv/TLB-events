
# TLB Kids Events Platform

A BookMyShow-style web platform built exclusively for children’s events, enabling parents to discover and book events, event partners to create and manage events, and admins to oversee platform operations, approvals, and finances.

---

## Overview / Description

TLB Kids Events Platform is a global event discovery, booking, and management system designed specifically for kids’ activities such as shows, classes, parks, and competitions. The platform supports three major user roles—Parents/Users, Event Partners, and Admins—and is delivered in two phases: MVP and Full-Fledged Version.

---

## Table of Contents
- [Features](#features)
- [Screenshots](#screenshots)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Configuration](#configuration)
- [Contributing](#contributing)
- [License](#license)

---

## Features

### Parents / Users (MVP)
- 👤 Secure user registration with email/mobile OTP
- 👶 Child profile management (age-based event discovery)
- 🔍 Event browsing, search, filters, and sorting
- 📍 Location-based trending and featured events
- 🎟️ Ticket booking with seat hold timer
- 💳 Secure payments via Razorpay
- 📄 Auto-generated GST invoices
- 📧 Email & SMS booking confirmations
- 🎫 QR code–based digital tickets
- ⭐ Event ratings and reviews
- 🧾 Booking history and refund tracking

### Event Partners (MVP)
- 📝 Partner registration with document verification
- 🏷️ Verified partner profiles with badges
- 🗓️ Event creation and submission workflow
- 📸 Media uploads (event images & banners)
- 💰 Pricing, discounts, and refund policies
- 📊 Booking, revenue, and settlement tracking
- 📥 Participant list export (CSV/Excel)
- 📈 Basic analytics and performance insights

### Admin Panel (MVP)
- 🧠 Super Admin dashboard with real-time metrics
- ✅ Partner and event approval workflows
- 👥 Role-based admin management
- 💵 Commission and payout management
- 🎟️ Booking and transaction monitoring
- 🎯 Coupon and marketing campaign management
- 🧑‍💻 User and partner account management
- 📊 Analytics and report exports

---

## Screenshots

Screenshots will be added here once UI stabilization is complete.

```text
docs/screenshots/
├── homepage.png
├── event-details.png
├── booking-flow.png
├── partner-dashboard.png
└── admin-dashboard.png
````

---

## Tech Stack

* **Frontend:** React.js, Tailwind CSS
* **Backend:** Node.js / Express (API-based architecture)
* **Database:** MongoDB
* **Payments:** Razorpay
* **Maps:** Google Maps API
* **Authentication:** OTP-based login (Email & SMS)
* **Notifications:** Email & SMS services
* **Storage:** Cloud object storage for media & documents

---

## Getting Started

### Prerequisites

* Node.js 18+
* MongoDB
* Razorpay account (test/live keys)
* Google Maps API key
* SMTP / SMS gateway credentials

### Backend Setup

```bash
git clone https://github.com/your-org/tlb-events-platform.git
cd backend
npm install
cp .env.example .env
npm run dev
```

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

---

## Configuration

Create a `.env` file in the backend root directory:

```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/tlb_events
JWT_SECRET=your_jwt_secret

RAZORPAY_KEY_ID=your_key_id
RAZORPAY_KEY_SECRET=your_key_secret

GOOGLE_MAPS_API_KEY=your_google_maps_key

SMTP_HOST=smtp.example.com
SMTP_USER=your_email
SMTP_PASS=your_password

SMS_PROVIDER_API_KEY=your_sms_api_key
```

---

## Usage

Once the application is running:

* Parent Portal:
  `http://localhost:3000`

* Partner Dashboard:
  `http://localhost:3000/partner`

* Admin Panel:
  `http://localhost:3000/admin`

### Typical Flow

1. Parents browse and book kids’ events
2. Event partners submit events for approval
3. Admins approve partners/events and manage payouts
4. Tickets are issued digitally with QR codes

---

## Contributing

Pull requests are welcome.

1. Fork the repository
2. Create a feature branch
3. Commit changes with clear messages
4. Open a Pull Request with proper description

Please ensure all changes are tested before submission.

---

## License

This project is proprietary software developed for **TLB Events** by **Relu Consultancy**.
Unauthorized distribution or reuse is not permitted without written approval.

---

## Contact / Credits

**Client:** TLB Events
**Development Partner:** Relu Consultancy

**Project Manager:**
Mohit Yadav – [mohityadav@reluconsultancy.in](mailto:mohityadav@reluconsultancy.in)

**Support:**
[support@TLBevents.com](mailto:support@TLBevents.com)

