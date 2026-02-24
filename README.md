# Flaco

Premium, minimalist nutritionist SaaS — a cleaner, more intuitive alternative to existing tools like Avena.

## Tech Stack

- **Backend:** Rails 8 + Ruby 4.0
- **Frontend:** Vue 3 + TypeScript via Inertia.js
- **UI:** shadcn-vue + Tailwind CSS 4
- **Build:** Vite (via `vite_rails` + Bun)
- **DB:** PostgreSQL 17
- **Auth:** Session-based (Authentication Zero)

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) and Docker Compose

## Setup

```bash
# Start all services (Postgres, Redis, Rails + Vite)
docker compose up --build

# In another terminal, create and migrate the database (first time only)
bin/dexec bin/rails db:create db:migrate

# Seed test data (optional)
bin/dexec bin/rails db:seed
```

Open [http://localhost:3000](http://localhost:3000).

## Common Commands

All commands run inside the Docker container via `bin/dexec`:

```bash
bin/dexec bin/rails console          # Rails console
bin/dexec bin/rails db:migrate       # Run migrations
bin/dexec bin/rails db:seed          # Seed database
bin/dexec bin/rails routes           # List routes
bin/dexec bundle exec rspec          # Run backend tests
bin/dexec bun run check              # TypeScript check
bin/dexec bun run lint               # ESLint
```

## Project Structure

Single Rails app — Vue frontend lives in `app/frontend/`. No API mode, no vue-router. Inertia.js bridges Rails controllers to Vue page components.

See [AGENTS.md](AGENTS.md) for architecture details and [ROADMAP.md](ROADMAP.md) for development phases.
