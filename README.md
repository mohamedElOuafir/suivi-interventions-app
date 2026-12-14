# Suivi Interventions

*Empowering seamless interventions for a smarter future.*

A full-stack application for organizing service requests and maintenance interventions. The project combines a React and TypeScript frontend with a Node.js and Express API, MySQL persistence, Docker Compose, and cloud image handling.

![Last commit](https://img.shields.io/github/last-commit/mohamedElOuafir/suivi-interventions-app?style=flat&logo=git&color=0080ff)
![Top language](https://img.shields.io/github/languages/top/mohamedElOuafir/suivi-interventions-app?style=flat&color=0080ff)
![Language count](https://img.shields.io/github/languages/count/mohamedElOuafir/suivi-interventions-app?style=flat&color=0080ff)

## Contents

- [Overview](#overview)
- [Features](#features)
- [Technology](#technology)
- [Architecture](#architecture)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [Run with Docker Compose](#run-with-docker-compose)
- [Development commands](#development-commands)
- [Testing](#testing)
- [Security notes](#security-notes)

## Overview

The application supports workflows around users, requests, and interventions, with role-based access and image upload support. The codebase separates the frontend, backend, and database, and includes container definitions for local orchestration.

## Features

- **Intervention workflow:** manage service requests and intervention-related records through a web interface.
- **Authentication and access control:** JWT-based authentication and role-aware authorization in the backend.
- **Image handling:** upload middleware and Cloudinary storage integration.
- **Operational views:** frontend dependencies include charting and PDF generation for reporting workflows.
- **Persistent data:** MySQL 8 with initialization scripts and a health check.
- **Containerized local setup:** Compose starts the database, API, and web client.

## Technology

| Area | Technology |
| --- | --- |
| Frontend | React, TypeScript, Vite, React Router |
| API | Node.js, Express |
| Database | MySQL 8, mysql2 |
| Authentication | JSON Web Tokens, bcrypt |
| Media | Cloudinary, Multer |
| Local orchestration | Docker Compose |
| Quality tools | ESLint, Vitest, Supertest |

## Architecture

```text
Browser
  │
  ▼
React + TypeScript frontend :8080
  │ HTTP / JSON
  ▼
Express API :3000 ───── MySQL :3306
  │
  └── Cloudinary for uploaded media
```

The frontend and backend each have their own package manifest and Dockerfile. The root `docker-compose.yaml` waits for the MySQL health check before starting the backend, then starts the frontend.

## Getting started

### Prerequisites

- Node.js and npm
- Docker and Docker Compose (for the containerized setup)
- A Cloudinary account for image upload features

### Clone the repository

```bash
git clone https://github.com/mohamedElOuafir/suivi-interventions-app.git
cd suivi-interventions-app
```

### Configure the backend

Copy the example environment file and set values for your local environment:

```bash
cp backend/.env.example backend/.env
```

Review `backend/.env.example` and the Compose file for the expected database, JWT, and Cloudinary settings. Use strong local credentials and do not commit `backend/.env`.

### Run with Docker Compose

From the repository root:

```bash
docker compose up --build
```

The Compose configuration maps the frontend to port `8080`, the API to port `3000`, and MySQL to port `3306`. Open the frontend at [http://localhost:8080](http://localhost:8080). The database is initialized from scripts under `backend/database/init`.

To stop the services:

```bash
docker compose down
```

Add `-v` only when you intentionally want to remove the persistent database volume.

## Development commands

Install dependencies separately for each application:

```bash
cd backend
npm install
npm test
```

In another terminal:

```bash
cd frontend
npm install
npm run dev
```

The frontend also defines `npm run build`, `npm run lint`, `npm run preview`, and `npm test`. The backend test script runs Vitest; Supertest is available for API-level tests.

## Configuration

The backend reads its configuration from environment variables. Start from `backend/.env.example` and keep real secrets out of version control. The frontend API URL and the allowed CORS origin may need adjustment when running outside the supplied Docker setup.

## Testing

Run the test scripts from their respective directories:

```bash
cd backend && npm test
cd frontend && npm test
```

The repository includes backend tests and a Vitest configuration for the frontend. Add environment-specific configuration required by individual tests before running them.

## Security notes

- Never commit `.env` files, database passwords, JWT secrets, or Cloudinary credentials.
- Restrict CORS to trusted frontend origins.
- Protect administrative and intervention operations with server-side authorization checks.
- Back up the MySQL volume before removing or replacing it.

## License

No license is currently specified in this repository.
