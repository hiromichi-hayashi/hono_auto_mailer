# Hono Auto Mailer

A monorepo containing a Hono backend API and Next.js frontend application.

## Project Structure

```
.
├── backend/     # Hono-based Node.js API server
├── frontend/    # Next.js React application
└── .tool-versions  # asdf version manager config (Node.js 24.12.0)
```

## Tech Stack

### Backend
- [Hono](https://hono.dev/) - Lightweight web framework
- Node.js with `@hono/node-server`
- TypeScript

### Frontend
- [Next.js](https://nextjs.org/) 16
- React 19
- TypeScript
- ESLint

## Requirements

- Node.js 24.12.0 (specified in `.tool-versions`)
- [Bun](https://bun.sh/) package manager

## Getting Started

### Backend

```bash
cd backend
bun install
bun run dev    # Start dev server (port 3000)
```

#### Available Scripts
- `bun run dev` - Start development server with hot reload
- `bun run build` - Compile TypeScript
- `bun run start` - Run production build

### Frontend

```bash
cd frontend
bun install
bun run dev    # Start Next.js dev server
```

#### Available Scripts
- `bun run dev` - Start development server
- `bun run build` - Create production build
- `bun run start` - Start production server
- `bun run lint` - Run ESLint

## Note

Both backend and frontend default to port 3000. When running both simultaneously, configure one to use a different port.
