# AI Agent Workplace Website

A full-stack sales website for an AI automation agency. The application uses
Supabase for authentication and lead data and separates the React frontend from
the Express API.

## Problem

Present agency services and collect leads through a frontend and API that can
use Supabase authentication and database services.

## Implemented Features

- React frontend
- Express REST API
- Health endpoint
- Supabase authentication route
- Lead submission and retrieval routes
- CORS and security headers
- Environment templates

## Architecture

```mermaid
flowchart LR
  Browser[React + Vite] --> API[Express API]
  API --> Auth[Supabase Auth]
  API --> Leads[(Supabase leads table)]
```

## Technology Stack

- React
- Vite
- Node.js
- Express.js
- Supabase
- Helmet and CORS

## Directory Structure

```text
client/
  src/
  .env.example
server/
  src/
    routes/
    supabase.js
    index.js
  .env.example
package.json
```

## Installation

```bash
npm run install:all
cp server/.env.example server/.env
cp client/.env.example client/.env
```

Create a Supabase project and set the required URL and keys in the environment
files. Do not commit service-role or user credentials.

## Environment Variables

Server:

```text
PORT=4000
CLIENT_ORIGIN=http://localhost:5173
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your-supabase-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-supabase-service-role-key
```

Client:

```text
VITE_API_URL=http://localhost:4000
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-supabase-anon-key
```

## Run Locally

```bash
npm run dev
```

Frontend: `http://localhost:5173`

Backend: `http://localhost:4000`

## Database Setup

Create a `leads` table with the fields required by the application:

```sql
create table leads (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  email text not null,
  company text,
  message text not null,
  source text default 'website',
  created_at timestamptz default now()
);
```

## Testing

No automated tests are currently included.

## Known Limitations

- The current repository snapshot does not include a test suite.
- Supabase schema setup is documented manually.
- AI calling or autonomous agent behavior should not be inferred from the
  repository name or description; the verified implementation is a sales
  website with Supabase-backed routes.

## Future Improvements

- Add API and authentication integration tests
- Add database migrations
- Add CI build verification
- Document deployment and production CORS configuration
