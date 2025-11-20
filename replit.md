# 古文単語クラス対抗戦 (Classical Japanese Vocabulary Quiz)

## Overview

This is a gamified educational web application for learning classical Japanese vocabulary. The application presents a time-attack quiz format where students compete on a leaderboard by correctly matching classical Japanese words (古文) with their modern meanings. The app combines traditional Japanese aesthetics with modern Material Design principles to create an engaging learning experience.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework & Rendering**
- **React 18** with TypeScript for type-safe component development
- **Single-Page Application (SPA)** using Wouter for lightweight client-side routing
- **Vite** as the build tool and development server, providing fast HMR and optimized production builds
- **Tailwind CSS** for utility-first styling with custom design tokens

**State Management**
- **TanStack Query (React Query)** for server state management, caching, and data synchronization
- Local component state with React hooks for UI-specific state (quiz progress, timer, lives)
- No global state management library needed due to simple state requirements

**UI Component System**
- **shadcn/ui** component library built on Radix UI primitives
- Accessible, customizable components following the "New York" style variant
- Custom theming via CSS variables defined in Tailwind config
- Components aliased to `@/components` for clean imports

**Design System**
- Hybrid approach combining Material Design with Japanese classical aesthetic
- Typography: 'Zen Old Mincho' serif font for Japanese text/headers, system sans-serif for UI elements
- Card-based layout with maximum width constraint (`max-w-md`) for focused quiz experience
- Responsive spacing using Tailwind's standardized scale

### Backend Architecture

**Server Framework**
- **Express.js** with TypeScript for RESTful API endpoints
- Middleware pipeline for JSON parsing, raw body capture, and request logging
- Custom logging system with timestamp formatting for development visibility

**API Design**
- RESTful endpoints for score management:
  - `GET /api/scores` - Retrieve top 50 scores for leaderboard
  - `POST /api/scores` - Submit new quiz completion score
- JSON request/response format with validation via Zod schemas
- Error handling with appropriate HTTP status codes (400 for validation, 500 for server errors)

**Application Architecture Pattern**
- Clear separation between routes (`routes.ts`), storage layer (`storage.ts`), and database connection (`db.ts`)
- Repository pattern via `IStorage` interface for data access abstraction
- Centralized schema definitions in shared directory for client/server consistency

### Data Storage Solutions

**Database**
- **PostgreSQL** (via Neon serverless) for production data persistence
- **Drizzle ORM** for type-safe database queries and schema management
- WebSocket-based connection pooling using `@neondatabase/serverless`

**Schema Design**
- Single `scores` table with fields:
  - `id`: UUID primary key (auto-generated)
  - `name`: Player name (text, 1-20 characters)
  - `score`: Integer score value
  - `createdAt`: Timestamp for submission tracking
- Vocabulary data stored in-memory as TypeScript constants (CSV format parsed in frontend)
- Leaderboard limited to top 50 scores via query ordering and limiting

**Migration Strategy**
- Drizzle Kit for schema migrations (configured in `drizzle.config.ts`)
- Schema definitions using `drizzle-zod` for automatic validation schema generation
- Push-based deployment via `npm run db:push`

### Content Management

**Vocabulary Data Approach**
- Teacher-editable CSV data embedded directly in `quiz.tsx` component
- Format: Tab-separated values (word, meaning, category)
- Parsed and shuffled client-side for quiz generation
- No database storage for vocabulary allows easy content updates without migrations
- Trade-off: All students see the same word set (no personalization), but enables simpler teacher workflow

### External Dependencies

**Third-Party Services**
- **Neon Database** - Serverless PostgreSQL hosting with WebSocket support
- No authentication service (anonymous gameplay)
- No external APIs for quiz content

**Key Libraries**
- **React Query** - Server state synchronization and caching
- **Radix UI** - Accessible component primitives (18+ components)
- **Drizzle ORM** - PostgreSQL ORM with TypeScript support
- **Zod** - Runtime schema validation for forms and API requests
- **Wouter** - Lightweight routing (2KB alternative to React Router)
- **Tailwind CSS** - Utility-first CSS framework
- **shadcn/ui** - Pre-built component library

**Development Tools**
- **TypeScript** - Type safety across full stack
- **esbuild** - Fast server-side bundling for production
- **tsx** - TypeScript execution for development server
- **Replit plugins** - Development tooling (error overlay, cartographer, dev banner)

**Font Dependencies**
- Google Fonts: "Zen Old Mincho" for Japanese typography
- System font stack for UI consistency across platforms