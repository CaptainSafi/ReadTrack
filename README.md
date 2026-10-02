# ReadTrack: Book Tracking and Recommendation Web App

ReadTrack is a full-stack MERN app (MongoDB, Express, React, Node.js) for tracking what you read, discovering books and sharing reviews. Readers keep personal shelves, rate and review books, and get recommendations based on their favourite genres. Admins manage the catalogue and users.

## Features

**Readers**
- Register and log in with JWT authentication
- Email verification, plus password reset with emailed codes
- Search by title or author, filter by genre, sort the catalogue, and open detailed book pages
- Rate and review books, and like other readers' reviews
- Personal shelves and reading lists
- Personalised recommendations from your favourite genres, and "similar books" on every book page
- Profile page with editable details

**Admins**
- Create, edit and delete books
- View and remove users
- One-command script to create the first admin account

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React (Create React App), React Router, Context API, Axios |
| Backend | Node.js, Express |
| Database | MongoDB with Mongoose |
| Auth | JSON Web Tokens, bcrypt |
| Email | SMTP via Nodemailer |

## Project structure

```
ReadTrack/
├── backend/
│   ├── server.js
│   └── src/
│       ├── config/        MongoDB connection
│       ├── controllers/   auth, books, reviews, shelves, users
│       ├── middleware/    JWT auth and admin guards
│       ├── models/        User, Book, Review, ReadingList
│       ├── routes/
│       ├── scripts/       createAdmin.js
│       └── utils/         token generation, email sending
├── frontend/
│   └── src/
│       ├── api/           Axios client
│       ├── components/    Navbar, PrivateRoute, star rating, password rules
│       ├── context/       AuthContext
│       └── pages/         Home, Books, Book details, My Shelves, Profile, Admin pages
└── package.json           runs backend and frontend together
```

## Getting started

### Prerequisites
- Node.js 16 or newer
- MongoDB running locally, or a MongoDB Atlas connection string
- SMTP credentials if you want verification and reset emails to send

### 1. Install

```bash
npm install                     # root: installs the tool that runs both apps together
npm install --prefix backend
npm install --prefix frontend
```

### 2. Configure the backend

Create `backend/.env`:

```
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/readtrack
JWT_SECRET=replace-with-a-long-random-string

# Email (verification and password reset)
SMTP_HOST=
SMTP_PORT=587
SMTP_USER=
SMTP_PASS=
SMTP_FROM=

# Used by the create-admin script
ADMIN_NAME=Admin
ADMIN_EMAIL=
ADMIN_PASSWORD=
```

### 3. Create an admin account (optional)

```bash
npm run create-admin --prefix backend
```

### 4. Run

```bash
npm run dev
```

This starts the API on `http://localhost:5000` and the React app on `http://localhost:3000`. You can also run them separately with `npm run dev --prefix backend` and `npm start --prefix frontend`.

The frontend expects the API at `http://localhost:5000` (set in `frontend/src/api/apiClient.js`).

## API overview

| Method | Endpoint | Access |
|---|---|---|
| POST | `/api/auth/register`, `/api/auth/login` | Public |
| POST | `/api/auth/verify-email`, `/api/auth/resend-verification` | Public |
| POST | `/api/auth/forgot-password`, `/api/auth/verify-reset-code`, `/api/auth/reset-password` | Public |
| GET / PUT | `/api/auth/me` | Logged in |
| GET | `/api/books`, `/api/books/genres`, `/api/books/:id`, `/api/books/:id/similar` | Public |
| GET | `/api/books/me/recommended` | Logged in |
| POST / PUT / DELETE | `/api/books`, `/api/books/:id` | Admin |
| GET | `/api/reviews/book/:bookId` | Public |
| POST | `/api/reviews/book/:bookId`, `/api/reviews/:reviewId/like` | Logged in |
| DELETE | `/api/reviews/:reviewId` | Logged in |
| GET | `/api/shelves/my` | Logged in |
| POST / DELETE | `/api/shelves/:bookId` | Logged in |
| GET / DELETE | `/api/users`, `/api/users/:id` | Admin |

## Author

**Safiur Rahman Safi**, BSc in Computer Science and Engineering, BRAC University
GitHub: [@CaptainSafi](https://github.com/CaptainSafi)
