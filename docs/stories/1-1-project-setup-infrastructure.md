# Story 1.1: Project Setup & Infrastructure

Status: approved

## Story

Sebagai **developer**,
Saya ingin **infrastruktur proyek dan build system dikonfigurasi**,
Agar **semua pekerjaan pengembangan selanjutnya memiliki fondasi yang solid**.

## Acceptance Criteria

1. **Better-T-Stack monorepo structure verified and functional**

   - Struktur monorepo Better-T-Stack terverifikasi dan berfungsi
   - Semua workspace dikonfigurasi dengan benar (`apps/web`, `apps/server`, `packages/*`)

2. **All workspaces configured**

   - Frontend Next.js dikonfigurasi di `apps/web/`
   - Backend Hono dikonfigurasi di `apps/server/`
   - tRPC API layer dikonfigurasi di `packages/api/`
   - Database schema setup dengan Drizzle ORM di `packages/db/`
   - Authentication dikonfigurasi dengan Better Auth di `packages/auth/`

3. **Dependencies installed and working**

   - `bun install` berhasil tanpa error
   - Semua dependencies terpasang dan berfungsi
   - TypeScript configuration properly set up across workspaces

4. **Development server starts successfully**

   - `bun run dev` berhasil menjalankan semua services
   - Frontend server berjalan di port yang dikonfigurasi
   - Backend server berjalan dan dapat diakses

5. **Hot reload works for both frontend and backend**

   - Perubahan di frontend langsung ter-refresh tanpa restart
   - Perubahan di backend langsung ter-reload tanpa restart
   - Hot reload berfungsi untuk semua workspace

6. **tRPC connection verified between frontend and backend**

   - tRPC client di frontend dapat terhubung ke backend
   - Type safety terjaga end-to-end
   - Komunikasi API berfungsi dengan baik

7. **Database connection configured and working**
   - Database connection dikonfigurasi dengan benar
   - Drizzle ORM dapat terhubung ke database
   - Database operations dapat dilakukan

## Tasks / Subtasks

- [ ] **Task 1: Verify Better-T-Stack Monorepo Structure** (AC: #1)

  - [ ] Verifikasi struktur direktori monorepo sesuai Better-T-Stack conventions
  - [ ] Periksa semua workspace (`apps/web`, `apps/server`, `packages/*`) ada dan terkonfigurasi
  - [ ] Verifikasi `package.json` di root dan setiap workspace
  - [ ] Periksa `turbo.json` untuk build system configuration

- [ ] **Task 2: Verify Workspace Configuration** (AC: #2)

  - [ ] Periksa konfigurasi Next.js di `apps/web/`
  - [ ] Periksa konfigurasi Hono di `apps/server/`
  - [ ] Periksa konfigurasi tRPC di `packages/api/`
  - [ ] Periksa konfigurasi Drizzle ORM di `packages/db/`
  - [ ] Periksa konfigurasi Better Auth di `packages/auth/`

- [ ] **Task 3: Install and Verify Dependencies** (AC: #3)

  - [ ] Jalankan `bun install` di root directory
  - [ ] Verifikasi tidak ada error atau warning
  - [ ] Periksa TypeScript configuration di setiap workspace
  - [ ] Verifikasi `tsconfig.json` dan `tsconfig.base.json` terkonfigurasi dengan benar

- [ ] **Task 4: Test Development Server Startup** (AC: #4)

  - [ ] Jalankan `bun run dev` di root directory
  - [ ] Verifikasi frontend server berjalan (default port 3001)
  - [ ] Verifikasi backend server berjalan dan dapat diakses
  - [ ] Periksa log untuk memastikan tidak ada error

- [ ] **Task 5: Test Hot Reload Functionality** (AC: #5)

  - [ ] Buat perubahan kecil di file frontend (`apps/web/src/app/page.tsx`)
  - [ ] Verifikasi perubahan langsung ter-refresh di browser
  - [ ] Buat perubahan kecil di file backend (`apps/server/src/index.ts`)
  - [ ] Verifikasi perubahan langsung ter-reload tanpa restart

- [ ] **Task 6: Verify tRPC Connection** (AC: #6)

  - [ ] Periksa tRPC client setup di `apps/web/src/utils/trpc.ts`
  - [ ] Periksa tRPC server setup di `apps/server/src/index.ts`
  - [ ] Buat test query sederhana dari frontend ke backend
  - [ ] Verifikasi type safety terjaga end-to-end

- [ ] **Task 7: Verify Database Connection** (AC: #7)

  - [ ] Periksa database configuration di `packages/db/`
  - [ ] Periksa `drizzle.config.ts` terkonfigurasi dengan benar
  - [ ] Test database connection dengan query sederhana
  - [ ] Verifikasi Drizzle ORM dapat melakukan operasi database

- [ ] **Task 8: Documentation and Testing** (Testing)
  - [ ] Dokumentasikan hasil verifikasi setiap komponen
  - [ ] Buat test sederhana untuk memverifikasi setup (optional)
  - [ ] Periksa semua acceptance criteria terpenuhi

## Dev Notes

### Architecture Patterns and Constraints

**Monorepo Structure:**

- Proyek menggunakan Better-T-Stack monorepo dengan Turborepo sebagai build system
- Struktur workspace: `apps/*` untuk aplikasi, `packages/*` untuk shared packages
- Semua workspace menggunakan shared TypeScript configuration dari `tsconfig.base.json`

**Technology Stack:**

- Frontend: Next.js 16.0.0 dengan App Router
- Backend: Hono 4.8.2 untuk web framework
- API: tRPC 11.5.0 untuk type-safe API communication
- Database: SQLite dengan Drizzle ORM 0.44.2
- Authentication: Better Auth 1.3.28 (verification only untuk story ini)
- Build System: Turborepo untuk monorepo management
- Package Manager: Bun 1.3.1

**Naming Conventions:**

- Files: `kebab-case.tsx` atau `kebab-case.ts`
- Components: `PascalCase`
- Functions: `camelCase`
- Database tables: `snake_case`, plural

**Source Tree Components:**

- `apps/web/` - Next.js frontend application
- `apps/server/` - Hono backend server
- `packages/api/` - Shared tRPC API logic dan types
- `packages/auth/` - Better Auth configuration
- `packages/db/` - Drizzle ORM schema dan database utilities

### Project Structure Notes

**Alignment dengan Architecture:**

- Struktur proyek mengikuti Better-T-Stack conventions yang sudah ditetapkan
- Semua workspace paths sesuai dengan dokumentasi architecture
- Tidak ada konflik atau variance yang terdeteksi

**Key Files to Verify:**

- `package.json` (root) - Turborepo configuration
- `turbo.json` - Build pipeline configuration
- `tsconfig.base.json` - Shared TypeScript configuration
- `apps/web/package.json` - Next.js dependencies
- `apps/server/package.json` - Hono dependencies
- `packages/api/package.json` - tRPC dependencies
- `packages/db/drizzle.config.ts` - Database configuration
- `packages/auth/src/index.ts` - Auth configuration

### Testing Standards Summary

**Testing Approach:**

- Manual verification untuk story ini (setup verification)
- Unit tests dapat ditambahkan untuk komponen individual (optional)
- Integration tests untuk tRPC connection (optional untuk story ini)

**Verification Checklist:**

- [ ] Monorepo structure verified
- [ ] All workspaces configured
- [ ] Dependencies installed
- [ ] Development server starts
- [ ] Hot reload works
- [ ] tRPC connection verified
- [ ] Database connection verified

### References

- [Source: docs/epics.md#Story-1.1] - Story acceptance criteria dan technical notes
- [Source: docs/tech-spec-epic-1.md#Story-1.1] - Detailed acceptance criteria dari tech spec
- [Source: docs/architecture.md#Project-Structure] - Project structure dan workspace organization
- [Source: docs/architecture.md#Technology-Stack-Details] - Technology stack dan version details
- [Source: docs/architecture.md#Development-Environment] - Development environment setup commands
- [Source: docs/PRD.md#Project-Classification] - Project type dan tech stack requirements

### Learnings from Previous Story

**Status:** First story in epic - no predecessor context

Tidak ada story sebelumnya untuk dijadikan referensi. Story ini adalah story pertama dalam Epic 1 dan akan menjadi foundation untuk semua story selanjutnya.

## Dev Agent Record

### Context Reference

- `docs/stories/1-1-project-setup-infrastructure.context.xml`

### Agent Model Used

{{agent_model_name_version}}

### Debug Log References

### Completion Notes List

### File List
