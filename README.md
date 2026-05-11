# MagdalaApp
Masonic Lodge Management is a membership and administrative platform for Freemasonry in the Philippines.

## Prompt Engineering
**Project:** MagdalaApp (Masonic Lodge Management Platform)
**Role:** Act as a Senior Software Architect and Full-Stack Developer. Initialize a production-ready monorepo codebase for 'MagdalaApp', a membership and administrative platform for Freemasonry in the Philippines.

### 1. Architectural Foundation & Multi-Tenancy
**Database:** Use a single Postgres cluster with Schema-based isolation.

**public schema:** Contains global data (Lodge Registry, License Keys, SuperAdmin accounts, and a features JSONB column for global feature flags).

**tenant schemas:** One per lodge (e.g., lodge_001). Each must contain a lodge_preferences table for tenant-specific business logic (e.g., late_dues_penalty).
Infrastructure: Implement a License Key Mechanism that gates access to features based on Tiers: Legacy (Core only), Modern (Core + Activity Feed/Gallery), and Premium (Modern + Analytics/Voting).

**Utility:** Implement a Next.js utility function getLodgeFeature(lodgeId, featureKey) that aggregates global flags and schema-specific preferences.

**Localization:** Default currency: PHP; Timezone: Asia/Manila.

### 2. Role-Based Access Control (RBAC) & Middleware
**Authentication:** JWT-based Auth (Auth.js/Supabase) encoding tenant_id, role, and tier in the payload.

**Access Enforcement:** Implement a Middleware/Decorator pattern to gate API routes and UI components based on the LicenseKey tier and feature flags.

**Roles:**
SuperAdmin (Global), Admin/Secretary (CRUD), Incumbent Master (Read-only/Approval), Member (Mobile/Read-only).
Handover Logic: Transactional swap for the 'Master' role, demoting the predecessor to 'Past Master'.

### 3. Modular UI & Feature Toggles
**Widget-Based Dashboard:** Next.js (Web) and Flutter (Mobile) must implement a dynamic UI grid.

**Dynamic Unmounting:** The UI must fetch enabled modules from lodge_preferences. If a Secretary disables a module (e.g., "Almoner’s Yield"), the module must be conditionally unmounted/hidden to prevent UI clutter.

### 4. Technical Requirements
**Backend:** Node.js/Next.js API routes, Repository Pattern, Prisma/Drizzle ORM.
**Financials:** ACID-compliant transaction-based ledger for all dues and donations.
**DevOps/Migration Strategy:** Create a migration wrapper script (Node.js) supporting Canary Deployments.
**Functionality:** Ability to run migrations on a specific "Beta" schema first for verification, followed by batch migrations (groups of 10) to ensure high availability.

### 5. Deliverables
**Project File Tree:** Monorepo structure (apps/web, apps/mobile, packages/db, packages/types).
**Database Schema (SQL/ORM):** Including the public.features JSONB column and tenant.lodge_preferences table structure.
**Feature Gate Utility:** The getLodgeFeature implementation and the API Middleware decorator.
**Migration Script:** The script supporting Canary batch migrations.
**API Structure:** Standardized endpoints ready for Web/Mobile consumption.
