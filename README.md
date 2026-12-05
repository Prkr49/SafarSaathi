# SafarSaathi

SafarSaathi is a full-stack car rental platform with three dedicated modules — **User**, **Admin** and **Vendor**. It lets travellers discover and book vehicles, lets vendors list and manage their fleet, and gives admins a single dashboard to oversee bookings, vendors and vehicles end to end.

The project is split into two parts: a **Client** (React + Vite) and a **Backend** (Node.js + Express + MongoDB).

## Tech Stack

**Client:** React, JavaScript, Redux Toolkit, Material UI, Tailwind CSS, React Toast

**Server:** Express.js, MongoDB, Cloudinary, Nodemailer, Multer

**Deployment:** Deployed on AWS EC2 with Nginx as a reverse proxy, Cloudflare as the DNS resolver, and PM2 for uptime.

## Project Description

SafarSaathi is a full-scale car rental platform built around user, admin and vendor modules, designed to offer seamless vehicle booking, management and administration. It is built with modern technologies to ensure smooth and efficient operations, catering to each user role with distinct functionality.

**Key Features & Modules:**

**User Module:**

* View and Book Vehicles: Users can browse available vehicles and book them online.
* Profile Management: Users can view and edit their profiles and manage account settings.
* Order Management: View past and upcoming orders; users can only access their own bookings.
* Account Management: Users can sign up, sign in, delete their account and sign out seamlessly.
* Email Notifications: After booking a vehicle, users receive an email with the order details.

**Admin Module:**

* Booking Management: Admins can view and manage bookings, including booking details and statuses.
* Vendor Management: View and approve/reject vendors, as well as remove vendors from the platform.
* Vehicle Management: Admins can view, update and delete vehicle listings.
* User Management: Admins can remove users from the platform.

**Vendor Module:**

* Sign Up and Sign In: Separate sign-up and sign-in flow for vendors.
* Vehicle Listing: Vendors can add their vehicles for admin approval. Approved vehicles are listed on the site.
* Order Notifications: Vendors receive updates when users book their vehicles.

## Features & Implementations

* **JWT Authentication:** Access and refresh tokens secure the user, admin and vendor login flows.
* **Role-Based Access:** Protected routes and role-based access restrict access based on user role (Admin, User, Vendor).
* **Dynamic Location Selector:** The location picker dynamically updates pickup and drop-off options based on the user's location selection.
* **Search, Sort & Filter:** Enhanced search, filter and sort capabilities for seamless vehicle browsing and booking.
* **UI Built from Scratch:** Most of the UI is custom-built, including dynamic form validation using Zod and React Hook Form.
* **Google OAuth:** Quick and secure Google sign-up/sign-in.
* **Email Notifications:** Automated booking confirmation emails via Nodemailer.
* **Cloudinary Integration:** Handles image and video storage, reducing database load by optimizing media assets.
* **MongoDB:** Uses four main models with referencing for better data organization and retrieval.
* **Multer:** Handles file uploads for vehicles, including images and videos.
* **Version Control:** Git is used throughout for version control and backup.

## Getting Started

### Prerequisites

* Node.js (v18+ recommended)
* MongoDB database (local or Atlas)
* Cloudinary account (for media storage)

### Clone the repository

```bash
git clone https://github.com/Prkr49/SafarSaathi.git
cd SafarSaathi
```

### Install and run the backend

The backend dependencies and scripts live in the root `package.json`.

```bash
npm install
npm run dev
```

The API starts on `http://localhost:3000`.

### Install and run the client

```bash
cd client
npm install
npm run dev
```

The client starts on `http://localhost:5173`.

## Environment Variables

Create a `.env` file in the project root for the backend and a `.env` file inside `client/` for the frontend. These are git-ignored and must never be committed.

**Backend (`/.env`):**

```env
mongo_uri=your_mongodb_connection_string
ACCESS_TOKEN=your_jwt_access_token_secret
REFRESH_TOKEN=your_jwt_refresh_token_secret
CLOUD_NAME=your_cloudinary_cloud_name
API_KEY=your_cloudinary_api_key
API_SECRET=your_cloudinary_api_secret
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_SECRET=your_razorpay_secret
EMAIL_HOST=your_email_address
EMAIL_PASSWORD=your_email_app_password
```

**Client (`/client/.env`):**

```env
VITE_PRODUCTION_BACKEND_URL=http://localhost:3000
VITE_FIREBASE_API_KEY=your_firebase_api_key
RAZORPAY_KEY_ID=your_razorpay_key_id
```

## Project Structure

```text
SafarSaathi/
├── backend/
│   ├── controllers/   # user, admin and vendor controllers
│   ├── models/        # MongoDB models
│   ├── routes/        # Express route definitions
│   ├── services/      # shared business logic
│   ├── utils/         # cloudinary, multer, auth helpers
│   └── server.js      # Express app entry point
├── client/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/     # user, admin and vendor pages
│   │   ├── redux/     # store and slices
│   │   ├── hooks/
│   │   └── Assets/
│   └── vite.config.js
├── package.json
└── README.md
```

