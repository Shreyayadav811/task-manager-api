# Task Manager API

Task Manager REST API built with Node.js, Express, and MongoDB.

## Features

- User registration/login with JWT authentication
- Create, read, update, delete tasks
- Task ownership enforcement
- Filter tasks by status

## Setup

1. Clone repository
2. `cd task-manager-api`
3. `npm install`
4. Create `.env` (already included in repo) with:
   - `MONGO_URI=mongodb://localhost:27017/taskmanager`
   - `JWT_SECRET=anyrandomsecret123`
   - `PORT=5000`
5. Start MongoDB server
6. Run
   - `npm run dev` (development)
   - `npm start` (production)

## API Endpoints

### Auth

- `POST /api/auth/register`
  - Body: `{ "name": "John", "email": "john@example.com", "password": "password" }`
  - Response: `{ "token": "<jwt>" }`

- `POST /api/auth/login`
  - Body: `{ "email": "john@example.com", "password": "password" }`
  - Response: `{ "token": "<jwt>" }`

### Tasks (protected)

Headers:
- `Authorization: Bearer <token>`

- `GET /api/tasks`
  - Query: `?status=pending|in-progress|completed` (optional)
  - Response: array of tasks

- `POST /api/tasks`
  - Body: `{ "title": "My task", "description": "Details", "status": "pending", "dueDate": "2026-01-01" }`
  - Response: created task

- `PUT /api/tasks/:id`
  - Body: any subset of fields (`title`, `description`, `status`, `dueDate`)
  - Response: updated task

- `DELETE /api/tasks/:id`
  - Response: `{ "message": "Task removed" }`

## Postman Testing Order

1. Register user
2. Login user
3. Copy JWT from login response
4. Set header `Authorization: Bearer <token>`
5. Use `/api/tasks` endpoints

## Notes

- Passwords are hashed with bcryptjs salt 10.
- JWT expires in 7 days.
- Task update/delete checks ownership (`task.user` === `req.user`).
- All routes include try/catch error handling.
