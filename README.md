# JobSearch

A Node.js and Express application for managing a personal job-search workflow. Users can create an account, maintain profile and career information, browse and post job opportunities, track applications, set reminders, and manage uploaded documents.

## Features

- **Account management:** User registration and sign-in with password hashing and JWT-based authentication.
- **Password recovery:** Forgot-password flow with reset-link validation and password updates.
- **Profile management:** View and update account details, plus maintain career information such as current and desired roles, skills, experience, and education.
- **Job discovery:** Browse company/job listings with paginated results.
- **Job posting and applications:** Create job posts, apply to listings, and manage a personal list of applied jobs.
- **Application notes:** Add or update notes associated with tracked applications.
- **Reminders:** Create, view, and remove reminders associated with job applications.
- **Scheduled email notifications:** A cron task checks pending reminders and sends email notifications for due reminders through the configured email provider.
- **Document uploads:** Authenticated upload endpoints for storing and listing user documents through the application's storage service.
- **User dashboard data:** An endpoint aggregates profile, reminder, application, document, and posted-job status.

## Technology Stack

| Area | Technologies |
|---|---|
| Runtime and server | Node.js, Express 5 |
| Database and ORM | MySQL, Sequelize |
| Authentication | JSON Web Tokens (JWT), bcrypt |
| File handling | Multer |
| Scheduled tasks | node-cron |
| Email integration | Brevo SDK |
| Storage integration | AWS SDK |
| Supporting tools | dotenv, CORS, UUID, Nodemon |

## Application Structure

```text
jobSearch/
├── authentication/  # Registration and login authentication
├── controller/      # Request handlers
├── jobs/            # Scheduled reminder task
├── middlewares/     # JWT validation and error handling
├── model/           # Sequelize data models
├── public/          # Browser-facing pages and static assets
├── routes/          # Express route definitions
├── service/         # Application and data-access operations
├── util/            # Database connection utility
├── views/           # Password-reset page
├── app.js           # Express application entry point
└── package.json
```

## Getting Started

### Prerequisites

- Node.js and npm
- A running MySQL instance
- Configuration for the email and document-storage integrations used by the application

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/hemanth0banka/jobSearch.git
   cd jobSearch
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Configure the database connection and required runtime settings for your environment. The application loads environment variables with dotenv. Configure the database, server port, JWT/authentication, email-provider, and storage settings before starting the server. Do not commit credentials or API keys.

4. Start the application:

   ```bash
   npm start
   ```

The server uses port `3000` by default when `PORT` is not set. On startup, Sequelize synchronizes the models before the HTTP server begins listening.

## Main API Route Groups

The application mounts these route groups:

| Route prefix | Purpose |
|---|---|
| `/user` | Registration, sign-in, and password-recovery routes |
| `/api/user` | Authenticated user profile, career information, and account operations |
| `/api/applied` | Applied-job listing and application-note operations |
| `/api/companies` | Job/company browsing, posting, applying, and post removal |
| `/api/reminder` | Reminder creation, listing, and removal |
| `/api/uploads` | Authenticated document upload and listing |

Protected API route groups use JWT validation middleware. Refer to the route files for the exact HTTP methods, request parameters, and payload formats.

## Scheduled Reminders

A scheduled task checks pending reminders and sends an email when a reminder becomes due. The schedule is configured in `jobs/cronJob.js`; the email provider credentials and sender address must be configured in the runtime environment.

## Current Project Notes

- The repository does not currently define an automated test suite; its existing `test` script is a placeholder.
- Configure external services and database settings locally before running the application.
- Deployment instructions and production infrastructure are environment-specific and are not included here.

## Author

**Hemanth Kumar Banka** · [GitHub](https://github.com/hemanth0banka)
