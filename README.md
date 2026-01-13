# ReadTrack

ReadTrack is a personal book-tracking app with a Node/Express backend and a React frontend. This repository contains both `backend` and `frontend` folders.

## Features
- User auth (register, login)
- Book listing and details
- Reviews and ratings
- Personal shelves / reading lists
- Admin pages for managing books and users

## Quick start

Prerequisites: Node.js (16+), npm or yarn, MongoDB (or a MongoDB cloud URI).

1. Backend

```bash
cd backend
npm install
# create a .env with MONGO_URI, JWT_SECRET, and any email settings
npm start
```

2. Frontend

```bash
cd frontend
npm install
npm start
```

Open the frontend at http://localhost:3000 and the backend at the port configured in `backend` (commonly 5000).

## Environment variables
Create a `.env` file in `backend` with at least:

- `MONGO_URI` — MongoDB connection string
- `JWT_SECRET` — secret for signing tokens
- (optional) email provider credentials for user emails

## Contributing
- Fork, create a feature branch, open a pull request.

## License
This project does not include a license file. Add a license if you plan to open-source it.
