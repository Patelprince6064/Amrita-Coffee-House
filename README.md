# Amrita Coffee House

A full-stack web application for **Amrita Coffee House**, featuring an interactive menu, shopping cart, Razorpay checkout, user authentication, customer reviews, and an admin dashboard.

---

## Tech Stack

### Frontend (`client/`)
- **React 18** + **Vite**
- **React Router v7** for client-side routing
- **Tailwind CSS** for styling
- **Framer Motion** for animations
- **Axios** for API requests
- **Lucide React** & **React Icons** for icons
- **React Hot Toast** for notifications

### Backend (`server/`)
- **Node.js** (>= 18.0.0) & **Express 5**
- **MongoDB** with **Mongoose**
- **JWT (`jsonwebtoken`)** & **bcryptjs** for authentication and password hashing
- **Cloudinary** & **Multer** for image uploads
- **Razorpay** for payment processing

---

## Project Structure

```text
Amrita Coffee House/
├── client/                 # React + Vite frontend
│   ├── public/             # Static assets
│   └── src/
│       ├── assets/         # Images and SVGs
│       ├── components/     # Reusable UI components (Navbar, CartDrawer, MenuCard, etc.)
│       ├── context/        # AuthContext & CartContext
│       ├── pages/          # Home, Menu, About, Contact, Login, Signup, Profile, AdminDashboard
│       └── services/       # API configuration (api.js)
├── server/                 # Node.js + Express backend
│   ├── config/             # DB, Cloudinary, and Multer upload config
│   ├── controllers/        # Route handlers (auth, cart, menu, order, payment, review)
│   ├── middleware/         # JWT auth & role authorization middleware
│   ├── models/             # Mongoose schemas (User, MenuItem, Cart, Order, Review)
│   ├── routes/             # Express API routes
│   ├── seed.js             # Database seed script for initial menu items
│   └── server.js           # Express app entry point
├── package.json            # Root helper scripts
└── render.yaml             # Render deployment configuration for the API
```

---

## Features

- **Public Pages**: Home, Menu, About, Contact, Login, and Signup.
- **User Account & Cart**: JWT-based authentication, persistent cart drawer (`CartDrawer`), and user profile (`/profile`) with order history.
- **Payments**: Integrated Razorpay order creation and payment signature verification.
- **Admin Dashboard**: Role-protected `/admin` route for managing menu items and moderating customer reviews.
- **UX Enhancements**: Preloader, custom cursor, Framer Motion transitions, and a floating WhatsApp contact button.

---

## Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) (v18 or higher)
- [MongoDB](https://www.mongodb.com/) (local instance or MongoDB Atlas)
- [Cloudinary](https://cloudinary.com/) account (for media uploads)
- [Razorpay](https://razorpay.com/) account (for payment processing)

### 1. Install Dependencies

Install dependencies in the root, `client`, and `server` directories:

```bash
npm install
npm install --prefix client
npm install --prefix server
```

### 2. Environment Variables

Create a `.env` file in `server/`:

```env
NODE_ENV=development
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
```

Create a `.env` file in `client/` (optional for local development; defaults to `http://localhost:5000/api`):

```env
VITE_API_URL=http://localhost:5000/api
```

### 3. Seed the Database (Optional)

Populate the database with sample menu items:

```bash
node server/seed.js
```

### 4. Run the Application

From the root directory, start the backend and frontend in separate terminals:

```bash
# Start the backend server (runs nodemon server.js)
npm run start-server

# Start the frontend dev server (runs Vite)
npm run start-client
```

- Frontend: `http://localhost:5173`
- Backend API: `http://localhost:5000`

---

## Available Scripts

### Root (`package.json`)
- `npm run start-client` — Starts the Vite development server in `client/`
- `npm run start-server` — Starts the Express server with `nodemon` in `server/`
- `npm run build` — Builds the `client/` production bundle

### Server (`server/package.json`)
- `npm run dev` — Starts `server.js` with `nodemon`
- `npm start` — Starts `server.js` with `node`

### Client (`client/package.json`)
- `npm run dev` — Starts Vite dev server
- `npm run build` — Builds production assets to `client/dist`
- `npm run preview` — Previews the production build locally

---

## API Endpoints

| Prefix | Description |
| --- | --- |
| `/api/auth` | User registration, login, and current user profile (`/register`, `/login`, `/me`) |
| `/api/menu` | Menu item listing, details, and admin CRUD (`/`, `/:id`) |
| `/api/cart` | User cart management (`/`, `/:itemId`) |
| `/api/orders` | Order creation and retrieval (`/`) |
| `/api/payment` | Razorpay order creation and verification (`/create-order`, `/verify`) |
| `/api/reviews` | Customer reviews and admin moderation (`/`, `/admin`, `/:id`) |

---

## Deployment

`render.yaml` is included at the repository root to deploy the backend (`amrita-coffee-house-api`) as a Node web service on [Render](https://render.com/) using `server/` as the root directory. Set `MONGO_URI`, `JWT_SECRET`, and the Cloudinary/Razorpay environment variables in your hosting dashboard before deploying.
