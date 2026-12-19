# Alibhai Points

**A mobile-based customer loyalty platform that helps businesses reward customers with points after purchases, manage redemptions, and encourage repeat business.**

<p align="center">
  <a href="https://github.com/salesalibhaigrouptz-oss/Alibhai-Points">GitHub Repository</a> •
  <a href="https://alibhaipoints-legalpages.vercel.app/">Legal Pages</a>
</p>

<!-- Add a verified production app or API URL here when available. -->

---

## 1. Overview

Alibhai Points is a full-stack customer loyalty application built to support customer rewards and loyalty operations.

The platform provides a mobile interface for customers and an API layer for managing loyalty-related operations. It uses a points-based reward model in which customers accumulate points through purchases and can use eligible points through the redemption process.

The system also includes point-expiry and customer-inactivity handling, administrative controls, and scheduled database processing.

The project is organized as a TypeScript monorepo containing:

- A React Native mobile application built with Expo.
- A Node.js and Express backend API.
- A Supabase-backed database and authentication layer.
- Database migrations and scheduled database operations.

## 2. Core Capabilities

### Customer Loyalty

- Customer authentication using phone number and PIN.
- Customer profile and account access.
- Loyalty points tracking.
- Purchase and transaction-related points management.
- Points expiry based on configurable inactivity rules.
- Redemption request handling.
- Customer account deletion requests.

### Administration

- Administrative authentication and role-based access.
- Customer and loyalty operations management.
- Configurable loyalty and inactivity rules.
- Administrative dashboard endpoints.
- Account deletion request review.
- Administrative audit logging.

### Automated Processing

- Scheduled customer inactivity checks.
- Automatic expiry of eligible outstanding points.
- Handling of pending redemption requests when customers become inactive.
- Customer status event recording.

*These capabilities are based on the repository's documented API and database operations. The precise UI workflow and available screens should be confirmed against the mobile source code.*

## 3. Technology Stack

| Layer | Technologies |
|---|---|
| Mobile | React Native, Expo, TypeScript |
| Navigation | Expo Router |
| State and server data | TanStack Query |
| Forms | React Hook Form |
| Validation | Zod |
| API | Node.js, Express.js, TypeScript |
| Authentication | JWT, Supabase Auth |
| Database | Supabase PostgreSQL |
| Rate limiting | Upstash Redis, express-rate-limit |
| Security | Helmet, CORS |
| Logging | Pino, pino-http |
| Testing | Vitest, Supertest |
| Deployment | Vercel |
| Scheduled jobs | Supabase pg_cron |

## 4. System Architecture

The application follows a client-server architecture. The mobile application communicates with the backend API for application operations, while Supabase provides the database and authentication infrastructure.

```mermaid
flowchart TD
    CUSTOMER[Customer]
    ADMIN[Administrator]

    MOBILE[React Native Mobile App]
    API[Express REST API]

    AUTH[Authentication and Authorization]
    SERVICES[Business Logic]
    DATABASE[(Supabase PostgreSQL)]
    REDIS[(Upstash Redis)]
    CRON[Supabase pg_cron]

    CUSTOMER --> MOBILE
    ADMIN --> MOBILE

    MOBILE --> API
    API --> AUTH
    AUTH --> SERVICES

    SERVICES --> DATABASE
    API --> REDIS

    CRON --> DATABASE
```

### Main Components

| Component | Responsibility |
|---|---|
| Mobile application | Customer-facing application interface |
| Express API | Handles application requests and business operations |
| Authentication layer | Validates credentials and access tokens |
| Business logic | Handles loyalty-related operations |
| Supabase PostgreSQL | Stores application and transaction data |
| Upstash Redis | Supports shared production rate limiting |
| Supabase pg_cron | Executes scheduled customer expiry processing |

## 5. Backend Architecture

The backend is implemented using Express and TypeScript.

Its responsibilities include:

- Handling HTTP requests.
- Validating incoming data.
- Authenticating users.
- Enforcing customer and administrator access permissions.
- Executing loyalty-related business operations.
- Communicating with Supabase.
- Applying request rate limits.
- Recording application logs.

The API is designed to separate request handling from database and business operations, making the backend easier to maintain and extend.

### API Endpoints

The following routes are documented in the deployment checklist:

| Endpoint | Purpose |
|---|---|
| `GET /api/health` | API health check |
| `POST /api/auth/login` | Customer login |
| `GET /api/me` | Authenticated customer information |
| `GET /api/admin/dashboard` | Administrative dashboard |

Other application endpoints support the documented loyalty and administration operations. Refer to the backend source for their complete routes and request schemas.

## 6. Authentication and Security

Security is an important part of the application because it handles customer accounts and loyalty-related information.

The implementation includes:

- JWT-based authentication.
- Phone number and PIN login.
- Zod-based input validation.
- Helmet security headers.
- CORS origin restrictions.
- Request rate limiting.
- Persisted administrative role checks.
- Supabase Row Level Security considerations.
- Separate mobile and backend environment configuration.

### Role-Based Access

The backend distinguishes between customer and administrative access.

For example:

- Customers can access their own authenticated information.
- Administrative endpoints require appropriate administrative permissions.
- A valid customer token must not grant access to administrative operations.

The deployment checklist includes a smoke test that verifies a customer token receives HTTP 403 when accessing the administrative dashboard.

### Secret Management

Sensitive credentials are maintained on the backend.

The Supabase service-role key must never be exposed in the mobile application. The mobile application uses its public/anonymous Supabase key, while privileged database operations remain on the server.

## 7. Database Design

The application uses Supabase PostgreSQL as its primary relational database.

The following table represents the main conceptual data domains based on the documented application operations. It is not a complete database ER diagram.

| Data Domain | Responsibility |
|---|---|
| Customers | Customer profiles and account status |
| Transactions | Purchase-related records |
| Point rules | Loyalty and inactivity configuration |
| Point lots | Tracks available and expired points |
| Redemption requests | Customer point-redemption requests |
| Customer status events | Records customer status changes |
| Account deletion requests | Stores account deletion requests |
| Admin audit logs | Records administrative review actions |

### Points Expiry Logic

The system includes an automated inactivity-based expiry mechanism.

The documented database function is:

`public.expire_overdue_customers(p_now timestamptz default now())`

Its responsibilities include:

1. Checking active customers.
2. Identifying their last transaction date, or registration date when no transactions exist.
3. Calculating the inactivity deadline.
4. Marking overdue customers as inactive.
5. Expiring their remaining pending points.
6. Cancelling pending redemption requests.
7. Recording customer status events.

The default inactivity period is 25 days and can be configured through the active point rule.

## 8. Scheduled Database Processing

One important engineering decision is that daily point-expiry processing is handled by Supabase `pg_cron`, rather than by an API process.

The scheduled database job executes:

```sql
select public.expire_overdue_customers();
```

| Configuration | Value |
|---|---|
| Scheduler | Supabase pg_cron |
| Function | `expire_overdue_customers()` |
| Schedule | Daily |
| Cron expression | `5 21 * * *` |
| Execution time | 21:05 UTC / 00:05 East Africa Time |

This approach keeps scheduled processing independent of the lifetime of a serverless API function.

It also avoids relying on a continuously running Node.js process to execute daily operations.

## 9. Mobile Application Architecture

The mobile application is built with React Native and Expo.

Key technologies include:

- **Expo Router:** File-based application navigation.
- **TanStack Query:** Server-state and API data management.
- **React Hook Form:** Form state management.
- **Zod:** Input validation.
- **Axios:** HTTP communication.
- **Expo Secure Store:** Secure local storage capabilities.

The mobile application and backend API are maintained separately within the same repository.

This allows mobile development and backend development to evolve independently while sharing the same project.

## 10. Project Structure

The repository follows a monorepo structure.

```text
Alibhai-Points/
│
├── apps/
│   ├── mobile/
│   │   ├── app/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── package.json
│   │   └── tsconfig.json
│   │
│   └── api/
│       ├── src/
│       ├── scripts/
│       ├── package.json
│       ├── DEPLOYMENT_CHECKLIST.md
│       └── PG_CRON_CONFIGURATION.md
│
├── migrations/
├── supabase/
├── .env.example
├── package.json
└── README.md
```

*The structure above is a high-level representation. Refer to the repository for the complete directory and file organization.*

## 11. Environment Configuration

The project separates mobile and backend environment variables.

### Backend API

Create an environment file at `apps/api/.env`.

```env
PORT=5000
NODE_ENV=development

AUTH_EMAIL_DOMAIN=

SUPABASE_URL
SUPABASE_SECRET_KEY

JWT_SECRET

SUPABASE_ANON_KEY

UPSTASH_REDIS_REST_URL
UPSTASH_REDIS_REST_TOKEN

CORS_ORIGINS=http://localhost
```

### Mobile Application

Create an environment file at `apps/mobile/.env`.

```env
EXPO_PUBLIC_SUPABASE_URL
EXPO_PUBLIC_SUPABASE_ANON_KEY

EXPO_PUBLIC_API_URL=http://localhost:5000
```

## 12. Local Development

### Prerequisites

- Node.js
- npm
- Expo development environment
- Supabase project
- Android Studio or an Android device for Android development

### Clone the Repository

```bash
git clone https://github.com/salesalibhaigrouptz-oss/Alibhai-Points.git

cd Alibhai-Points
```

### Install Mobile Dependencies

```bash
cd apps/mobile
npm install
```

### Install Backend Dependencies

```bash
cd ../api
npm install
```

### Run the Backend

From the repository root:

```bash
npm run api:dev
```

The API uses port `5000` by default.

### Run the Mobile Application

From the repository root:

```bash
npm run mobile:start
```

Run on Android:

```bash
npm run mobile:android
```

Run on iOS:

```bash
npm run mobile:ios
```

Run on web:

```bash
npm run mobile:web
```

## 13. Testing and Deployment

### Backend Testing

The backend uses Vitest and Supertest.

Run the test suite:

```bash
npm run api:test
```

Build the backend:

```bash
npm run api:build
```

### Deployment Architecture

The Express API is configured for deployment on Vercel.

The documented deployment configuration includes:

- Root directory: `apps/api`
- Build command: `npm run build`
- Framework preset: Express
- Function region: `cpt1` (Cape Town)
- Function maximum duration: 30 seconds

The mobile application is maintained separately and uses Expo tooling.

### Production Verification

The deployment checklist includes checks for:

- Public API health.
- Authentication response.
- Protected customer routes.
- Administrative access restrictions.

Refer to [`apps/api/DEPLOYMENT_CHECKLIST.md`](apps/api/DEPLOYMENT_CHECKLIST.md) for the complete deployment instructions.

## 14. Engineering Considerations and Future Improvements

### Engineering Considerations

**1. Serverless API design**

The API is configured for Vercel serverless deployment. Scheduled processing is separated from the API lifecycle.

**2. Data security**

Backend-only credentials and role-based access checks help protect sensitive customer and administrative operations.

**3. Distributed rate limiting**

Upstash Redis provides shared rate-limiting state across serverless instances, rather than relying on isolated in-memory counters.

**4. Automated business rules**

The database-level expiry function centralizes scheduled inactivity and points-expiry operations.

**5. Maintainable codebase**

The monorepo structure separates mobile and API responsibilities while keeping the project organized under one repository.

### Potential Future Improvements

- Expand automated integration and end-to-end testing.
- Introduce more detailed application monitoring and alerting.
- Improve administrative reporting and loyalty analytics.
- Extend customer engagement and loyalty campaigns.
- Add more comprehensive API documentation.
- Introduce CI/CD quality checks for mobile and backend releases.

---

## 15. Author

**Ibrahim Suphian Shelukindo**

Full-Stack Developer

- GitHub: [@ibrahgraphix](https://github.com/ibrahgraphix)
- LinkedIn: [Ibrahim Shelukindo](https://www.linkedin.com/in/ibrahim-shelukindo-a8a496225/)
