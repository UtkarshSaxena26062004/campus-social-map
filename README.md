# Campus Social Map

A full-stack MERN project where students can create and discover campus events, study groups, and lost & found posts.

## Backend setup

```bash
cd backend
npm install
cp .env.example .env   # then edit .env with your MongoDB Atlas URI and JWT secret
npm run dev
```

Backend runs on: `http://localhost:5000`

## Frontend setup

```bash
cd frontend
npm install
npm run dev
```

Frontend runs on: `http://localhost:5173`

Make sure the backend is running before using the app.  
You can set `VITE_API_BASE_URL` in `frontend/.env` if your backend URL is different (e.g., after deployment).
