# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a monorepo with two separate applications:
- **backend/**: Hono-based Node.js API server
- **frontend/**: Next.js 16 React application

Both use Bun as the package manager (bun.lock files present) with Node.js 24.12.0 (specified in .tool-versions).

## Commands

### Backend (in `backend/` directory)
```bash
bun install          # Install dependencies
bun run dev          # Start dev server with tsx watch (port 3000)
bun run build        # Compile TypeScript to dist/
bun run start        # Run compiled dist/index.js
```

### Frontend (in `frontend/` directory)
```bash
bun install          # Install dependencies
bun run dev          # Start Next.js dev server
bun run build        # Production build
bun run start        # Start production server
bun run lint         # Run ESLint
```

## Architecture

### Backend
- Uses Hono web framework with `@hono/node-server` for Node.js runtime
- Entry point: `src/index.ts`
- TypeScript with NodeNext module resolution
- Hono's JSX used for templating (jsxImportSource: "hono/jsx")

### Frontend
- Next.js 16 with App Router (`src/app/`)
- React 19 with TypeScript
- Path alias: `@/*` maps to `src/*`
- Uses Geist font family
- ESLint configured with next/core-web-vitals and next/typescript

## Port Conflict Note

Both backend and frontend default to port 3000. When running both, change one of them.
