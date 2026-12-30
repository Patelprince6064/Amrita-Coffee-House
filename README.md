# Amrita Coffee House

> A full-stack café & coffeehouse web application built with React, Vite, Express, and MongoDB—featuring an interactive menu, persistent shopping cart, Razorpay checkout, customer reviews, profile management with avatar uploads, and a role-protected admin dashboard.

![React](https://img.shields.io/badge/React-18.3-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8.0-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-%3E%3D18.0-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-5.2-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose_9-47A248?logo=mongodb&logoColor=white)

---

## Table of Contents

- [Highlights](#highlights)
- [Architecture](#architecture)
- [Payment & Order Flow](#payment--order-flow)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Available Scripts](#available-scripts)
- [API Reference](#api-reference)
- [Deployment](#deployment)
- [License](#license)

---

## Highlights

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>☕ Interactive Menu &amp; Cart</h3>
      <p>Browse categorized coffee and café offerings with popular highlights, paired with a slide-over <code>CartDrawer</code> backed by server-side persistence.</p>
    </td>
    <td width="50%" valign="top">
      <h3>💳 Razorpay Checkout</h3>
      <p>End-to-end payment order creation and HMAC-SHA256 signature verification before confirming customer orders in MongoDB.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🔐 Auth &amp; User Profiles</h3>
      <p>JWT-based authentication with <code>bcryptjs</code> password hashing, order history, and profile avatar uploads powered by Multer &amp; Cloudinary.</p>
    </td>
    <td width="50%" valign="top">
      <h3>🛠️ Admin Dashboard</h3>
      <p>Role-protected <code>/admin</code> workspace for full menu item CRUD operations and customer review moderation.</p>
    </td>
  </tr>
</table>

---

## Architecture

```mermaid
flowchart LR
    User["Customer / Admin Browser"] -->|HTTPS / REST| Client["React + Vite Client (Tailwind, Framer Motion)"]
    Client -->|Axios + JWT| API["Express 5 API Server (Node.js)"]

    subgraph Backend["Server Modules (/api)"]
        Auth["/auth & /cart"]
        Menu["/menu & /reviews"]
        Orders["/orders & /payment"]
    end

    API --> Backend
    Backend -->|Mongoose ODM| DB[("MongoDB")]
    Auth -->|Multer Upload| Cloud["Cloudinary Media Storage"]
    Orders -->|Order & Signature Verify| RZP["Razorpay Gateway"]
```

---

## Payment & Order Flow

```mermaid
sequenceDiagram
    actor U as Customer
    participant C as React Client
    participant S as Express API
    participant R as Razorpay
    participant DB as MongoDB

    U->>C: Click Checkout in CartDrawer
    C->>S: POST /api/payment/create-order (JWT)
    S->>R: Create Razorpay Order
    R-->>S: razorpay_order_id
    S-->>C: Order details + Key ID
    C->>R: Open Razorpay Checkout Modal
    R-->>C: payment_id, order_id, signature
    C->>S: POST /api/payment/verify (JWT)
    S->>S: Verify HMAC-SHA256 signature
    S->>DB: Save Order & Clear Cart
    DB-->>S: Confirmed Order
    S-->>C: Payment & Order Confirmed
```

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 18, Vite, React Router v7, Tailwind CSS, Framer Motion, Axios, Lucide React, React Icons, React Hot Toast |
| **Backend** | Node.js (>= 18), Express 5, Mongoose (MongoDB), JSON Web Tokens (`jsonwebtoken`), `bcryptjs`, CORS, `dotenv` |
| **Media & Storage** | Cloudinary, Multer |
| **Payments** | Razorpay |
| **Hosting** | Render (configured via `render.yaml` for the API) |

---

## Project Structure

```text
Amrita Coffee House/
├── client/                     # React + Vite frontend
│   ├── public/                 # Static public assets
│   └── src/
│       ├── assets/             # Local images and icons
│       ├── components/         # Navbar, Footer, CartDrawer, MenuCard, Preloader, CustomCursor, WhatsAppButton
│       ├── context/            # AuthContext & CartContext providers
│       ├── pages/              # Home, Menu, About, Contact, Login, Signup, Profile, AdminDashboard
│       ├── services/           # API base URL configuration (api.js)
│       ├── App.jsx             # Application routes & protected route guards
│       └── main.jsx            # React DOM entry point
├── server/                     # Express + MongoDB backend
│   ├── config/                 # Database (db.js), Cloudinary (cloudinary.js), and Multer (upload.js) setup
│   ├── controllers/            # Business logic (auth, cart, menu, order, payment, review)
│   ├── middleware/             # JWT verification & role authorization (auth.js)
│   ├── models/                 # Mongoose schemas (User, MenuItem, Cart, Order, Review)
│   ├── routes/                 # REST API route definitions
│   ├── seed.js                 # Initial menu seed script
│   └── server.js               # Express server entry point
├── package.json                # Root workspace scripts
└── render.yaml                 # Render web service blueprint
```

---

## Getting Started

### Prerequisites

- **Node.js** `>= 18.0.0` and **npm**
- **MongoDB** (local instance or [MongoDB Atlas](https://www.mongodb.com/atlas))
- **Cloudinary** account (for avatar/image uploads)
- **Razorpay** account (API Key ID & Key Secret for checkout)

### Installation

Install dependencies for the root, client, and server:

```bash
npm install
npm install --prefix client
npm install --prefix server
```

### Environment Variables

#### Backend (`server/.env`)

| Variable | Description | Example / Default |
| --- | --- | --- |
| `NODE_ENV` | Runtime environment | `development` |
| `PORT` | Port the API server listens on | `5000` |
| `MONGO_URI` | MongoDB connection string | `mongodb+srv://...` |
| `JWT_SECRET` | Secret key used to sign JWT tokens | `your_jwt_secret` |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name | `your_cloud_name` |
| `CLOUDINARY_API_KEY` | Cloudinary API key | `your_api_key` |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret | `your_api_secret` |
| `RAZORPAY_KEY_ID` | Razorpay key ID | `rzp_test_...` |
| `RAZORPAY_KEY_SECRET` | Razorpay key secret | `your_razorpay_secret` |

#### Frontend (`client/.env`)

Optional for local development; defaults to `http://localhost:5000/api`:

| Variable | Description | Default |
| --- | --- | --- |
| `VITE_API_URL` | Base URL of the backend API | `http://localhost:5000/api` |

### Database Seeding

Populate the database with initial menu items:

```bash
node server/seed.js
```

### Running Locally

Start the backend and frontend servers in separate terminals from the project root:

```bash
# Terminal 1 — Start Express API (nodemon)
npm run start-server

# Terminal 2 — Start Vite dev server
npm run start-client
```

- **Frontend:** `http://localhost:5173`
- **Backend API:** `http://localhost:5000`

---

## Available Scripts

| Scope | Command | Description |
| --- | --- | --- |
| Root | `npm run start-server` | Starts the backend in watch mode (`nodemon server.js`) |
| Root | `npm run start-client` | Starts the frontend Vite dev server |
| Root | `npm run build` | Builds the frontend production bundle |
| Server | `npm start` | Starts the backend in production (`node server.js`) |
| Server | `npm run dev` | Starts the backend with `nodemon` |
| Client | `npm run dev` | Starts Vite dev server |
| Client | `npm run build` | Outputs production build to `client/dist` |
| Client | `npm run preview` | Previews the production build locally |

---

## API Reference

All routes are mounted under `/api`. Protected routes require a valid `Authorization: Bearer <token>` header.

### Authentication (`/api/auth`)

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `POST` | `/api/auth/register` | Public | Register a new user account |
| `POST` | `/api/auth/login` | Public | Authenticate user and return JWT |
| `GET` | `/api/auth/me` | Private | Get the authenticated user's profile |
| `PUT` | `/api/auth/me` | Private | Update profile details and avatar (`multipart/form-data`, field: `avatar`) |

### Menu (`/api/menu`)

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `GET` | `/api/menu` | Public | List all menu items |
| `GET` | `/api/menu/:id` | Public | Get a single menu item by ID |
| `POST` | `/api/menu` | Admin | Create a new menu item |
| `PUT` | `/api/menu/:id` | Admin | Update an existing menu item |
| `DELETE` | `/api/menu/:id` | Admin | Delete a menu item |

### Cart (`/api/cart`)

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `GET` | `/api/cart` | Private | Get the current user's cart |
| `POST` | `/api/cart` | Private | Add an item to the cart |
| `PUT` | `/api/cart/:itemId` | Private | Update item quantity in the cart |
| `DELETE` | `/api/cart/:itemId` | Private | Remove an item from the cart |

### Orders (`/api/orders`)

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `POST` | `/api/orders` | Private | Place a new order |
| `GET` | `/api/orders` | Private | Get orders for the authenticated user |

### Payments (`/api/payment`)

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `POST` | `/api/payment/create-order` | Private | Create a Razorpay payment order |
| `POST` | `/api/payment/verify` | Private | Verify Razorpay payment signature |

### Reviews (`/api/reviews`)

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `GET` | `/api/reviews` | Public | Fetch approved customer reviews |
| `POST` | `/api/reviews` | Private | Submit a new review |
| `GET` | `/api/reviews/admin` | Admin | Fetch all reviews for moderation |
| `PUT` | `/api/reviews/:id` | Admin | Update a review's approval status |

---

## Deployment

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🚀 Backend (Render)</h3>
      <p>Configured via <code>render.yaml</code> to deploy <code>amrita-coffee-house-api</code> from <code>server/</code> using <code>node server.js</code>. Set <code>MONGO_URI</code>, <code>JWT_SECRET</code>, <code>CLOUDINARY_*</code>, and <code>RAZORPAY_*</code> in your Render environment settings.</p>
    </td>
    <td width="50%" valign="top">
      <h3>🌐 Frontend (Static Hosting)</h3>
      <p>Run <code>npm run build</code> and deploy <code>client/dist</code> to Vercel, Netlify, Cloudflare Pages, or Render Static Sites with <code>VITE_API_URL</code> pointing to your live API URL.</p>
    </td>
  </tr>
</table>

---

## License

This project is licensed under the **ISC** License.
