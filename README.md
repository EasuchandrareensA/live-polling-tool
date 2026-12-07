# LivePoll – Real-Time Polling Platform

A full-stack real-time polling application that allows users to create polls, share public voting links, collect votes, and monitor results instantly without refreshing the page.

**Live Demo:** https://live-polling-tool-1.onrender.com  
**Backend API:** https://live-polling-tool-oeqz.onrender.com

---

## Overview

LivePoll is designed to make online polling simple and interactive. Authenticated users can create and manage polls, while anyone with a public poll link can participate in voting.

The application uses Redis Pub/Sub and Server-Sent Events (SSE) to deliver real-time voting updates to connected clients.

## Features

- User registration and login
- JWT-based authentication
- Create polls with multiple options
- Generate and share public poll links
- Vote without requiring authentication
- Real-time voting result updates
- Owner-only poll management
- Delete polls
- Persistent poll and vote data
- Responsive user interface

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React, Vite, JavaScript, CSS |
| Backend | Go, Gin Framework |
| Authentication | JWT, bcrypt |
| Database | MongoDB Atlas |
| Real-time communication | Redis Pub/Sub, Server-Sent Events |
| Deployment | Render |
| Version Control | Git, GitHub |

## System Architecture

```text
              User
                |
                v
       React + Vite Frontend
                |
                v
          Go + Gin API
                |
         +------+------+
         |             |
         v             v
     MongoDB         Redis
    Database       Pub/Sub
         |             |
         |             v
         |         SSE Updates
         |             |
         +-------> Frontend
                    |
              Live Results
```

## How It Works

1. A user registers and logs into the application.
2. The authenticated user creates a poll with multiple options.
3. The backend stores poll information in MongoDB.
4. A public sharing link is generated for the poll.
5. Participants open the link and submit their votes without logging in.
6. The backend stores the vote and updates the vote count.
7. Redis Pub/Sub distributes poll updates.
8. Server-Sent Events deliver updates to connected browsers.
9. The frontend updates the poll results automatically without refreshing.

## Authentication and Security

- Passwords are hashed using bcrypt.
- JWT authentication protects poll-management APIs.
- Poll deletion is restricted to the poll owner.
- Environment variables are used for database and Redis credentials.
- Sensitive credentials are not stored in the application source code.

## Project Structure

```text
live-polling-tool/
│
├── backend/
│   ├── auth/
│   ├── database/
│   ├── handlers/
│   ├── middleware/
│   ├── models/
│   ├── redis/
│   └── main.go
│
├── frontend/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── vite.config.js
│
└── README.md
```

## Real-Time Testing

The application was tested using two browser windows.

When a participant voted in one browser, the poll results displayed in the other connected browser updated automatically without requiring a page refresh.

## Deployment

- Frontend hosted on Render.
- Backend API hosted on Render.
- MongoDB Atlas used for persistent data storage.
- Redis Cloud used for real-time messaging.

**Live application:** https://live-polling-tool-1.onrender.com

## Future Enhancements

- Poll expiration and scheduling
- Poll analytics and reporting
- Improved poll discovery
- Enhanced administrative controls
- Additional security and validation features

## Author

**Easu Chandra Reens A**

MCA – Generative Artificial Intelligence  
SRM Institute of Science and Technology

GitHub: https://github.com/EasuchandrareensA

---

*Built as a full-stack software engineering project to explore authentication, API development, database integration, and real-time communication.*
