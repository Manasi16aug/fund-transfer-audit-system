# Real-time Transaction System [cite: 8]

## Project Overview [cite: 18]
A simple Full-stack application to transfer funds between users with an immutable audit log using Node.js and React.

## Setup Instructions [cite: 19]
1. Install Node.js.
2. Run `npm install` in both backend and frontend folders.
3. Start backend: `node server.js`.
4. Start frontend: `npm start`.

## Database Schema [cite: 22]
- **users**: id (int), balance (float)
- **audit_log**: senderId (int), receiverId (int), amount (float), status (text), timestamp

## AI Tool Usage Log [cite: 23, 24]
- **AI Task**: Generated Database Transaction boilerplate for `POST /transfer`. [cite: 10]
- **AI Task**: Created the React table component for history. [cite: 10]
- **Effectiveness Score**: 5/5. [cite: 26]
- **Justification**: AI saved roughly 1.5 hours by writing the complex SQL transaction logic and React boilerplate. [cite: 26]
