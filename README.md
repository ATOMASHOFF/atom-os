# Atom OS

Atom OS is a gym management platform for super administrators, gym administrators, and members. It combines membership management, rotating QR check-ins, workout tracking, attendance analytics, announcements, subscription plans, and AI-assisted workout planning.

## Features

- Super admin platform dashboard, gym management, and user management
- Gym admin members, attendance, QR check-ins, analytics, announcements, and settings
- Member dashboard, workout logging, progress tracking, membership details, and check-ins
- AI-generated workout plans
- PWA support for installable, offline-aware web access
- Supabase authentication and PostgreSQL database with role-based access

## Tech Stack

| Area | Technology |
|---|---|
| Frontend | React 18, Vite, Tailwind CSS, React Query, Recharts |
| Backend | Node.js, Express, Zod |
| Database and auth | Supabase, PostgreSQL |
| AI | Anthropic Claude |
| Monorepo | npm workspaces |
| Deployment | Fly.io/Railway API, Vercel web |

## Repository Structure

```text
apps/
  api/       Express API
  web/       React PWA
packages/
  shared/    Shared types and validation
supabase/
  migrations/ Database migrations
project/     Architecture, deployment, API, and project documentation
scripts/     Setup utilities
```

## Requirements

- Node.js 20
- npm
- A Supabase project
- An Anthropic API key for AI workout plans

## Local Setup

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create the local environment files:

   ```bash
   cp apps/api/.env.example apps/api/.env
   cp apps/web/.env.example apps/web/.env.local
   ```

3. Add your Supabase and Anthropic credentials to `apps/api/.env`, and your public Supabase and API values to `apps/web/.env.local`.

4. Apply the SQL migrations in `supabase/migrations/` to your Supabase project in ascending filename order.

5. Start the development servers:

   ```bash
   npm run dev:api
   npm run dev:web
   ```

The API runs at `http://localhost:4000` and the web app runs at `http://localhost:5173`.

## Commands

```bash
npm run setup       # Validate local setup
npm run dev:api     # Start the API
npm run dev:web     # Start the web app
npm run build:all   # Build shared packages, API, and web app
npm run lint        # Lint workspace packages
```

## Documentation

- [Environment setup](project/ENV_SETUP.md)
- [Architecture](project/ARCHITECTURE.md)
- [API specification](project/API_SPEC.md)
- [Deployment guide](project/DEPLOY.md)
- [Project memory](project/README.md)
