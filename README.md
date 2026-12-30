# Personal Book Tracker

Personal Book Tracker helps readers organize their books in one place. Sign in with Google to maintain reading, completed, wishlist, and favourite lists, record progress and notes, and see an overview on the dashboard. Each account has its own books.

## Screenshots

### Dashboard
![Book dashboard showing reading progress and book categories](screenshots/dashboard.png)

### Currently reading
![Currently reading list with book details and notes](screenshots/reading-list.png)

### Add a book
![Add New Book form](screenshots/add-book.png)

## How it works

The Next.js web app talks to an Express API, which stores users and books in MongoDB. Google OAuth handles sign-in; the API maintains the session in an HTTP-only JWT cookie. Readers can add, edit, delete, sort, and browse their books.

| Directory | Purpose | Main technologies |
| --- | --- | --- |
| `frontend/` | Web interface | Next.js, React, TypeScript, Tailwind CSS |
| `backend/` | API and authentication | Node.js, Express, TypeScript, Mongoose |

## Run locally

You need Node.js 22 or later, npm, a running MongoDB instance (local or Atlas), and Google OAuth web application credentials. Configure the OAuth consent screen and add `http://localhost:5001/api/auth/google/callback` as an authorized redirect URI in Google Cloud. Add any required test users to the consent screen.

1. Install dependencies separately, from the repository root:

   ```sh
   cd backend
   npm ci
   cd ../frontend
   npm ci
   ```

2. Create `backend/.env` using `backend/.env.exmple` as a reference. For a local setup:

   ```dotenv
   PORT=5001
   DATABASE_URL=mongodb://127.0.0.1:27017/personal-book-tracker
   GOOGLE_OAUTH_REDIRECT_URL=http://localhost:5001/api/auth/google/callback
   GOOGLE_CLIENT_ID=your-google-client-id
   GOOGLE_CLIENT_SECRET=your-google-client-secret
   FRONTEND_URL=http://localhost:3000
   ALLOWED_ORIGINS=http://localhost:3000
   JWT_SECRET=replace-with-a-long-random-secret
   ```

   `ALLOWED_ORIGINS` is a comma-separated list of exact frontend origins; it is required for browser API requests even though it is absent from the example file. Replace the database URL and credentials as needed.

3. Create `frontend/.env.local` (see `frontend/.env.example`):

   ```dotenv
   NEXT_PUBLIC_BE_BASE_URL=http://localhost:5001/api
   ```

4. Start each app in a separate terminal:

   ```sh
   cd backend
   npm run dev
   ```

   ```sh
   cd frontend
   npm run dev
   ```

   Open [http://localhost:3000](http://localhost:3000) and sign in with Google. The API defaults to port 5001. Use `localhost` consistently: the session cookie requires a secure context and browser cookie policies may affect sign-in.

## Checks and deployment

Run these commands inside each app's directory:

| Command | Purpose |
| --- | --- |
| `npm run test:run` | Run the Vitest suite once |
| `npm run build` | Build for production |
| `npm run format:check` | Check formatting |
| `npm run lint` | Lint the frontend |
| `npm run test:coverage` | Run backend tests with coverage |

For production, build and start each app with `npm run build` and `npm start`, supply the environment variables above, and configure MongoDB access, HTTPS, Google OAuth redirect URI, frontend URL, and allowed origins for the deployed domains. `NEXT_PUBLIC_BE_BASE_URL` is a public frontend setting and should point to the API's `/api` base path. Keep database credentials, the Google client secret, and JWT secret private. The frontend includes a Vercel configuration; the API is a separate service.
