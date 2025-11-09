# Architecture

## Executive Summary

Vins Trans Demo menggunakan arsitektur full-stack modern dengan Next.js untuk frontend, Hono untuk backend, dan tRPC untuk komunikasi type-safe antara keduanya. Database SQLite digunakan untuk penyimpanan data kendaraan, dengan Drizzle ORM untuk type-safe database access. Arsitektur ini dirancang untuk mendukung filtering real-time, mobile-first responsive design, dan self-hosted deployment dengan pendekatan yang sederhana dan mudah dirawat.

## Project Initialization

Proyek ini menggunakan Better-T-Stack monorepo yang sudah dikonfigurasi. Tidak ada perintah initialization tambahan yang diperlukan - proyek sudah siap untuk development.

**Struktur Monorepo:**

- `apps/web/` - Next.js frontend application
- `apps/server/` - Hono backend server
- `packages/api/` - Shared tRPC API logic
- `packages/auth/` - Better Auth authentication
- `packages/db/` - Drizzle ORM schema dan database utilities

## Decision Summary

| Category           | Decision                     | Version | Affects Epics   | Rationale                                            |
| ------------------ | ---------------------------- | ------- | --------------- | ---------------------------------------------------- |
| Frontend Framework | Next.js                      | 16.0.0  | All             | App Router, SSR/SSG, Image optimization built-in     |
| Styling            | Tailwind CSS                 | 4.1.10  | All             | Utility-first, mobile-first responsive design        |
| Component Library  | shadcn/ui                    | Latest  | All             | Accessible, customizable, matches UX spec            |
| Backend Framework  | Hono                         | 4.8.2   | All             | Fast, lightweight, compatible with tRPC              |
| API Layer          | tRPC                         | 11.5.0  | All             | Type-safe end-to-end, eliminates API contract issues |
| ORM                | Drizzle ORM                  | 0.44.2  | All             | Type-safe, lightweight, SQL-like queries             |
| Database           | SQLite (libSQL)              | Latest  | All             | Simple, file-based, perfect for self-hosted          |
| Authentication     | Better Auth                  | 1.3.28  | Auth features   | Modern auth solution, works with SQLite              |
| State Management   | React Query (TanStack Query) | 5.85.5  | Filter, Catalog | Server state management, caching, sync               |
| Image Storage      | Local Filesystem             | N/A     | Catalog, Detail | Simple, no external dependencies                     |
| Error Handling     | tRPC Standard + Toast        | N/A     | All             | Consistent error format, user-friendly UI feedback   |
| Logging            | Console (dev) / JSON (prod)  | N/A     | All             | Simple, no extra dependencies                        |
| Date/Time          | Intl.DateTimeFormat          | Native  | All             | Native JS, Jakarta timezone support                  |
| Testing            | Vitest                       | 4.0.8   | All             | Fast, Vite-based, works with Bun                     |
| Deployment         | Self-hosted                  | N/A     | All             | Full control, no vendor lock-in                      |

## Project Structure

```
vins-trans-demo/
├── apps/
│   ├── web/                          # Next.js frontend
│   │   ├── src/
│   │   │   ├── app/                  # App Router pages
│   │   │   │   ├── (catalog)/       # Vehicle catalog routes
│   │   │   │   ├── layout.tsx       # Root layout
│   │   │   │   └── page.tsx         # Homepage
│   │   │   ├── components/
│   │   │   │   ├── ui/              # shadcn/ui components
│   │   │   │   ├── vehicle-card.tsx # Vehicle card component
│   │   │   │   ├── filter-section.tsx # Filter UI
│   │   │   │   └── image-gallery.tsx # Image gallery
│   │   │   ├── lib/
│   │   │   │   ├── utils.ts         # Utility functions
│   │   │   │   └── filters.ts       # Filter state management
│   │   │   └── utils/
│   │   │       └── trpc.ts          # tRPC client setup
│   │   ├── public/
│   │   │   └── images/              # Local vehicle images
│   │   └── package.json
│   └── server/                       # Hono backend
│       ├── src/
│       │   ├── routers/
│       │   │   └── vehicles.ts       # Vehicle tRPC router
│       │   └── index.ts             # Server entry point
│       └── package.json
├── packages/
│   ├── api/                          # Shared API types
│   │   ├── src/
│   │   │   ├── routers/
│   │   │   │   └── index.ts         # tRPC router aggregation
│   │   │   └── context.ts           # tRPC context
│   │   └── package.json
│   ├── auth/                         # Better Auth setup
│   │   ├── src/
│   │   │   └── index.ts             # Auth configuration
│   │   └── package.json
│   └── db/                           # Database schema
│       ├── src/
│       │   ├── schema/
│       │   │   ├── vehicles.ts      # Vehicle schema
│       │   │   └── index.ts          # Schema exports
│       │   └── index.ts              # Database client
│       ├── drizzle.config.ts         # Drizzle config
│       └── package.json
├── docs/                              # Project documentation
│   ├── PRD.md
│   ├── epics.md
│   ├── architecture.md               # This file
│   └── ux-design-specification.md
├── package.json                      # Root package.json
├── turbo.json                        # Turborepo config
└── tsconfig.base.json               # Shared TypeScript config
```

## Epic to Architecture Mapping

| Epic                                        | Architecture Components                                       | Key Technologies                      |
| ------------------------------------------- | ------------------------------------------------------------- | ------------------------------------- |
| Epic 1: Foundation & Infrastructure         | Database schema, tRPC endpoints, basic catalog display        | Drizzle ORM, SQLite, tRPC, Next.js    |
| Epic 2: Price Visibility & Simplified Cards | Vehicle card component, price display utilities, hero section | Next.js, Tailwind CSS, shadcn/ui Card |
| Epic 3: Booking & Contact Integration       | WhatsApp deep linking, contact pages                          | Next.js Link, URL utilities           |
| Epic 4: Filter System                       | Filter state management, URL sync, tRPC filtering             | React Query, useSearchParams, tRPC    |
| Epic 5: Enhanced Detail Viewing             | Image gallery, lightbox, detail modal                         | Next.js Image, shadcn/ui Dialog       |

## Technology Stack Details

### Core Technologies

**Frontend:**

- **Next.js 16.0.0** - React framework dengan App Router
  - Server-side rendering untuk SEO
  - Image optimization built-in
  - API routes untuk server-side logic
- **React 19.2.0** - UI library
- **Tailwind CSS 4.1.10** - Utility-first CSS framework
- **shadcn/ui** - Component library berbasis Radix UI
- **TanStack Query 5.85.5** - Server state management dan caching

**Backend:**

- **Hono 4.8.2** - Web framework untuk backend
- **tRPC 11.5.0** - End-to-end type-safe APIs
- **Better Auth 1.3.28** - Authentication solution

**Database:**

- **SQLite (via libSQL)** - File-based database
- **Drizzle ORM 0.44.2** - Type-safe ORM

**Build & Development:**

- **Turborepo** - Monorepo build system
- **Bun** - Package manager dan runtime
- **TypeScript 5.8.2** - Type safety
- **Vitest 4.0.8** - Testing framework

**Testing:**

- **Vitest 4.0.8** - Fast unit and integration testing
- **React Testing Library** - Component testing utilities
- **@testing-library/react** - React component testing helpers

### Integration Points

**Frontend ↔ Backend:**

- tRPC client di frontend (`apps/web/src/utils/trpc.ts`)
- tRPC server di backend (`apps/server/src/routers/`)
- Shared types di `packages/api/`

**Backend ↔ Database:**

- Drizzle ORM client (`packages/db/src/index.ts`)
- Schema definitions (`packages/db/src/schema/`)
- Database migrations via Drizzle Kit

**Authentication:**

- Better Auth client di frontend (`apps/web/src/lib/auth-client.ts`)
- Better Auth server di backend (`packages/auth/`)
- Database schema untuk auth tables (`packages/db/src/schema/auth.ts`)

## Implementation Patterns

These patterns ensure consistent implementation across all AI agents:

### Naming Patterns

**API Routes (tRPC):**

- Router names: `camelCase` (e.g., `vehicleRouter`)
- Procedure names: `camelCase` (e.g., `getAll`, `getById`, `filterVehicles`)
- Input/output types: `PascalCase` with suffix (e.g., `VehicleInput`, `VehicleOutput`)

**Database:**

- Table names: `snake_case`, plural (e.g., `vehicles`, `vehicle_images`)
- Column names: `snake_case` (e.g., `vehicle_id`, `created_at`)
- Foreign keys: `{table}_id` (e.g., `vehicle_id`)

**Components:**

- Component files: `kebab-case.tsx` (e.g., `vehicle-card.tsx`)
- Component names: `PascalCase` (e.g., `VehicleCard`)
- Props interfaces: `{Component}Props` (e.g., `VehicleCardProps`)

**Utilities:**

- Utility files: `kebab-case.ts` (e.g., `format-price.ts`)
- Function names: `camelCase` (e.g., `formatPrice`, `parseFilters`)

**URLs/Routes:**

- Route paths: `kebab-case` (e.g., `/vehicles`, `/vehicle-detail`)
- Query parameters: `camelCase` (e.g., `?brand=toyota&minPrice=500000`)

### Structure Patterns

**Component Organization:**

- Co-locate components with their pages when page-specific
- Shared components in `apps/web/src/components/`
- UI primitives in `apps/web/src/components/ui/` (shadcn/ui)

**Test Organization:**

- Test files: `*.test.ts` or `*.spec.ts` co-located with source files
- Test utilities: `apps/web/src/__tests__/utils/`
- Test setup: `vitest.config.ts` in root or workspace-specific configs
- Test coverage: Use Vitest's built-in coverage reporting

**API Organization:**

- One router per domain (e.g., `vehicles.ts`)
- Routers aggregated in `packages/api/src/routers/index.ts`
- Shared types in `packages/api/src/types/`

**Database Organization:**

- One schema file per domain (e.g., `vehicles.ts`)
- Schema files in `packages/db/src/schema/`
- Migrations in `packages/db/src/migrations/`

### Format Patterns

**API Responses (tRPC):**

- Success: Direct data return (tRPC handles wrapping)
- Error: tRPC standard error format with `code`, `message`, `data`
- No custom wrapper - use tRPC's built-in format

**Error Format:**

```typescript
// tRPC error structure
{
  code: 'BAD_REQUEST' | 'NOT_FOUND' | 'INTERNAL_SERVER_ERROR',
  message: string,
  data?: { field?: string, details?: unknown }
}
```

**Date Format:**

- Database: ISO 8601 strings (e.g., `2024-11-09T10:30:00+07:00`)
- Display: Formatted using `Intl.DateTimeFormat` with Jakarta timezone
- Example: `new Intl.DateTimeFormat('id-ID', { timeZone: 'Asia/Jakarta' })`

**Price Format:**

- Display: `Rp XXX,XXX` (e.g., `Rp 450,000`)
- Storage: Integer (rupiah, no decimals)
- Format function: `formatPrice(price: number): string`

### Communication Patterns

**Filter State Management:**

- Client state: React Query for server state
- URL sync: `useSearchParams` from Next.js
- Pattern: Filter changes → Update URL → React Query refetch
- Example: `?brand=toyota&minPrice=500000&maxPrice=1000000&capacity=7`

**Component Communication:**

- Props for parent → child
- Callbacks for child → parent
- React Query for server data
- Context only if needed across many components (avoid overuse)

**Event Handling:**

- Event handlers: `handle{Action}` (e.g., `handleFilterChange`)
- Async handlers: `async handle{Action}` with error handling
- Use shadcn/ui toast for user feedback

### Lifecycle Patterns

**Loading States:**

- Use React Query's `isLoading` / `isFetching`
- Show skeleton loaders (shadcn/ui Skeleton component)
- Disable interactive elements during loading

**Error Recovery:**

- React Query automatic retry (default: 3 retries)
- User-triggered retry button in error states
- Graceful degradation (show cached data if available)

**Data Fetching:**

- Use React Query hooks (`useQuery`, `useMutation`)
- Prefetch on hover for detail views
- Cache vehicle list, refetch on filter change

### Location Patterns

**Static Assets:**

- Images: `apps/web/public/images/vehicles/`
- Naming: `{vehicle-id}-{index}.jpg` (e.g., `toyota-avanza-1.jpg`)
- Favicon, etc.: `apps/web/public/`

**API Routes:**

- tRPC procedures: `packages/api/src/routers/{domain}.ts`
- Server handlers: `apps/server/src/routers/{domain}.ts`

**Environment Variables:**

- `.env` files in `apps/server/`
- Prefix: `NEXT_PUBLIC_` for client-side variables
- Example: `DATABASE_URL`, `NEXT_PUBLIC_API_URL`

### Consistency Patterns

**Date Display:**

- Format: Use `Intl.DateTimeFormat('id-ID', { timeZone: 'Asia/Jakarta' })`
- Relative dates: "2 hari lalu" for recent items
- Absolute dates: "9 November 2024" for specific dates

**Logging:**

- Development: `console.log`, `console.error` with context
- Production: Structured JSON logs
- Format: `{ level, message, timestamp, context }`

**User-Facing Errors:**

- Display: shadcn/ui toast notifications
- Message: User-friendly, actionable (e.g., "Gagal memuat data. Silakan coba lagi.")
- Technical details: Logged, not shown to user

**Loading Messages:**

- Generic: "Memuat..." for standard loading
- Specific: "Memuat kendaraan..." for contextual loading
- Use shadcn/ui Skeleton components

### Testing Patterns

**Test File Naming:**

- Unit tests: `{component}.test.tsx` or `{utility}.test.ts` co-located with source
- Integration tests: `{feature}.integration.test.ts` in `__tests__/integration/`
- E2E tests: `{feature}.e2e.test.ts` in `__tests__/e2e/` (if using Playwright/Cypress)

**Test Structure:**

```typescript
// Example: vehicle-card.test.tsx
import { describe, it, expect, vi } from "vitest";
import { render, screen } from "@testing-library/react";
import { VehicleCard } from "./vehicle-card";

describe("VehicleCard", () => {
  it("displays vehicle name and price", () => {
    // Test implementation
  });
});
```

**Testing Utilities:**

- React Testing Library for component testing
- Vitest mocks for tRPC procedures: `vi.mock('@/utils/trpc')`
- Mock React Query: Use `@tanstack/react-query` test utilities
- Mock Next.js: Use `next-router-mock` for routing tests

**Test Coverage:**

- Unit tests: Components, utilities, hooks
- Integration tests: API endpoints, filter state management
- E2E tests: Critical user flows (optional for MVP)

**Mocking Strategy:**

- Mock tRPC procedures at router level
- Mock external services (WhatsApp links) in tests
- Use MSW (Mock Service Worker) for API mocking if needed
- Mock database: Use in-memory SQLite for tests

**Test Commands:**

```bash
# Run all tests
bun test

# Run tests in watch mode
bun test --watch

# Run tests with coverage
bun test --coverage

# Run specific test file
bun test vehicle-card.test.tsx
```

## Consistency Rules

### Naming Conventions

**Files:**

- Components: `kebab-case.tsx` (e.g., `vehicle-card.tsx`)
- Utilities: `kebab-case.ts` (e.g., `format-price.ts`)
- Types: `kebab-case.ts` or co-located with component

**Variables:**

- `camelCase` for variables and functions
- `PascalCase` for components and types
- `UPPER_SNAKE_CASE` for constants
- `_prefix` for private/internal variables

**Database:**

- Tables: `snake_case`, plural
- Columns: `snake_case`
- Indexes: `idx_{table}_{column}`

### Code Organization

**Component Structure:**

```typescript
// 1. Imports (external, then internal)
// 2. Types/interfaces
// 3. Component
// 4. Exports
```

**File Exports:**

- Default export for main component
- Named exports for utilities/types
- Barrel exports (`index.ts`) for directories

**Import Order:**

1. External dependencies (React, Next.js, etc.)
2. Internal packages (`@vins-trans-demo/*`)
3. Relative imports (`./`, `../`)
4. Types (with `type` keyword when possible)

### Error Handling

**API Errors (tRPC):**

- Use tRPC's `TRPCError` for server errors
- Error codes: `BAD_REQUEST`, `NOT_FOUND`, `INTERNAL_SERVER_ERROR`
- Include helpful messages and optional data

**Client Errors:**

- Try-catch for async operations
- Show toast notification for user-facing errors
- Log technical details to console (dev) or logging service (prod)

**Error Boundaries:**

- Use React Error Boundary for component tree errors
- Fallback UI: "Terjadi kesalahan. Silakan refresh halaman."

**Error Boundary Implementation:**

Create error boundary component: `apps/web/src/components/error-boundary.tsx`

```typescript
"use client";

import { Component, ReactNode } from "react";
import { Button } from "@/components/ui/button";

interface ErrorBoundaryProps {
  children: ReactNode;
  fallback?: ReactNode;
}

interface ErrorBoundaryState {
  hasError: boolean;
  error?: Error;
}

export class ErrorBoundary extends Component<
  ErrorBoundaryProps,
  ErrorBoundaryState
> {
  constructor(props: ErrorBoundaryProps) {
    super(props);
    this.state = { hasError: false };
  }

  static getDerivedStateFromError(error: Error): ErrorBoundaryState {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, errorInfo: React.ErrorInfo) {
    console.error("ErrorBoundary caught an error:", error, errorInfo);
    // Log to error reporting service in production
  }

  render() {
    if (this.state.hasError) {
      return (
        this.props.fallback || (
          <div className="flex flex-col items-center justify-center min-h-[400px] p-8">
            <h2 className="text-xl font-semibold mb-4">Terjadi kesalahan</h2>
            <p className="text-muted-foreground mb-4">
              Maaf, terjadi kesalahan yang tidak terduga. Silakan refresh
              halaman.
            </p>
            <Button onClick={() => window.location.reload()}>
              Refresh Halaman
            </Button>
          </div>
        )
      );
    }

    return this.props.children;
  }
}
```

**Usage Pattern:**

- Wrap root layout or major sections with ErrorBoundary
- Use in `apps/web/src/app/layout.tsx` to catch app-wide errors
- Use around specific features for granular error handling
- Log errors to console (dev) or error service (prod)

### Logging Strategy

**Development:**

- Console logging with `console.log`, `console.error`
- Include context: function name, parameters, error details
- Use different log levels for different severity

**Production:**

- Structured JSON logging
- Include: timestamp, level, message, context
- Avoid logging sensitive data (passwords, tokens)

**What to Log:**

- API requests/responses (sanitized)
- Errors with stack traces
- Important user actions (filter changes, bookings)
- Performance metrics (optional, for optimization)

## Data Architecture

### Vehicle Schema

```typescript
// packages/db/src/schema/vehicles.ts
{
  id: string (primary key)
  name: string (required)
  brand: string (required, indexed)
  price: number (required, indexed) // in rupiah, integer
  capacity: number (required, indexed) // passenger count
  category: 'economy' | 'premium' | 'luxury' (required, indexed)
  description: text (optional)
  images: string[] (array of image URLs/paths)
  features: string[] (optional)
  specifications: json (optional)
  created_at: timestamp
  updated_at: timestamp
}
```

### Relationships

- Vehicles → Images: One-to-many (images stored as array in vehicle record)
- No complex relationships needed for MVP

### Indexes

- `brand` - For brand filtering
- `price` - For price range filtering
- `capacity` - For capacity filtering
- `category` - For category filtering
- Composite index on `(brand, price, capacity)` for multi-filter queries

## API Contracts

### Vehicle Endpoints (tRPC)

**Get All Vehicles:**

```typescript
vehicleRouter.getAll.query({
  // No input - returns all vehicles
});
// Returns: Vehicle[]
```

**Get Vehicle by ID:**

```typescript
vehicleRouter.getById.query({
  id: string,
});
// Returns: Vehicle | null
```

**Filter Vehicles:**

```typescript
vehicleRouter.filterVehicles.query({
  brand?: string[]
  minPrice?: number
  maxPrice?: number
  minCapacity?: number
  maxCapacity?: number
  category?: 'economy' | 'premium' | 'luxury'
})
// Returns: Vehicle[]
```

### Response Format

**Success Response:**

- Direct data return (tRPC handles serialization)
- Type-safe based on procedure return type

**Error Response:**

- tRPC standard error format
- Includes: code, message, optional data
- Client receives typed error via tRPC client

## Security Architecture

### Authentication

- Better Auth handles authentication
- Session-based auth (cookies)
- Protected routes via middleware

### Authorization

- Admin routes: Require authenticated admin user
- Public routes: Vehicle catalog is public
- Future: Role-based access control if needed

### Data Protection

- Input validation: Zod schemas for all inputs
- SQL injection: Prevented by Drizzle ORM (parameterized queries)
- XSS: React escapes by default, sanitize user inputs
- CSRF: Handled by Better Auth

### WhatsApp Integration Security

- URL validation for WhatsApp deep links
- Sanitized message templates
- Rate limiting (future consideration)

## Performance Considerations

### Frontend Performance

- **Image Optimization:** Next.js Image component with automatic optimization
- **Code Splitting:** Automatic via Next.js App Router
- **Lazy Loading:** Vehicle cards below fold, images on demand
- **Caching:** React Query caching for vehicle data

### Backend Performance

- **Database Queries:** Indexed columns for filtering
- **Response Caching:** React Query handles client-side caching
- **Pagination:** Consider for large vehicle lists (future)

### Core Web Vitals Targets

- **LCP:** < 2.5s (optimized images, server-side rendering)
- **FID:** < 100ms (minimal JavaScript, efficient event handlers)
- **CLS:** < 0.1 (proper image aspect ratios, skeleton loaders)

## Deployment Architecture

### Self-Hosted Setup

**Server Requirements:**

- Node.js 18+ or Bun runtime
- SQLite database file
- Reverse proxy (Nginx/Caddy) for SSL
- Process manager (PM2/systemd) for backend

**Deployment Steps:**

1. Build frontend: `cd apps/web && npm run build`
2. Build backend: `cd apps/server && npm run build`
3. Copy built files to server
4. Set environment variables
5. Run migrations: `npm run db:migrate`
6. Start services with PM2/systemd
7. Configure reverse proxy

**File Structure on Server:**

```
/var/www/vins-trans-demo/
├── apps/web/.next/          # Built Next.js app
├── apps/server/dist/        # Built backend
├── packages/db/local.db    # SQLite database
└── .env                    # Environment variables
```

### Environment Variables

**Required:**

- `DATABASE_URL` - SQLite database path
- `NEXT_PUBLIC_API_URL` - Backend API URL
- `AUTH_SECRET` - Better Auth secret key

**Optional:**

- `NODE_ENV` - Environment (production/development)
- `LOG_LEVEL` - Logging level (info/debug/error)

## Development Environment

### Prerequisites

- **Bun** 1.3.1+ (package manager and runtime)
- **Node.js** 18+ (if not using Bun)
- **Git** for version control
- **SQLite** for local database

### Setup Commands

```bash
# Install dependencies
bun install

# Start development servers
bun run dev

# Start only frontend
bun run dev:web

# Start only backend
bun run dev:server

# Database operations
bun run db:push        # Push schema changes
bun run db:studio      # Open Drizzle Studio
bun run db:generate    # Generate migrations
bun run db:migrate     # Run migrations

# Testing
bun test               # Run all tests
bun test --watch       # Run tests in watch mode
bun test --coverage    # Run tests with coverage
```

### Development Workflow

1. Make changes in respective workspace
2. Hot reload automatically applies changes
3. Test locally at `http://localhost:3001` (frontend)
4. Backend API available at configured port
5. Database changes via Drizzle migrations

## Architecture Decision Records (ADRs)

### ADR-001: Better-T-Stack Monorepo Foundation

**Decision:** Use Better-T-Stack as project foundation instead of creating from scratch.

**Rationale:**

- Provides Next.js, Hono, tRPC, Drizzle, Better Auth pre-configured
- Monorepo structure supports code sharing
- Reduces setup time and configuration complexity
- Aligns with project requirements

**Consequences:**

- All architectural decisions must work within Better-T-Stack structure
- Some decisions already made (Next.js, tRPC, Tailwind)
- Customization needed for vehicle-specific features

### ADR-002: SQLite for Database

**Decision:** Use SQLite (via libSQL) for data persistence.

**Rationale:**

- Simple, file-based database perfect for self-hosted deployment
- No separate database server needed
- Sufficient for vehicle catalog scale (100s of vehicles)
- Easy backups (just copy database file)

**Consequences:**

- No concurrent write limitations for this use case
- Easy to migrate to PostgreSQL if needed later
- File-based backup strategy

### ADR-003: Local Filesystem for Images

**Decision:** Store vehicle images in local filesystem (`public/images/`).

**Rationale:**

- Simple, no external dependencies
- Works well with Next.js Image component
- Easy to manage and backup
- Can migrate to CDN later if needed

**Consequences:**

- Images served from same server
- Consider CDN for production if traffic grows
- Backup strategy must include image files

### ADR-004: React Query + URL State for Filters

**Decision:** Use React Query for server state and Next.js `useSearchParams` for URL sync.

**Rationale:**

- React Query already in stack
- URL sync enables shareable filtered views
- Browser back/forward navigation works
- Simple, standard pattern

**Consequences:**

- Filter state must sync between React Query and URL
- URL parameters become source of truth
- Need utility functions for URL ↔ filter state conversion

### ADR-005: Simple Error Handling Strategy

**Decision:** Use tRPC standard errors + shadcn/ui toast for user feedback.

**Rationale:**

- tRPC provides consistent error format
- Toast notifications are non-intrusive
- No custom error handling infrastructure needed
- Matches UX spec requirements

**Consequences:**

- All errors follow tRPC format
- User-facing errors must be translated to friendly messages
- Technical errors logged separately

### ADR-006: Self-Hosted Deployment

**Decision:** Deploy application on self-hosted server.

**Rationale:**

- Full control over infrastructure
- No vendor lock-in
- Cost-effective for small scale
- SQLite works well for self-hosted

**Consequences:**

- Must handle SSL, reverse proxy, process management
- Backup strategy is developer's responsibility
- Scaling requires manual intervention
- Monitoring must be set up separately

---

## Version Verification Note

**Version Source:** Technology versions in this document are verified from project `package.json` files and reflect the actual installed versions in the Better-T-Stack monorepo setup. Versions were confirmed on project initialization date (2025-11-09).

**Version Update Process:** When updating dependencies, update both `package.json` files and this architecture document to maintain consistency.

---

_Generated by BMAD Decision Architecture Workflow v1.3.2_
_Date: 2025-11-09_
_Versions Verified: 2025-11-09 (from package.json)_
_For: Pras_
