# Task Manager Application

A simple full-stack application built to manage tasks.

## Setup Instructions

### Backend
1. Navigate to the `backend` folder.
2. Run `npm install` (if you haven't already).
3. Start the server with `node server.js`.
   - The API will be available at `http://localhost:5000`.

### Frontend
1. Navigate to the `frontend` folder.
2. Run `npm install`.
3. Start the application with `npm start`.
   - The UI will open at `http://localhost:3000`.

## Assumptions & Trade-offs
- [cite_start]**Storage**: Used in-memory storage (a JavaScript array) to keep the solution lightweight and meet the 1-2 hour time limit[cite: 3, 31].
- [cite_start]**Styling**: Focused on clean code and functionality over complex CSS[cite: 5, 32].
- [cite_start]**Validation**: Basic title validation is handled on both frontend and backend[cite: 19].