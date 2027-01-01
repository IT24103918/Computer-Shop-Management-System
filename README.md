# Computer Shop Management System

Full-stack Computer Shop Management System built with **React**, **Node.js**, **Express.js**, and **MongoDB**, featuring order processing, customer management, inventory management, supplier portals, warranty claims, finance tracking, AI assistance, and secure JWT authentication.

## Project Structure

```text
Computer-Shop-Management-System/
├── backend/     # Node.js, Express 5, MongoDB (Mongoose) API server
└── frontend/    # React 19, Vite, Tailwind CSS v4 client application
```

## Getting Started

### Prerequisites

- Node.js (v18+ recommended)
- MongoDB connection URI
- Backend environment variables configured in `backend/.env`

### Backend Setup

```bash
cd backend
npm install
npm start
```

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

Configure `frontend/.env` as needed (default: `VITE_API_URI="http://localhost:3000"`).

## Scripts

### Backend (`backend/package.json`)
- `npm start` — Start the Express server with nodemon

### Frontend (`frontend/package.json`)
- `npm run dev` — Start the Vite development server
- `npm run build` — Build for production
- `npm run lint` — Run ESLint
- `npm run preview` — Preview the production build
