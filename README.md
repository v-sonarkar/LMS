# LMS Full Stack

A full-stack Learning Management System (LMS) project with:

- **Client**: React + Vite (`client/`)
- **Server**: Node.js + Express + MongoDB (`server/`)
- Auth via Clerk, media via Cloudinary, and payments via Stripe.

## Project Structure

- `client/` – frontend application
- `server/` – backend API

## Prerequisites

- Node.js 18+
- npm
- MongoDB connection string
- Clerk account
- Cloudinary account
- Stripe account

## Environment Variables

### Client (`client/.env`)

```env
VITE_BACKEND_URL=http://localhost:5000
VITE_CURRENCY=USD
VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
```

### Server (`server/.env`)

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string

CLOUDINARY_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_SECRET_KEY=your_cloudinary_secret_key

CLERK_WEBHOOK_SECRET=your_clerk_webhook_secret

STRIPE_SECRET_KEY=your_stripe_secret_key
STRIPE_WEBHOOK_SECRET=your_stripe_webhook_secret

CURRENCY=USD
```

## Setup

Install dependencies for both apps:

```bash
cd client
npm install

cd ../server
npm install
```

## Run Locally

Start backend:

```bash
cd server
npm run server
```

Start frontend (new terminal):

```bash
cd client
npm run dev
```

- Frontend runs on Vite default URL (usually `http://localhost:5173`)
- Backend runs on `http://localhost:5000`

## Available Scripts

### Client

- `npm run dev` – start dev server
- `npm run build` – production build
- `npm run preview` – preview production build
- `npm run lint` – run ESLint

### Server

- `npm run server` – run with nodemon
- `npm start` – run with node

## Deployment

Both `client/` and `server/` include a `vercel.json` for deployment configuration.
