# AthloVault

AthloVault is a web app for athlete fundraising. Athletes publish profiles, season statistics, funding pitches, and career goals. Investors discover and follow athletes and record investments. Administrators manage athlete funding settings, account status, purchase requests, and messages.

## Project layout

| Path | Purpose |
| --- | --- |
| [`frontend/app/`](frontend/app/) | Next.js pages for discovery, sign-in, and athlete, investor, fan, and administrator dashboards |
| [`frontend/lib/`](frontend/lib/) | Browser API clients |
| [`backend/apps/gateway/`](backend/apps/gateway/) | HTTP gateway and file delivery |
| [`backend/apps/`](backend/apps/) | NestJS services for authentication, athletes, investors, administration, and fans |
| [`backend/libs/common/`](backend/libs/common/) | Shared TypeORM configuration, validation, logging, and upload utilities |

The browser calls the gateway. The gateway proxies HTTP requests to the role-specific services, which use NestJS TCP messaging for internal calls. The services use PostgreSQL through TypeORM, and uploaded files are stored in a shared directory on disk.

## Run locally

Use Node.js 22, npm, and a PostgreSQL instance for development. Create an empty development database and restore the project's schema using an authorized development dump. The repository currently contains TypeORM entities but no schema migration or dump. TypeORM schema synchronization is disabled, so running the services alone will leave a new database uninitialized. [Database configuration](backend/libs/common/src/database/database.module.ts)

### Configure and start the backend

Create `backend/.env` with these example settings. Use private development values for `DB_PASSWORD` and `JWT_SECRET`. Generate a 32-byte hexadecimal key for `ENCRYPTION_KEY` by running `node -p "require('node:crypto').randomBytes(32).toString('hex')"`. If the database contains encrypted fixture data, use the development encryption key supplied with that fixture.

```dotenv
BUILD_TYPE=local
ALLOWED_ORIGINS=http://localhost:4321,http://127.0.0.1:4321
GATEWAY_PORT=3000
TCP_HOST=127.0.0.1
AUTH_PORT=3001
ATHLETE_PORT=3002
INVESTOR_PORT=3003
ADMIN_PORT=3004
FAN_PORT=3005
AUTH_TCP_PORT=3101
ATHLETE_TCP_PORT=3102
INVESTOR_TCP_PORT=3103
ADMIN_TCP_PORT=3104
FAN_TCP_PORT=3105

DB_HOST=127.0.0.1
DB_PORT=5432
DB_USERNAME=athlovault
DB_PASSWORD=replace-with-local-database-password
DB_NAME=athlovault

JWT_SECRET=replace-with-random-signing-secret
JWT_EXPIRATION=15m
REFRESH_JWT_EXPIRATION=7d
X_API_KEY=replace-with-local-browser-client-key
ENCRYPTION_KEY=replace-with-64-hex-characters
UPLOADS_DIR=./uploads/
```

Set `X_API_KEY` to the value the local browser client sends in its `x-api-key` header. The frontend currently declares this value in source. Use it only for local development because browser request headers are visible to the user. [Browser authentication client](frontend/lib/api.ts)

Keep the trailing slash on `UPLOADS_DIR` and make the directory writable by the services. The backend also accepts `IMAGE_FILE_SIZE`, `VIDEO_FILE_SIZE`, `AUDIO_FILE_SIZE`, `DOCUMENT_FILE_SIZE`, and `DEFAULT_FILE_SIZE` to set upload limits in megabytes. Keep your `.env`, uploads, and database exports out of Git.

From the repository root, open a terminal and run these commands.

```sh
cd backend
npm ci
npm run start:dev
```

`start:dev` launches the gateway and all five service apps. Visit [the gateway at port 3000](http://localhost:3000/) and check for `Hello World!`. This verifies the gateway is listening. Use a sign-in or profile request to verify that the downstream service and PostgreSQL are available.

### Configure and start the frontend

Create `frontend/.env.local` with the gateway URL.

```dotenv
NEXT_PUBLIC_API_URL=http://localhost:3000
```

Use port 3000 for local development, since some browser clients use `http://localhost:3000` directly. From the repository root, open a second terminal and run these commands.

```sh
cd frontend
npm ci
npm run dev
```

Open [AthloVault at port 4321](http://localhost:4321/). For role-specific screens, use development accounts configured for the corresponding role. Stop each dev server with `Ctrl+C` in its terminal.

## API reference

The following routes are relative to the gateway URL. The sign-up, login, and token refresh endpoints use the API-key guard. Protected workflows use bearer access tokens and service-level authorization. Controllers and DTOs in `backend/apps/` define the request fields.

| Area | Representative routes |
| --- | --- |
| Authentication | `POST /auth/signup`, `POST /auth/login`, `POST /auth/refresh-token` |
| Athlete profiles and stats | `GET /athlete/profile`, `PUT /athlete/profile`, `PUT /athlete/season-stats/update_stats`, `POST /athlete/upload-pitch` |
| Athlete goals and purchase requests | `GET /athlete/career-goals`, `POST /athlete/career-goals`, `GET /athlete/purchase-request`, `POST /athlete/purchase-request` |
| Investor | `GET /investor/athletes`, `GET /investor/profile`, `PUT /investor/profile`, `POST /investor/investment` |
| Administration | `GET /admin/dashboard`, `POST /admin/bulk_status`, `POST /admin/bulk_purchase_status` |
| File delivery | `GET /file/:filename` |

The repository contains investment records and interface screens for smart contracts. Payment processing and blockchain settlement are outside the documented local workflow.

## Development checks

| Directory | Command | Purpose |
| --- | --- | --- |
| `backend/` | `npm test` | Run the Jest suite |
| `backend/` | `npm run test:e2e` | Run the athlete service integration suite |
| `frontend/` | `npx tsc --noEmit` | Check frontend types independently of the build |
| `frontend/` | `npm run build` | Build the Next.js frontend |

If browser requests fail, check that the gateway and the corresponding service are listening, `ALLOWED_ORIGINS` includes the exact frontend origin, and the backend is connected to a database with the expected schema.
