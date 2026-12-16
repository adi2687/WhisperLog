# WhisperLog

Real-time chat app with AES-256-CBC message encryption, WebRTC video calls, and IPFS or Cloudinary media storage. Built with the MERN stack and Socket.IO.

[Live demo](https://whisperlog.vercel.app)

## Features

- **Security:** AES-256-CBC encryption of messages before storage, JWT auth with bcrypt password hashing, cookie-based sessions
- **Messaging:** real-time chat over Socket.IO, typing indicators, sent/delivered/read status, images, videos, files, GIFs, and voice messages
- **Social:** friend requests, user profiles, online presence and last seen, user search, live notifications
- **Calls:** WebRTC video calling
- **Storage:** choose between Cloudinary (CDN) and IPFS (decentralized) for media
- **UI:** responsive layout, dark and light themes, Framer Motion and GSAP animations

## Tech stack

| Layer | Technologies |
|---|---|
| Backend | Node.js, Express 5, MongoDB with Mongoose, Socket.IO, JWT, bcryptjs, tweetnacl |
| Frontend | React 19, Vite, React Router, Material-UI, Framer Motion, GSAP, Axios |
| Storage | Cloudinary, IPFS |

## Getting started

Prerequisites: Node.js 16+, MongoDB (local or Atlas). Cloudinary and an IPFS daemon are optional.

```bash
git clone https://github.com/adi2687/WhisperLog.git
cd WhisperLog/backend
npm install
```

Create `backend/.env`:

```bash
PORT=5000
FRONTEND_URL=http://localhost:5173
MONGODB_URI=mongodb://localhost:27017/whisperlog
SECRET_KEY=your-jwt-secret
ENCRYPTION_KEY=your-32-byte-encryption-key
# Optional: CLOUDINARY_NAME, CLOUDINARY_API_KEY, CLOUDINARY_API_SECRET
```

```bash
npm run dev          # backend on http://localhost:5000
cd ../frontend
npm install
echo "VITE_BACKEND_URL=http://localhost:5000" > .env
npm run dev          # frontend on http://localhost:5173
```

To use IPFS storage, install [Kubo](https://docs.ipfs.tech/install/command-line/) and run `ipfs init` then `ipfs daemon`. See [IPFS_SETUP.md](IPFS_SETUP.md).

## Project structure

```
backend/    Express API, Mongoose models, auth and upload middleware, Socket.IO handlers
frontend/   React app (auth, chat, contacts, video calls, profile)
```

## API overview

| Area | Endpoints |
|---|---|
| Auth | `POST /auth/register`, `POST /auth/login`, `POST /logout` |
| Profile | `GET /api/profile/me`, `PUT /api/profile/update`, `PUT /api/profile/picture`, `GET /api/profile/friends` |
| Messages | `POST /message`, `GET /message/:chatId`, `POST /message/findid`, upload routes for images, files, videos, and IPFS |
| Friends | `POST /friends/request`, `PATCH /friends/request/accept`, notification routes under `/friends/notifications` |

## Known issues

- IPFS requires starting the daemon manually
- OAuth login is incomplete
- No automated test suite

## Author

Aditya Kurani - [GitHub](https://github.com/adi2687) - [LinkedIn](https://linkedin.com/in/aditya-kurani)
