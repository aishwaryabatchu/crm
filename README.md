# Lead Management CRM

A simple full-stack CRM for managing client leads generated from website contact forms.

## Tech Stack
- **Frontend:** React (Vite), React Router, Axios
- **Backend:** Node.js, Express
- **Database:** MongoDB (Mongoose)
- **Auth:** JWT-based admin authentication, bcrypt password hashing

## Features
- Public API endpoint to receive leads from any website contact form
- Lead listing with search, status filter, and pagination
- Lead status management: `new` → `contacted` → `converted` (or `lost`)
- Notes and follow-up dates per lead
- Secure admin login (JWT protected routes)
- Sample contact form HTML to test lead ingestion

## Project Structure
```
crm/
├── backend/
│   ├── config/db.js
│   ├── models/Admin.js
│   ├── models/Lead.js
│   ├── middleware/authMiddleware.js
│   ├── routes/authRoutes.js
│   ├── routes/leadRoutes.js
│   ├── server.js
│   ├── package.json
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── api/axios.js
│   │   ├── context/AuthContext.jsx
│   │   ├── components/ (Navbar, StatusBadge, LeadDetail, ProtectedRoute)
│   │   ├── pages/ (Login, Dashboard)
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── styles.css
│   ├── index.html
│   ├── vite.config.js
│   └── package.json
└── sample-contact-form/
    └── index.html
```

## Setup

### 1. Backend
```bash
cd backend
npm install
cp .env.example .env
# Edit .env: set MONGO_URI and JWT_SECRET
npm run dev
```
Server runs on `http://localhost:5000`.

### 2. Create an admin account
Send a one-time POST request (e.g. via curl or Postman):
```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Admin","email":"admin@example.com","password":"yourpassword"}'
```
Consider removing or protecting the `/register` route after creating your admin account in production.

### 3. Frontend
```bash
cd frontend
npm install
npm run dev
```
App runs on `http://localhost:5173`. Log in with the admin credentials created above.

### 4. Test lead ingestion
Open `sample-contact-form/index.html` in a browser (with the backend running) and submit the form. The lead will appear in the CRM dashboard.

## API Reference

### Public
- `POST /api/leads` — Create a lead `{ name, email, phone, message, source }`

### Auth
- `POST /api/auth/register` — Create admin account
- `POST /api/auth/login` — Returns JWT token
- `GET /api/auth/me` — Get current admin (requires Bearer token)

### Leads (require Bearer token)
- `GET /api/leads` — List leads (`?status=&source=&search=&page=&limit=`)
- `GET /api/leads/:id` — Get single lead
- `PUT /api/leads/:id` — Update lead details
- `PATCH /api/leads/:id/status` — Update status (`new`/`contacted`/`converted`/`lost`)
- `POST /api/leads/:id/notes` — Add a note `{ text, followUpDate }`
- `DELETE /api/leads/:id/notes/:noteId` — Delete a note
- `DELETE /api/leads/:id` — Delete a lead

## Security Notes
- Passwords hashed with bcrypt
- JWT expires per `JWT_EXPIRES_IN` (default 7 days)
- Lead creation endpoint is intentionally public for contact-form integration; consider adding rate-limiting/captcha in production
- Restrict CORS origins in `server.js` for production deployments

## License
MIT
