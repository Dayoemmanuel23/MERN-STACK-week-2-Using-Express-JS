# Express.js Guide — Project: mern-week2

This repository is a small Express.js + MongoDB example (students CRUD). This README covers how to run this project and a practical, concise guide to Express.js concepts, best practices, security, testing, performance, and deployment tips.

## Table of contents

- Project overview
- Prerequisites
- Installation & run (PowerShell)
- Environment variables
- Project structure
- API endpoints (examples)
- Key Express.js concepts
- Middleware patterns
- Error handling
- Security best practices
- Performance tips
- Testing Express apps
- Deployment notes
- Troubleshooting
- Further reading

---

## Project overview

This repo demonstrates a minimal Express.js API that connects to MongoDB with Mongoose. It exposes CRUD endpoints for a `Student` model. The app entry point is `server.js` and the main pieces live under `config/`, `models/`, and `routes/`.

## Prerequisites

- Node.js (v16+ recommended)
- npm (or pnpm/yarn)
- MongoDB instance (local or Atlas)

## Installation & run (PowerShell)

Open PowerShell in the project root (`c:\Users\HomePC\Desktop\mern-week2`).

1. Install dependencies:

```powershell
npm install
```
Or clone the below repository

https://github.com/Dayoemmanuel23/MERN-STACK-week-2-Using-Express-JS.git

2. Create a `.env` file (see next section). Then run the app:

```powershell
# Run with Node (uses script "dev" in package.json)
npm run dev

# Run with nodemon (uses script "start" in package.json)
npm start
```

Notes on scripts (from `package.json`):
- `dev`: runs `node server.js`.
- `start`: runs `nodemon server.js` (useful while developing for auto-restarts).

If you prefer setting environment variables in PowerShell without a `.env` file:

```powershell
$env:MONGO_URI = 'your-mongo-connection-string'
$env:PORT = '5000'
npm run dev
```

## Environment variables (.env example)

Create a file named `.env` in the project root with at least:

```
MONGO_URI=mongodb+srv://<user>:<password>@cluster0.example.mongodb.net/mydb?retryWrites=true&w=majority
PORT=5000
```

The project uses `dotenv` to load environment variables in `server.js` and `config/db.js`.

## Project structure

- `server.js` — app entry. Sets up Express, JSON middleware, connects DB and registers routes.
- `config/db.js` — Mongoose connection helper (reads `process.env.MONGO_URI`).
- `models/Student.js` — Mongoose schema/model for students.
- `routes/studentRoutes.js` — REST routes mounted at `/students`.

## API endpoints

Base URL (default): http://localhost:5000

- GET /students — list all students
- POST /students — create a student (JSON body)
- PUT /students/:id — update student by id
- DELETE /students/:id — delete student by id

Example JSON body for POST/PUT:

```json
{
  "name": "Alice",
  "age": 22,
  "email": "alice@example.com"
}
```

Example using PowerShell's Invoke-RestMethod to create a student:

```powershell
$body = @{ name = 'Alice'; age = 22; email = 'alice@example.com' } | ConvertTo-Json
Invoke-RestMethod -Uri http://localhost:5000/students -Method Post -Body $body -ContentType 'application/json'
```

Or with curl:

```bash
curl -X POST http://localhost:5000/students \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice","age":22,"email":"alice@example.com"}'
```

---

## Key Express.js concepts (concise)

- App: an Express app is an HTTP server created by `const app = express()`.
- Routing: `app.use('/path', router)` mounts `Router()` instances for modular routes.
- Middleware: Functions that have access to req/res and next(). Examples: body parsers, authentication, logging.
- Request/Response: `req` contains client input; `res` sends the response. Use `res.json()` for JSON APIs.
- Error handling: centralize and handle async errors; provide helpful status codes and messages.
- Async handlers: use async/await and try/catch in route handlers (or use a wrapper to forward errors to error middleware).

## Middleware patterns

- Built-in: `express.json()` for JSON body parsing (used in this project).
- Third-party: `cors`, `helmet`, `compression`, `morgan` (logging), `express-rate-limit`.
- Custom: small functions to validate requests, attach services, or map user identity.

Example of adding middleware globally in `server.js`:

```javascript
app.use(require('helmet')()); // security headers
app.use(require('cors')());   // enable CORS for APIs
app.use(require('morgan')('dev')); // request logging
```

## Error handling

- Return meaningful status codes (400, 401, 403, 404, 500).
- For async handlers, either wrap with try/catch and call next(err) or use a small helper:

```javascript
// helper to forward errors
const asyncHandler = fn => (req, res, next) => Promise.resolve(fn(req, res, next)).catch(next);

// usage
router.get('/', asyncHandler(async (req, res) => { ... }));
```

- Add a final error-handling middleware near the bottom of `server.js`:

```javascript
app.use((err, req, res, next) => {
  console.error(err);
  res.status(err.status || 500).json({ message: err.message || 'Internal Server Error' });
});
```

## Security best practices

- Use `helmet` to set secure headers.
- Enable CORS with an allowlist for production.
- Rate-limit public endpoints (e.g., `express-rate-limit`) to prevent brute force/DoS.
- Validate and sanitize input (use `express-validator`, `Joi`, or `zod`).
- Never commit secrets — use `.env` and a secrets manager for production.
- Use HTTPS in production; offload TLS to a reverse proxy or platform.

## Performance tips

- Use `compression` to gzip responses.
- Serve static assets with a CDN or static host.
- Cache frequently requested data (in-memory LRU cache, Redis, or HTTP cache headers).
- Use clustering (Node `cluster` or process managers like `pm2`) to utilize multiple CPU cores.
- Keep middleware lightweight and only enable what you need.

## Testing Express apps

- Unit test route handlers and middleware with a test runner (Jest, Mocha).
- Use `supertest` to run integration tests against the Express app without opening network ports.

Example (Jest + Supertest minimal):

```javascript
const request = require('supertest');
const app = require('../server'); // export app (see note)

test('GET / returns 200', async () => {
  const res = await request(app).get('/');
  expect(res.statusCode).toBe(200);
});
```

Note: Export your Express app from `server.js` (e.g., `module.exports = app`) so tests can import and run it directly without calling app.listen().

## Deployment notes

- Use environment variables for configuration.
- Prefer a process manager like `pm2` or Docker for production deployments.
- Monitor memory and CPU and set proper health checks.

Dockerfile tip (very small):

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
CMD ["node", "server.js"]
```

## Project-specific notes and tips

- `server.js` mounts routes: `app.use('/students', require('./routes/studentRoutes'))`.
- `config/db.js` calls `mongoose.connect(process.env.MONGO_URI)`. Ensure `MONGO_URI` is set.
- The `Student` model requires `name`, `age`, and `email` (email unique). Validation errors will usually return 400.
- If you add tests, export the Express `app` object instead of directly calling `app.listen()` inside the module. You can keep a small `bin/www` or start script that imports the app and listens.

## Troubleshooting

- MongoDB connection errors: verify `MONGO_URI` and network (Atlas IP whitelist, VPN, firewall).
- EADDRINUSE: another process is using the port — change `PORT` or kill the conflicting process.
- Validation errors on save: ensure required fields are present and types match.

## Further reading

- Express.js docs: https://expressjs.com/
- Mongoose docs: https://mongoosejs.com/
- Node.js best practices: https://nodejs.org/en/

---

If you'd like, I can also:

- Add a sample `.env.example` file
- Export `app` from `server.js` to enable testability
- Add basic tests (Jest + Supertest) and a GitHub Action workflow

Feel free to tell me which follow-up you'd like next.
