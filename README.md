# BookMyShow Onrender Deployment 

Production deployment repository for the **BookMyShow Capstone** full-stack movie ticket booking platform. This repository packages the compiled React 18 production build (`client/build`) alongside the Node.js and Express.js backend so the entire application runs as a **single Render Web Service** on a unified origin.

* **Source Code Repository:** [anupthakare/bookmyshow-capstone](https://github.com/anupthakare/bookmyshow-capstone)

## Architecture Overview

* **Unified Origin Serving:** Express serves the static React SPA (`client/build`) and handles all `/api/*` REST routes from the same Render Web Service, eliminating cross-origin CORS issues in production.

* **Role-Based Workflows:** Supports **Customers** (`user`), **Theatre Partners** (`partner`), and **Administrators** (`admin`) with JWT authentication, 120-seat auditorium selection, Stripe PaymentIntents checkout, and Nodemailer HTML email notifications (`otp.html` and `ticketTemplate.html`).

* **Security Middleware:** Enforces HTTP security headers (`helmet`), API rate limiting (`express-rate-limit`), NoSQL operator sanitization (`express-mongo-sanitize`), and Bcrypt password hashing.

> **Note:** The live Render URL along with `user`, `partner`, and `admin` demo credentials can be shared on request. Public registration (`/register`) assigns the `user` role by default for security. `partner` and `admin` roles are assigned directly in the MongoDB `users` collection.

## Tech Stack

| Layer | Technologies | 
| ----- | ----- | 
| **Frontend (Pre-Built SPA)** | React 18, React Router DOM v6, Redux Toolkit, Ant Design 5, Axios, Moment.js, React-Stripe-Checkout | 
| **Backend (`Express`)** | Node.js, Express.js, Mongoose ODM, MongoDB Atlas, JSON Web Token (JWT), Bcrypt, Stripe SDK, Nodemailer | 
| **Security Middleware** | Helmet, Express-Rate-Limit, Express-Mongo-Sanitize, CORS | 
| **Hosting & CI/CD** | Render (Single Web Service) triggered from GitHub | 

## API Endpoints

| Route Group | Method & Endpoint | Auth | Description | 
| ----- | ----- | ----- | ----- | 
| **Users** | `POST /api/user/register` | Public | Register a new user (Bcrypt hashed password) | 
| **Users** | `POST /api/user/login` | Public | Authenticate user and return 1-day JWT | 
| **Users** | `GET /api/user/get-current-user` | JWT | Fetch authenticated user profile | 
| **Users** | `PATCH /api/user/forgot-password` | Public | Generate and email 5-minute OTP | 
| **Users** | `PATCH /api/user/reset-password` | Public | Verify OTP and update password | 
| **Movies** | `GET /api/movie/get-all` | Public | Fetch all movies | 
| **Movies** | `GET /api/movie/get/:id` | Public | Fetch single movie by ID | 
| **Movies** | `POST /api/movie/add` | Admin UI | Add a new movie | 
| **Movies** | `PUT /api/movie/update` | Admin UI | Update movie details | 
| **Movies** | `PUT /api/movie/delete` | Admin UI | Delete a movie | 
| **Theatres** | `GET /api/theatre/get-all` | Admin UI | Fetch all theatres with owner info | 
| **Theatres** | `POST /api/theatre/add` | Partner UI | Register a new theatre (`isActive: false`) | 
| **Theatres** | `POST /api/theatre/get-all-theatre-by-owner` | Partner UI | Fetch theatres owned by a partner | 
| **Theatres** | `PUT /api/theatre/update` | Admin/Partner | Update theatre or toggle approval status | 
| **Theatres** | `PUT /api/theatre/delete` | Partner UI | Delete a theatre | 
| **Shows** | `POST /api/show/add` | Partner UI | Schedule a new show | 
| **Shows** | `POST /api/show/get-all-shows-by-theatre` | Partner UI | List shows for a theatre | 
| **Shows** | `PUT /api/show/update` | Partner UI | Update show details | 
| **Shows** | `PUT /api/show/delete` | Partner UI | Delete a show | 
| **Shows** | `POST /api/show/get-all-theatres-by-movie` | Public | Get theatres and shows for a movie & date | 
| **Shows** | `POST /api/show/get-show-by-id` | Public | Get show details with movie & theatre | 
| **Bookings** | `POST /api/booking/make-payment` | JWT | Create Stripe Customer & PaymentIntent | 
| **Bookings** | `POST /api/booking/book-show` | JWT | Persist booking, update `bookedSeats`, send e-ticket | 
| **Bookings** | `GET /api/booking/all-booking-by-user` | JWT | Fetch booking history for the logged-in user | 

## Render Deployment Setup

### 1. Service Configuration

* **Service Type:** Web Service (Node.js)

* **Build Command:** `npm install`

* **Start Command:** `node app.js`

### 2. Environment Variables

Configure the following environment variables in the Render dashboard (or in a local `.env` file when testing):

```
PORT=8082
DB_URL=your_mongodb_atlas_connection_string
JWT_SECRET_KEY=your_jwt_secret
STRIPE_SECRET_KEY=your_stripe_secret_key
MAIL_USER=your_gmail_address
MAIL_PASSWORD=your_gmail_app_password

```

## Running Locally

```
git clone https://github.com/anupthakare/bookmyshow-deploy.git
cd bookmyshow-deploy
npm install
node app.js

```

Once running, open `http://localhost:8082` in your browser to access the bundled React frontend and `/api/*` endpoints from the same server.
