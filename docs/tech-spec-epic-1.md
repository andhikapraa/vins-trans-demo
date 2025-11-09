# Epic Technical Specification: Foundation & Infrastructure

Date: 2025-11-09T01:44:18+00:00
Author: Pras
Epic ID: 1
Status: Draft

---

## Overview

Epic 1 establishes the foundational infrastructure for Vins Trans Demo, creating the technical foundation that enables all subsequent features. This epic focuses on project setup, database schema definition, data import, basic API endpoints, and initial catalog display functionality. The epic addresses FR-1.1 (Vehicle Catalog Display) and FR-5.1 (Vehicle Data Management) from the PRD, providing the core data layer and API infrastructure needed for vehicle discovery and browsing.

The epic is structured as five sequential stories that progressively build the foundation: project setup verification, database schema creation, data import and seeding, API endpoint development, and basic catalog UI implementation. Each story builds upon the previous one, ensuring a solid technical foundation before moving to user-facing enhancements in subsequent epics.

## Objectives and Scope

**In Scope:**
- Verification and validation of existing Better-T-Stack monorepo setup
- Vehicle database schema definition with Drizzle ORM (supporting filtering requirements)
- Vehicle data import from existing website (https://vinstransindonesia.com/)
- Basic tRPC API endpoint for vehicle catalog retrieval
- Responsive vehicle catalog grid display with Next.js
- Image handling and optimization setup
- Type-safe API contracts between frontend and backend
- Database indexing for efficient filtering queries

**Out of Scope:**
- Filter functionality (deferred to Epic 4)
- Price visibility enhancements (deferred to Epic 2)
- WhatsApp integration (deferred to Epic 3)
- Vehicle detail view enhancements (deferred to Epic 5)
- Admin interface for data management (post-MVP)
- Authentication/authorization features (not required for public catalog)
- Advanced search capabilities

## System Architecture Alignment

This epic aligns with the established architecture using Better-T-Stack monorepo structure:

**Components Referenced:**
- `packages/db/` - Database schema and Drizzle ORM setup (Story 1.2)
- `packages/api/` - tRPC router definitions and shared types (Story 1.4)
- `apps/server/` - Hono backend server with tRPC integration (Story 1.4)
- `apps/web/` - Next.js frontend application (Stories 1.1, 1.5)
- `packages/auth/` - Better Auth configuration (Story 1.1, verification only)

**Architecture Constraints:**
- Must use Drizzle ORM for database operations (no raw SQL)
- Must use tRPC for type-safe API communication
- Must follow Better-T-Stack naming conventions (kebab-case files, camelCase functions)
- Database schema must support future filtering requirements (indexes on brand, price, capacity, category)
- Frontend must use Next.js Image component for image optimization
- All API responses must follow tRPC standard format

**Integration Points:**
- Frontend ↔ Backend: tRPC client/server communication
- Backend ↔ Database: Drizzle ORM queries
- Frontend ↔ Images: Next.js Image component with local filesystem storage

## Detailed Design

### Services and Modules

| Module/Service | Responsibility | Inputs | Outputs | Owner |
|----------------|----------------|--------|---------|-------|
| **Database Schema (`packages/db/src/schema/vehicles.ts`)** | Define vehicle data structure | Schema definition | Drizzle schema object | Story 1.2 |
| **Data Import Script (`apps/server/src/scripts/import-vehicles.ts`)** | Extract and import vehicle data from existing website | Website URL, schema | Database records | Story 1.3 |
| **Vehicle Router (`packages/api/src/routers/vehicles.ts`)** | Define tRPC procedures for vehicle operations | tRPC router setup | Type-safe procedures | Story 1.4 |
| **Vehicle Service (`apps/server/src/routers/vehicles.ts`)** | Implement vehicle query logic | Database client | Vehicle data | Story 1.4 |
| **Catalog Page (`apps/web/src/app/(catalog)/page.tsx`)** | Display vehicle catalog grid | tRPC query | Rendered catalog UI | Story 1.5 |
| **VehicleCard Component (`apps/web/src/components/vehicle-card.tsx`)** | Render individual vehicle card | Vehicle data props | Card UI element | Story 1.5 |
| **Image Storage (`apps/web/public/images/vehicles/`)** | Store vehicle images | Image files | Served images | Story 1.3 |

### Data Models and Contracts

**Vehicle Entity Schema:**

```typescript
// packages/db/src/schema/vehicles.ts
import { sqliteTable, text, integer, index } from 'drizzle-orm/sqlite-core';

export const vehicles = sqliteTable('vehicles', {
  id: text('id').primaryKey(),
  name: text('name').notNull(),
  brand: text('brand').notNull(),
  price: integer('price').notNull(), // in rupiah, integer (no decimals)
  capacity: integer('capacity').notNull(), // passenger count
  category: text('category', { enum: ['economy', 'premium', 'luxury'] }).notNull(),
  description: text('description'), // optional
  images: text('images', { mode: 'json' }).$type<string[]>(), // array of image URLs/paths
  features: text('features', { mode: 'json' }).$type<string[]>(), // optional array
  specifications: text('specifications', { mode: 'json' }).$type<Record<string, unknown>>(), // optional JSON
  created_at: integer('created_at', { mode: 'timestamp' }).notNull(),
  updated_at: integer('updated_at', { mode: 'timestamp' }).notNull(),
}, (table) => ({
  brandIdx: index('idx_brand').on(table.brand),
  priceIdx: index('idx_price').on(table.price),
  capacityIdx: index('idx_capacity').on(table.capacity),
  categoryIdx: index('idx_category').on(table.category),
  compositeIdx: index('idx_brand_price_capacity').on(table.brand, table.price, table.capacity),
}));
```

**TypeScript Types:**

```typescript
// packages/api/src/types/vehicles.ts
export type Vehicle = {
  id: string;
  name: string;
  brand: string;
  price: number; // rupiah, integer
  capacity: number;
  category: 'economy' | 'premium' | 'luxury';
  description?: string;
  images: string[];
  features?: string[];
  specifications?: Record<string, unknown>;
  created_at: Date;
  updated_at: Date;
};

export type VehicleCard = Pick<Vehicle, 'id' | 'name' | 'brand' | 'price' | 'capacity' | 'category'> & {
  primaryImage: string; // first image from images array
};
```

**Relationships:**
- Vehicles → Images: One-to-many (images stored as JSON array in vehicle record)
- No foreign key relationships required for MVP

**Indexes:**
- `idx_brand` - For brand filtering (Epic 4)
- `idx_price` - For price range filtering (Epic 4)
- `idx_capacity` - For capacity filtering (Epic 4)
- `idx_category` - For category filtering
- `idx_brand_price_capacity` - Composite index for multi-filter queries (Epic 4)

### APIs and Interfaces

**tRPC Vehicle Router:**

```typescript
// packages/api/src/routers/vehicles.ts
import { z } from 'zod';
import { router, publicProcedure } from '../trpc';
import { Vehicle, VehicleCard } from '../types/vehicles';

export const vehicleRouter = router({
  // Get all vehicles (basic catalog endpoint)
  getAll: publicProcedure
    .query(async ({ ctx }) => {
      const vehicles = await ctx.db.select().from(vehicles);
      return vehicles;
    }),

  // Get vehicle by ID (for future detail view)
  getById: publicProcedure
    .input(z.object({ id: z.string() }))
    .query(async ({ ctx, input }) => {
      const vehicle = await ctx.db.query.vehicles.findFirst({
        where: eq(vehicles.id, input.id),
      });
      return vehicle || null;
    }),
});
```

**API Endpoints:**

| Method | Path | Input | Output | Error Codes |
|--------|------|-------|--------|-------------|
| `getAll` | `vehicle.getAll` | None | `Vehicle[]` | `INTERNAL_SERVER_ERROR` |
| `getById` | `vehicle.getById` | `{ id: string }` | `Vehicle \| null` | `BAD_REQUEST`, `NOT_FOUND` |

**Response Format:**
- Success: Direct data return (tRPC handles serialization)
- Error: tRPC standard error format with `code`, `message`, `data`

**Frontend Usage:**

```typescript
// apps/web/src/app/(catalog)/page.tsx
import { trpc } from '@/utils/trpc';

export default function CatalogPage() {
  const { data: vehicles, isLoading } = trpc.vehicle.getAll.useQuery();
  // Render catalog grid
}
```

### Workflows and Sequencing

**Story 1.1: Project Setup & Infrastructure**
1. Verify Better-T-Stack monorepo structure exists
2. Check all workspaces are configured (`apps/web`, `apps/server`, `packages/*`)
3. Verify dependencies installed (`bun install`)
4. Test development server startup (`bun run dev`)
5. Verify hot reload works for both frontend and backend
6. Test tRPC connection between frontend and backend
7. Verify database connection configured

**Story 1.2: Vehicle Data Model & Schema**
1. Create `packages/db/src/schema/vehicles.ts` with Drizzle schema
2. Define all required fields (id, name, brand, price, capacity, category, etc.)
3. Create indexes on brand, price, capacity, category
4. Create composite index for multi-filter queries
5. Run database migration (`bun run db:push`)
6. Verify schema created successfully in database

**Story 1.3: Vehicle Data Import & Seeding**
1. Create import script (`apps/server/src/scripts/import-vehicles.ts`)
2. Extract vehicle data from https://vinstransindonesia.com/
3. Transform data to match schema structure
4. Categorize vehicles (Economy: < Rp 600K, Premium: Rp 600K-1M, Luxury: > Rp 1M)
5. Validate data (price ranges, capacity limits)
6. Import all vehicles to database
7. Download/store images in `apps/web/public/images/vehicles/`
8. Verify all vehicles imported successfully

**Story 1.4: Basic Vehicle Catalog API Endpoint**
1. Create tRPC router (`packages/api/src/routers/vehicles.ts`)
2. Define `getAll` procedure (returns all vehicles)
3. Define `getById` procedure (returns single vehicle)
4. Implement database queries using Drizzle ORM
5. Add error handling (tRPC standard errors)
6. Test endpoints via tRPC client
7. Verify type safety end-to-end

**Story 1.5: Vehicle Catalog Display (Grid Layout)**
1. Create catalog page (`apps/web/src/app/(catalog)/page.tsx`)
2. Create VehicleCard component (`apps/web/src/components/vehicle-card.tsx`)
3. Implement responsive grid layout (CSS Grid)
4. Add tRPC query hook for vehicle data
5. Implement loading states (skeleton loaders)
6. Add lazy loading for cards below fold
7. Use Next.js Image component for optimization
8. Test responsive design (mobile, tablet, desktop)
9. Verify Core Web Vitals (LCP < 2.5s)
10. Ensure accessibility (keyboard navigation, screen reader support)

## Non-Functional Requirements

### Performance

**Core Web Vitals Targets:**
- Largest Contentful Paint (LCP): < 2.5 seconds (PRD requirement)
- First Input Delay (FID): < 100 milliseconds
- Cumulative Layout Shift (CLS): < 0.1

**API Performance:**
- Vehicle catalog endpoint response time: < 500ms (PRD requirement)
- Database queries optimized with indexes on brand, price, capacity, category
- Image loading: Progressive loading with blur-up placeholder

**Frontend Performance:**
- Initial page load: < 3 seconds on 3G connection
- Lazy loading for vehicle cards below fold
- Next.js Image component for automatic optimization
- Code splitting via Next.js App Router

**Performance Monitoring:**
- Track LCP, FID, CLS via Core Web Vitals API
- Monitor API response times in development
- Use React Query caching for vehicle data

### Security

**Data Protection:**
- Input validation: Zod schemas for all tRPC inputs (Story 1.4)
- SQL injection prevention: Drizzle ORM uses parameterized queries (Story 1.2, 1.4)
- XSS prevention: React escapes by default, sanitize any user inputs
- File upload security: Validate image file types and sizes (Story 1.3)

**API Security:**
- tRPC provides built-in input validation via Zod
- Error messages don't expose internal details
- Rate limiting: Consider for production (post-MVP)

**Image Security:**
- Validate image file types (jpg, png, webp)
- Sanitize image filenames
- Store images in public directory (no sensitive data)

**Development Security:**
- No sensitive data in code or environment variables for this epic
- Database file permissions: Read/write for application only

### Reliability/Availability

**Availability:**
- Self-hosted deployment: Target 99% uptime (standard web application)
- Database: SQLite file-based, no separate server dependency
- Error handling: Graceful degradation for API failures

**Recovery:**
- Database backups: File-based backup strategy (copy SQLite file)
- Image backups: Include image files in backup strategy
- Error recovery: React Query automatic retry (default: 3 retries)

**Degradation Behavior:**
- API failure: Show error state with retry button
- Image loading failure: Show placeholder image
- Database connection failure: Show error message, log error

### Observability

**Logging:**
- Development: Console logging (`console.log`, `console.error`) with context
- Production: Structured JSON logging (future consideration)
- Log levels: Info (normal operations), Error (exceptions), Debug (development only)

**What to Log:**
- API requests/responses (sanitized, no sensitive data)
- Database query errors
- Image loading failures
- Performance metrics (optional, for optimization)

**Error Tracking:**
- Development: Console errors with stack traces
- Production: Consider error tracking service (post-MVP)
- User-facing errors: Logged but displayed as friendly messages

**Metrics:**
- API response times (track in development)
- Page load performance (Core Web Vitals)
- Image load times (optional)

## Dependencies and Integrations

**Core Dependencies:**
- Next.js 16.0.0 - Frontend framework (App Router, SSR, Image optimization)
- React 19.2.0 - UI library
- Hono 4.8.2 - Backend web framework
- tRPC 11.5.0 - Type-safe API layer (client and server)
- Drizzle ORM 0.44.2 - Type-safe database access
- SQLite (libSQL) - File-based database
- Better Auth 1.3.28 - Authentication (verification only in this epic)
- TanStack Query 5.85.5 - Server state management and caching
- Zod 4.1.11 - Schema validation for tRPC inputs
- Tailwind CSS 4.1.10 - Utility-first CSS framework
- shadcn/ui - Component library (via Radix UI)

**Build & Development Tools:**
- Turborepo - Monorepo build system
- Bun 1.3.1 - Package manager and runtime
- TypeScript 5.8.2 - Type safety
- Biome 2.3.4 - Linting and formatting

**External Integrations:**
- Existing website (https://vinstransindonesia.com/) - Source for vehicle data import (Story 1.3)
- No external APIs required for this epic

**Version Constraints:**
- All versions locked via catalog in root package.json
- Workspace dependencies use `workspace:*` protocol
- TypeScript version must be consistent across workspaces

## Acceptance Criteria (Authoritative)

**Story 1.1: Project Setup & Infrastructure**
1. ✅ Better-T-Stack monorepo structure verified and functional
2. ✅ All workspaces configured (`apps/web`, `apps/server`, `packages/*`)
3. ✅ Dependencies installed and working (`bun install` succeeds)
4. ✅ Development server starts successfully (`bun run dev`)
5. ✅ Hot reload works for both frontend and backend
6. ✅ tRPC connection verified between frontend and backend
7. ✅ Database connection configured and working

**Story 1.2: Vehicle Data Model & Schema**
1. ✅ Vehicle schema created with all required fields (id, name, brand, price, capacity, category, description, images, features, specifications, timestamps)
2. ✅ Schema supports filtering by brand, price range, capacity, category
3. ✅ Indexes created on brand, price, capacity, category
4. ✅ Composite index created for multi-filter queries
5. ✅ Schema migrated to database successfully (`bun run db:push`)
6. ✅ Schema validation passes (no invalid field types)

**Story 1.3: Vehicle Data Import & Seeding**
1. ✅ Import script extracts vehicle data from existing website
2. ✅ Data transformed to match schema structure
3. ✅ All vehicles imported (15+ vehicles expected)
4. ✅ Images downloaded and stored in `apps/web/public/images/vehicles/`
5. ✅ Vehicles categorized correctly (Economy: < Rp 600K, Premium: Rp 600K-1M, Luxury: > Rp 1M)
6. ✅ Data validation passes (price ranges: Rp 450K - Rp 1.5M+, capacity limits valid)
7. ✅ All images accessible and properly formatted

**Story 1.4: Basic Vehicle Catalog API Endpoint**
1. ✅ tRPC router created with `getAll` procedure
2. ✅ tRPC router created with `getById` procedure
3. ✅ Endpoint returns list of all vehicles with required fields
4. ✅ Endpoint is type-safe (tRPC end-to-end)
5. ✅ Response time acceptable (< 500ms)
6. ✅ Error handling implemented (tRPC standard errors)
7. ✅ Endpoint accessible from frontend

**Story 1.5: Vehicle Catalog Display (Grid Layout)**
1. ✅ Grid layout displays vehicles responsively (mobile: 1 column, tablet: 2 columns, desktop: 3-4 columns)
2. ✅ Each card shows: image, name, brand, price, capacity
3. ✅ Consistent card spacing and aspect ratio
4. ✅ Lazy loading implemented for cards below fold
5. ✅ Loading state displayed while data fetches
6. ✅ Cards are clickable (navigate to detail view - placeholder for Epic 5)
7. ✅ Images load progressively with placeholder
8. ✅ Page meets Core Web Vitals (LCP < 2.5s)
9. ✅ Accessibility: Keyboard navigation and screen reader support

## Traceability Mapping

| AC # | Acceptance Criteria | Spec Section | Component/API | Test Idea |
|------|-------------------|--------------|---------------|-----------|
| 1.1.1 | Monorepo structure verified | System Architecture Alignment | `apps/web`, `apps/server`, `packages/*` | Verify workspace structure exists |
| 1.1.2 | Development server starts | Workflows and Sequencing | `bun run dev` | Test server startup |
| 1.2.1 | Vehicle schema created | Data Models and Contracts | `packages/db/src/schema/vehicles.ts` | Verify schema file exists and compiles |
| 1.2.2 | Indexes created | Data Models and Contracts | Database indexes | Verify indexes in database |
| 1.3.1 | Vehicle data imported | Workflows and Sequencing | Import script | Verify vehicles in database |
| 1.3.2 | Images stored | Workflows and Sequencing | `apps/web/public/images/vehicles/` | Verify image files exist |
| 1.4.1 | tRPC router created | APIs and Interfaces | `packages/api/src/routers/vehicles.ts` | Test router procedures |
| 1.4.2 | Endpoint response time < 500ms | Non-Functional Requirements - Performance | `vehicle.getAll` | Measure API response time |
| 1.5.1 | Grid layout responsive | Workflows and Sequencing | `apps/web/src/app/(catalog)/page.tsx` | Test responsive breakpoints |
| 1.5.2 | LCP < 2.5s | Non-Functional Requirements - Performance | Catalog page | Measure Core Web Vitals |
| 1.5.3 | Accessibility support | Workflows and Sequencing | VehicleCard component | Test keyboard navigation and screen reader |

## Risks, Assumptions, Open Questions

**Risks:**
1. **Risk:** Existing website structure may change, breaking import script (Story 1.3)
   - **Mitigation:** Create manual import fallback, document data structure
   - **Impact:** Medium - May require manual data entry

2. **Risk:** Image download/optimization may be slow or fail (Story 1.3)
   - **Mitigation:** Implement retry logic, use placeholder images as fallback
   - **Impact:** Low - Can use placeholder images initially

3. **Risk:** Database schema may need changes for future epics
   - **Mitigation:** Schema designed with future filtering in mind (indexes created)
   - **Impact:** Low - Schema is flexible with JSON fields

**Assumptions:**
1. Better-T-Stack monorepo is already set up and functional (Story 1.1)
2. Existing website (https://vinstransindonesia.com/) is accessible for data extraction (Story 1.3)
3. Vehicle data structure is consistent across all vehicles (Story 1.3)
4. Images are available and accessible from existing website (Story 1.3)
5. SQLite database performance is sufficient for MVP scale (100s of vehicles)

**Open Questions:**
1. **Q:** Should we implement pagination in Story 1.4 or defer to later?
   - **Answer:** Defer to post-MVP (not required for MVP scale)

2. **Q:** What image formats should we support? (jpg, png, webp)
   - **Answer:** Support all common formats, optimize to WebP via Next.js Image component

3. **Q:** Should we implement image CDN or use local filesystem?
   - **Answer:** Use local filesystem for MVP (ADR-003), can migrate to CDN later if needed

## Test Strategy Summary

**Test Levels:**
1. **Unit Tests** - Components, utilities, schema validation
2. **Integration Tests** - API endpoints, database queries
3. **E2E Tests** - Critical user flows (optional for MVP)

**Test Frameworks:**
- Vitest 4.0.8 - Unit and integration testing
- React Testing Library - Component testing
- tRPC testing utilities - API endpoint testing

**Coverage Targets:**
- Unit tests: Components (VehicleCard), utilities (price formatting), schema validation
- Integration tests: tRPC procedures, database queries, image handling
- E2E tests: Catalog page load, vehicle display (optional)

**Test Scenarios:**

**Story 1.1:**
- Test development server startup
- Test hot reload functionality
- Test tRPC connection

**Story 1.2:**
- Test schema creation
- Test index creation
- Test database migration

**Story 1.3:**
- Test data import script
- Test data transformation
- Test image download
- Test data validation

**Story 1.4:**
- Test `getAll` procedure returns vehicles
- Test `getById` procedure returns single vehicle
- Test error handling (invalid ID, database error)
- Test response time (< 500ms)

**Story 1.5:**
- Test responsive grid layout (mobile, tablet, desktop)
- Test lazy loading behavior
- Test loading states
- Test image loading and optimization
- Test Core Web Vitals (LCP < 2.5s)
- Test accessibility (keyboard navigation, screen reader)

**Edge Cases:**
- Empty vehicle list
- Missing images
- Invalid vehicle data
- API errors
- Network failures
- Large number of vehicles (performance testing)

