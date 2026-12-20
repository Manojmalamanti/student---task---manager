# Student Task Manager

A simple MERN-stack application for students to create, view, update, complete, and delete study tasks.

## Features
- Create tasks with title, description, and due date
- View all tasks
- Mark tasks complete/incomplete
- Edit and delete tasks
- Filter all, pending, and completed tasks
- Server-side validation and error responses

## Tech stack
- MongoDB + Mongoose
- Express.js + Node.js
- React + Vite

## Project structure
```text
mern-task-manager/
  backend/
    models/Task.js
    routes/tasks.js
    server.js
    .env.example
  frontend/
    src/App.jsx
    src/main.jsx
    src/index.css
    index.html
  README.md
```

## Requirements
Install Node.js (LTS) and have a MongoDB connection string (MongoDB Atlas or local MongoDB).

## Run the backend
```bash
cd backend
npm install
```
Copy `.env.example` to `.env` and set `MONGO_URI` to your MongoDB connection string.
```bash
npm run dev
```
Backend runs at `http://localhost:5000`.

## Run the frontend
Open a second terminal:
```bash
cd frontend
npm install
npm run dev
```
Open the local URL printed by Vite (usually `http://localhost:5173`).

## API endpoints
- `GET /api/tasks` — list tasks; optional `?status=pending` or `?status=completed`
- `POST /api/tasks` — create task; JSON body requires `title`
- `PUT /api/tasks/:id` — update title, description, dueDate, or completed
- `DELETE /api/tasks/:id` — delete task
- `GET /api/health` — health check

## Testing checklist
- Add a task with a title.
- Try adding an empty title (should show validation error).
- Mark a task complete and filter completed tasks.
- Edit a task and verify the change remains after refresh.
- Delete a task.
- Stop MongoDB / use an invalid URI and verify the server reports a database connection error.

## Known limitations
- No user accounts or authentication.
- No pagination; intended for a small demonstration dataset.
- Requires a working MongoDB connection.

## Code0 AI development experience
The assessment requires genuine use of the Code0 VS Code extension. During development, record 3–5 real activities in the table below. Do not claim an activity unless you actually performed and checked it.

| Activity | What Code0 helped with | What I independently verified | Outcome |
|---|---|---|---|
| 1. Understand project structure | [Fill in after using Code0] | [Files and data flow inspected] | [Actual result] |
| 2. React component | [Fill in] | [Ran frontend and tested form] | [Actual result] |
| 3. API implementation | [Fill in] | [Called endpoints and checked responses] | [Actual result] |
| 4. MongoDB integration | [Fill in] | [Created/read/updated/deleted a record] | [Actual result] |
| 5. Debugging/refactoring | [Fill in] | [Reproduced issue and retested fix] | [Actual result] |

## Screenshots / demo
Add screenshots of the running application here before submission.
