# MonoProject Guide

> Minimalist documentation for the AI era.

A high-contrast, multi-page documentation portal designed for onboarding users to AI project management workflows. Built with a focus on typography, readability, and interactive learning.

## Tech Stack

- **Framework:** TanStack Start (React + SSR)
- **Database:** Postgres via Drizzle ORM
- **Styling:** Tailwind CSS
- **UI Components:** shadcn/ui
- **Design Philosophy:** Strict Monochrome (Black & White)

## Features

- **Dynamic Guide Library:** Server-rendered guide listings fetched from the database.
- **Interactive Tutorials:** Step-by-step guides with progress tracking.
- **Minimalist UI:** Distraction-free reading environment.
- **Fast Navigation:** Instant transitions via TanStack Router.

## Getting Started

1. **Clone the repository**
   ```bash
   git clone <repo-url>
   cd monoproject-guide
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Setup Environment**
   Copy `.env.example` to `.env` and configure your `DATABASE_URL`.

4. **Initialize Database**
   ```bash
   npm run db:push
   npm run db:seed  # Populates the app with sample guides
   ```

5. **Start Development Server**
   ```bash
   npm run dev
   ```

## Project Structure

- `app/routes`: TanStack Start file-based routing.
- `app/db`: Drizzle schema and client configuration.
- `app/components`: Reusable UI components.

## Documentation

See [TASKLIST.md](./TASKLIST.md) for the development roadmap and [LEARNINGS.md](./LEARNINGS.md) for architectural decisions.