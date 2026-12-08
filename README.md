# Chatly

Chatly is a real-time chat application built with the MERN stack. It includes a React client and an Express/MongoDB API, with Socket.IO powering live communication.

## Features

- Create an account and sign in
- Browse users and start conversations
- Send and receive messages in real time
- See which users are online
- Upload and share images
- Persist users and messages in MongoDB

## Tech stack

- **Frontend:** React, Vite, Redux Toolkit, React Router, Tailwind CSS, DaisyUI
- **Backend:** Node.js, Express, MongoDB, Mongoose
- **Real-time communication:** Socket.IO
- **Authentication:** JSON Web Tokens and bcrypt
- **Image storage:** Cloudinary

## Prerequisites

- Node.js (LTS recommended) and npm
- A MongoDB database (local or MongoDB Atlas)
- A Cloudinary account for image uploads

## Getting started

Clone the repository and install dependencies for both applications:

```bash
git clone https://github.com/guptaAbhay02/Chatly.git
cd Chatly

cd backend
npm install
cd ../frontend
npm install
```

### Configure the backend

Create a local environment file from the example:

```bash
cd backend
cp .env.example .env
```

Set the values in `backend/.env`:

| Variable | Description |
| --- | --- |
| `PORT` | Port for the backend server (defaults to `3000`) |
| `MONGO_URI` | MongoDB connection string |
| `JWT_ACCESS_SECRET` | Long, randomly generated secret for access tokens |
| `JWT_REFRESH_SECRET` | A separate, long, randomly generated secret for refresh tokens |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name |
| `CLOUDINARY_API_KEY` | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret |

Use unique secret values and keep `.env` private. Do not commit credentials.

### Configure the frontend

The frontend defaults to `http://localhost:3000` for the API. To override this, create `frontend/.env` from the example and set `VITE_API_URL`:

```bash
cd frontend
cp .env.example .env
```

For local development, the example value is:

```env
VITE_API_URL=http://localhost:3000
```

### Run the application

Start the backend and frontend in separate terminals:

```bash
# Terminal 1
cd backend
npm run dev
```

```bash
# Terminal 2
cd frontend
npm run dev
```

Open the local URL printed by Vite in your browser. The backend can also be started in production mode with `npm start` from the `backend` directory.

## Available scripts

### Backend (`backend/`)

- `npm run dev` — start the API with Nodemon
- `npm start` — start the API with Node.js

### Frontend (`frontend/`)

- `npm run dev` — start the Vite development server
- `npm run build` — create a production build
- `npm run preview` — preview the production build locally
- `npm run lint` — run ESLint

## Project structure

```text
Chatly/
├── backend/   # Express API, MongoDB models, authentication, uploads, Socket.IO
└── frontend/  # React/Vite client
```

## License

No license is currently specified for this repository. Contact the repository owner before redistributing or reusing the code.
