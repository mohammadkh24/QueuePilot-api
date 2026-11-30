<div align="center">

# QueuePilot API

**Real-time appointment and queue management for service businesses.**

A NestJS backend that lets businesses manage services, appointments, and customer queues, with live updates over Socket.IO. Ships with a Persian, right-to-left React frontend.

![NestJS](https://img.shields.io/badge/NestJS-E0234E?logo=nestjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?logo=socketdotio&logoColor=white)

</div>

<!-- TODO: add a screenshot or GIF of the live queue dashboard -->

---


## Features

- **Authentication:** sign up, sign in, and JWT refresh
- **Business management:** create and manage businesses and their services
- **Appointments:** create and manage appointments
- **Queue lifecycle:** manage queue entries through their status flow
- **Walk-in customers:** register on-site visitors without creating an account
- **Live updates:** real-time queue events via Socket.IO
- **API docs:** interactive Swagger documentation
- **Persian frontend:** landing page, business browsing, online booking, and an RTL management dashboard

## Tech Stack

| Layer | Technology |
| --- | --- |
| Framework | [NestJS](https://nestjs.com/) |
| Language | TypeScript |
| Database | PostgreSQL |
| ORM | [TypeORM](https://typeorm.io/) |
| Real-time | [Socket.IO](https://socket.io/) |
| Frontend | React (Persian, RTL) |

## Getting Started

### Prerequisites

- Node.js and npm
- A running PostgreSQL instance

### Backend

```bash
npm install
```

Create a `.env` file in the project root and set the required variables:

<!-- TODO: list the real variables from your .env.example, for example DB host/port/user/password/name and JWT secrets -->

```env
# Example, replace with your actual variables
DATABASE_URL=postgresql://user:password@localhost:5432/queuepilot
JWT_SECRET=change-me
```

Start the server in development mode:

```bash
npm run start:dev
```

Interactive API documentation is available at `/docs` (Swagger).

### Frontend

```bash
cd frontend
npm install
cp .env.example .env
```

Set `VITE_API_URL` in `frontend/.env` to your backend URL, then:

```bash
npm run dev
```

For frontend setup details and the page routes, see [`frontend/README.md`](frontend/README.md).

## Project Links

- Frontend repository: [QueuePilot-web](https://github.com/mohammadkh24/QueuePilot-web)

## License

<!-- TODO: add a LICENSE file (for example MIT) and link it here -->