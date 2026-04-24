# 🌿 Sérénité – Luxury Spa Booking Platform

A modern, calming, and fully responsive spa booking platform built with **React + Tailwind CSS** (frontend) and **Node.js + Express + MongoDB** (backend).

---

## 📁 Project Structure

```
luxury-spa/
├── frontend/                  # React + Vite + Tailwind
│   ├── index.html
│   ├── vite.config.js
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   └── src/
│       ├── main.jsx
│       ├── App.jsx
│       ├── assets/styles/index.css
│       ├── components/
│       │   ├── layout/        # Navbar, Footer
│       │   ├── pages/         # HomePage, ServicesPage, BookingPage, ...
│       │   ├── services/      # ServiceCard
│       │   └── ui/            # TestimonialCarousel
│       └── utils/
│           └── api.js         # Axios API helpers
│
├── backend/                   # Node.js + Express + MongoDB
│   ├── .env.example
│   └── src/
│       ├── server.js
│       ├── models/            # User, Service, Booking
│       ├── routes/            # serviceRoutes, bookingRoutes, userRoutes
│       ├── controllers/       # Logic for each route
│       ├── middleware/        # errorHandler
│       └── utils/             # sendEmail
│
├── package.json               # Root workspace
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js v18+
- MongoDB Atlas account (free tier works)

### 1. Clone & Install

```bash
git clone <your-repo>
cd luxury-spa

# Install frontend deps
cd frontend && npm install && cd ..

# Install backend deps
cd backend && npm install && cd ..
```

### 2. Configure Environment

```bash
cd backend
cp .env.example .env
# Edit .env with your MongoDB URI and email credentials
```

### 3. Run Development Servers

```bash
# From root — runs both frontend and backend
npm run dev

# Or individually:
npm run dev:frontend   # http://localhost:3000
npm run dev:backend    # http://localhost:5000
```

---

## 🌐 Deployment

| Part     | Platform             |
|----------|----------------------|
| Frontend | Vercel or Netlify    |
| Backend  | Render or Railway    |
| Database | MongoDB Atlas        |

---

## 🔑 API Endpoints

### Services
| Method | Endpoint              | Description          |
|--------|-----------------------|----------------------|
| GET    | /api/services         | Get all services     |
| GET    | /api/services/:id     | Get single service   |
| POST   | /api/services         | Create service       |
| PUT    | /api/services/:id     | Update service       |
| DELETE | /api/services/:id     | Deactivate service   |

### Bookings
| Method | Endpoint                    | Description             |
|--------|-----------------------------|-------------------------|
| GET    | /api/bookings               | Get all bookings        |
| GET    | /api/bookings/availability  | Get available slots     |
| POST   | /api/bookings               | Create booking          |
| PATCH  | /api/bookings/:id           | Update booking status   |
| DELETE | /api/bookings/:id           | Delete booking          |

---

## 🎨 Design Tokens

| Token      | Value     |
|------------|-----------|
| Primary    | `#A8C3A0` |
| Secondary  | `#F5F1E9` |
| Accent     | `#D4AF37` |
| Text Dark  | `#2F2F2F` |
| Text Light | `#6B6B6B` |

---

## 💳 Optional Integrations
- **Paystack / Flutterwave** – payment processing
- **WhatsApp Chat Widget** – customer support
- **Nodemailer** – booking confirmation emails (already wired in)

---

## 📄 License
MIT
