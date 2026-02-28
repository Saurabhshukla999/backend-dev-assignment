# Assignment: Scalable REST API with Auth & Role-Based Access

A full-stack app with a **Node.js/Express** backend (JWT auth, role-based access, Tasks CRUD, API versioning, Swagger) and a **React** frontend for testing the APIs.

## Features

### Backend
- **Auth**: User registration & login with bcrypt password hashing and JWT
- **Roles**: `user` and `admin`; admin can list all users via `/api/v1/admin/users`
- **Tasks CRUD**: Create, read, update, delete tasks (owned by user)
- **API versioning**: All routes under `/api/v1`
- **Validation**: express-validator on auth and task inputs
- **Error handling**: Central error handler with validation error format
- **API docs**: Swagger UI at `http://localhost:3001/api-docs`
- **Database**: Prisma + SQLite (default); switch to Postgres/MySQL by changing `DATABASE_URL` in `server/.env`

### Frontend
- Register & login pages
- Protected dashboard (JWT required)
- Tasks CRUD with success/error messages
- Admin: “All users” button when logged in as admin

## Quick Start

### 1. Backend

```bash
cd server
cp .env.example .env   # optional: edit JWT_SECRET and PORT
npm install
npx prisma generate
npx prisma db push
node prisma/seed.js    # creates admin@example.com / admin123
npm run dev            # http://localhost:3001
```

- **Swagger**: http://localhost:3001/api-docs  
- **Health**: http://localhost:3001/health  
- **Postman**: Import `server/postman_collection.json`; after Login, copy the `data.token` from the response into the collection variable `token`.  

### 2. Frontend

```bash
# from project root
npm install
npm run dev            # http://localhost:5173 (proxies /api to backend)
```

### 3. Try it

- **Register** a new user or **login** with `admin@example.com` / `admin123`
- Open **Dashboard** and create/edit/delete tasks
- As admin, use **All users** to call the admin API

## API Overview (v1)

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST   | `/api/v1/auth/register` | No  | Register (email, password, optional name) |
| POST   | `/api/v1/auth/login`    | No  | Login (email, password) |
| GET    | `/api/v1/auth/me`      | JWT | Current user |
| GET    | `/api/v1/tasks`        | JWT | List tasks (query: `page`, `limit`, `status`) |
| GET    | `/api/v1/tasks/:id`    | JWT | Get task |
| POST   | `/api/v1/tasks`        | JWT | Create task |
| PATCH  | `/api/v1/tasks/:id`    | JWT | Update task |
| DELETE | `/api/v1/tasks/:id`    | JWT | Delete task |
| GET    | `/api/v1/admin/users`  | JWT (admin) | List all users |

Use **Bearer &lt;token&gt;** in the `Authorization` header for protected routes.

## Project Structure

```
assignment/
├── server/                 # Express API
│   ├── config/
│   ├── controllers/
│   ├── docs/               # Swagger/OpenAPI
│   ├── lib/
│   ├── middleware/         # auth, errorHandler
│   ├── prisma/             # schema, seed
│   ├── routes/             # auth, tasks, admin
│   ├── validators/
│   ├── server.js
│   └── package.json
├── src/                    # React frontend
│   ├── api/                # API client
│   ├── context/            # AuthContext
│   ├── pages/              # Login, Register, Dashboard
│   └── ...
├── package.json            # Frontend
└── README.md
```

## Database (Postgres/MySQL)

1. Create a database and set in `server/.env`:
   ```env
   DATABASE_URL="postgresql://user:pass@localhost:5432/dbname"
   ```
2. In `server/prisma/schema.prisma`, change:
   ```prisma
   datasource db {
     provider = "postgresql"  # or "mysql"
     url      = env("DATABASE_URL")
   }
   ```
3. Run `npx prisma db push` (or `prisma migrate dev`) from `server/`.

## Security & Scalability

- **JWT**: Stored in localStorage; use short expiry and refresh tokens in production.
- **Input**: Validation and sanitization via express-validator; Prisma parameterized queries.
- **Structure**: Modular routes/controllers/middleware/validators for adding new modules easily.
- Optional next steps: Redis caching, structured logging (e.g. Pino), Docker deployment.
