# jobSearch

A Node.js application for browsing companies and tracking job applications, with reminders and file-upload support.

## Overview

The application combines a browser-facing interface with authenticated API routes for user profiles, applied jobs, company data, reminders, and uploads. A scheduled job is initialized when the server starts.

## Technology Stack

- Node.js and Express 5
- MySQL with Sequelize
- JSON Web Tokens and bcrypt
- Multer for upload handling
- AWS SDK and Brevo SDK dependencies
- node-cron for scheduled tasks

## Repository Structure

- `authentication/` — login and registration logic
- `routes/` — route definitions
- `controller/` — request handlers
- `model/` — Sequelize models
- `middlewares/` — authentication and error handling
- `service/` — supporting service logic
- `jobs/` — scheduled job
- `uploads/`, `public/`, and `views/` — upload storage and browser-facing resources
- `app.js` — Express application entry point

## Local Setup

1. Install Node.js and MySQL.
2. Clone this repository.
3. Install dependencies using `npm install`.
4. Configure the database, application port, authentication, upload storage, and email integration values.

> **TODO: confirm** the exact environment-variable names and which external integrations are mandatory. The repository does not currently provide a complete environment-variable template. Keep credentials out of version control.

5. Start the application using `npm start`.

The server synchronizes Sequelize models before listening for requests.

## API Route Groups

| Route prefix | Purpose |
|---|---|
| `/user` | Registration and sign-in |
| `/api/user` | Authenticated user profile operations |
| `/api/applied` | Applied-job operations |
| `/api/companies` | Company browsing/data |
| `/api/reminder` | Reminder operations |
| `/api/uploads` | Authenticated upload operations |

Detailed request and response schemas should be added after confirming the individual controller contracts.

## Notes

- The repository includes a scheduled job and external-service dependencies.
- No automated test command is configured yet.
- **TODO: confirm** deployment instructions, upload limits/storage behavior, reminder schedule, and API payload examples.

## Author

Hemanth Kumar Banka — [GitHub](https://github.com/hemanth0banka)
