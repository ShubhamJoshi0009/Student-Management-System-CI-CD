# Student Management System (MongoDB)

A GitHub- and GitHub Codespaces-ready full-stack application.

## Stack
- Frontend: React + Vite
- Backend: Node.js + Express
- Database: MongoDB + Mongoose
- Containers: Docker + Docker Compose

## Features
- Dashboard with student count and course summary
- Add, edit, search, and delete students
- Form validation and API error messages
- REST API with health endpoint
- MongoDB persistence
- Docker Compose for the full stack

## Run in GitHub Codespaces (recommended)

1. Upload this folder to a GitHub repository, or open the repository in Codespaces.
2. In the Codespaces terminal, run:

   ```bash
   cp backend/.env.example backend/.env
   docker compose up --build
   ```

3. Open the **Ports** tab:
   - Port `5173` — frontend
   - Port `5000` — backend API
   - Port `27017` — MongoDB (keep private; it need not be forwarded)

The frontend uses `/api`; Vite proxies API requests to the backend on port `5000`.
Docker Compose routes frontend API requests to the backend container.

> If Docker is unavailable in your Codespace, use the manual setup below and connect to a MongoDB instance such as MongoDB Atlas.

## Manual development (without Docker)

You need Node.js 20+ and a MongoDB connection string.

### Backend

```bash
cd backend
cp .env.example .env
npm install
```

Set `MONGO_URI`, `JWT_SECRET`, and `ADMIN_SETUP_KEY` in `backend/.env`, then run:

```bash
npm run dev
```

Backend listens on `http://localhost:5000`.

### Frontend (new terminal)

```bash
cd frontend
npm install
npm run dev -- --host 0.0.0.0
```

Open port `5173`. The Vite development server proxies `/api` to `http://localhost:5000`.

## Deploy to Render

- Deploy the backend as a Docker web service using the repository root as its root directory and `Dockerfile` as its Dockerfile. Set `MONGO_URI`, `JWT_SECRET`, and `ADMIN_SETUP_KEY` in the service environment. Set the health check path to `/api/health`.
- Deploy the frontend as a Docker web service with `frontend` as its root directory and `Dockerfile` as its Dockerfile. Set `BACKEND_URL` to the backend service's HTTPS origin, without a trailing slash (for example, `https://your-backend.onrender.com`).
- Use a MongoDB Atlas URI and replace all example values with real credentials in the cloud provider's environment settings. Do not commit `.env` files.

## API

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | API and database status |
| POST | `/api/auth/register` | Register the first admin using `ADMIN_SETUP_KEY` |
| POST | `/api/auth/login` | Log in and receive a JWT |
| GET | `/api/students` | List students |
| GET | `/api/students/:id` | Get one student |
| POST | `/api/students` | Create student (admin JWT required) |
| PUT | `/api/students/:id` | Update student (admin JWT required) |
| DELETE | `/api/students/:id` | Delete student (admin JWT required) |
| GET | `/api/attendance?date=YYYY-MM-DD` | Get attendance for a date (admin JWT required) |
| POST | `/api/attendance` | Mark attendance (admin JWT required) |

Example student JSON:

```json
{
  "name": "Aarav Sharma",
  "rollNumber": "KARGIL-001",
  "email": "aarav@example.com",
  "course": "Computer Science",
  "semester": 2
}
```

## Project structure

```text
student-management-system-mongodb/
├── Backend/
│   ├── src/
│   │   ├── config/db.js
│   │   ├── controllers/studentController.js
│   │   ├── middleware/errorHandler.js
│   │   ├── models/Student.js
│   │   ├── routes/studentRoutes.js
│   │   └── server.js
│   ├── .env.example
│   ├── Dockerfile
│   └── package.json
├── Frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── style.css
│   ├── index.html
│   ├── nginx.conf
│   ├── Dockerfile
│   ├── package.json
│   └── vite.config.js
├── .dockerignore
├── .gitignore
└── compose.yaml
```

## Notes
- Change default credentials and secrets before deploying publicly.
- `.env` files are ignored by Git; commit `.env.example` files, never real secrets.
- For production, use managed MongoDB, HTTPS, authentication, authorization, rate limiting, and backups.
