# 🌿 Sérénité – Luxury Spa Booking Platform

A modern, calming, and fully responsive spa booking platform built with **React + Vite + Tailwind CSS** (frontend) and **Node.js + Express + PostgreSQL** (backend).

---

## 📁 Project Structure

```
luxury-spa/
├── frontend/                  # React + Vite + Tailwind
│   ├── .env.local
│   ├── .env.production
│   ├── .env.example
│   ├── index.html
│   ├── vite.config.js
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   └── src/
│       ├── main.jsx
│       ├── App.jsx
│       ├── assets/
│       ├── utils/api.js       # Axios API helpers
│       └── index.css
│
├── backend/                   # Node.js + Express + PostgreSQL
│   ├── .env.example
│   ├── README.md
│   └── src/
│       ├── server.js
│       ├── db.js              # PostgreSQL setup
│       ├── models/ (deprecated - see controllers)
│       ├── routes/
│       ├── controllers/
│       ├── middleware/
│       └── utils/
│
├── package.json               # Workspace root
└── README.md
```

---

## 🚀 Local Development

### Prerequisites
- Node.js v18+
- PostgreSQL 12+ (or use Railway/Supabase)

### 1. Install Dependencies

```bash
npm install
```

This installs dependencies for both frontend and backend (monorepo setup).

### 2. Configure Backend Database

Update `backend/.env` (copy from `.env.example`):

```env
PORT=5000
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/luxury_spa
NODE_ENV=development
EMAIL_USER=your@gmail.com
EMAIL_PASS=your_app_password
```

### 3. Run Both Locally

```bash
npm run dev
```

Or run separately:
```bash
npm run dev:frontend    # React frontend on http://localhost:5173
npm run dev:backend     # Express API on http://localhost:5000
```

---

## 🚀 Deployment

### Backend (Railway)

1. **Create Railway Project**
   - Go to [railway.app](https://railway.app)
   - New Project → GitHub → Select `fifoolamide-blip/olaspabackend`

2. **Add PostgreSQL Database**
   - Click "Add" in the project
   - Select PostgreSQL
   - Railway auto-generates `DATABASE_URL`

3. **Set Environment Variables**
   ```
   NODE_ENV=production
   EMAIL_USER=your@gmail.com
   EMAIL_PASS=your_app_password
   ```
   (`DATABASE_URL` is auto-added by Railway)

4. **Deploy**
   - Railway automatically deploys when you push to GitHub
   - Get your backend URL from Railway settings

### Frontend (Vercel)

1. **Deploy from GitHub**
   - Go to [vercel.com](https://vercel.com)
   - Import → Select your repo → Select GitHub
   - Root directory: `frontend`
   - Continue

2. **Add Environment Variable**
   - In Vercel settings, add:
   ```
   VITE_API_BASE_URL=https://your-railway-backend-url.railway.app/api
   ```
   (Replace with actual Railway backend URL)

3. **Deploy**
   - Click "Deploy"

---

## 📡 API Endpoints

**Base URL (local):** `http://localhost:5000/api`

### Services
- `GET /api/services` - Get all active services
- `GET /api/services/:id` - Get service by ID
- `POST /api/services` - Create service
- `PUT /api/services/:id` - Update service
- `DELETE /api/services/:id` - Deactivate service

### Bookings
- `GET /api/bookings` - Get all bookings
- `GET /api/bookings/availability?service_id=&date=` - Get available time slots
- `POST /api/bookings` - Create booking
- `PATCH /api/bookings/:id` - Update booking status
- `DELETE /api/bookings/:id` - Delete booking

### Users
- `GET /api/users` - Get all users
- `POST /api/users` - Create user

---

## 🔧 Tech Stack

- **Frontend:** React 19, Vite, Tailwind CSS, Axios
- **Backend:** Node.js, Express, PostgreSQL
- **Hosting:** Vercel (frontend), Railway (backend)

---

## 📝 Notes

- The backend automatically creates tables on startup
- Confirmation emails are sent via Nodemailer
- Frontend uses Vite environment variables (prefix: `VITE_`)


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
