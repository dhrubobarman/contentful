# Content Platform — Implementation Plan

## Purpose
Create a Hono (TypeScript) backend for a content platform backed by MongoDB with authentication BetterAuth and organization-scoped role-based access control (super-admin, admin, editor, viewer). The system supports Organizations → Spaces → ContentTypes → Entries + Assets and references between entries.

## High-level milestones

- authentication provider and flow BetterAuth.
- Scaffold Hono + TypeScript project and add essential dependencies.
- Implement MongoDB connection and Mongoose models for domain objects.
- Integrate authentication and sessions; implement RBAC checks scoped to organizations/spaces.
- Build REST/Next API routes for organizations, spaces, content models, entries, assets, invites, and policies.
- Implement invite flow and organization membership management.
- Implement asset upload (local + optional S3) and serve assets securely.
- Create a minimal UI: dashboard, org management, content model editor, entry editor.
- Seed data and write basic tests + README.

## Phased Plan (detailed)

Phase 0 — Decision & scaffold
- auth provider BetterAuth.
- Run: `npm create hono@latest -- --template=cloudflare-workers` or initialize with `npm init hono`.

Phase 1 — Core infra
- Add dependencies: `hono`, `mongoose`, `zod`, `multer`, `aws-sdk` (optional), `bcrypt`, `jsonwebtoken`, `betterauth` (SDK) or provider SDK.
- Add env vars and `.env.sample`.
- Implement DB connector at `lib/mongodb.ts`.

Phase 2 — Data models (Mongoose)
Define models (documents + indexes):
- `User`: name, email, passwordHash (if local), providerId, globalRoles (array - e.g., super-admin), organizations [{ orgId, role }], createdAt.
- `Permissions`: resource, create, read, update, delete
- `Organization`: name, slug, owners (user refs), policies (object), createdAt.
- `Space`: organizationRef, name, slug, description.
- `ContentType`: spaceRef, name, slug, fields [{ id, name, type, validations }], displayField.
- `Entry`: contentTypeRef, spaceRef, fields (mixed / JSON), references (array of { fieldId, entryRef }), createdBy, updatedBy, status, publishedAt.
- `Asset`: spaceRef, organizationRef, filename, url, contentType, size, metadata, uploadedBy.
- `Invite`: orgRef, email, role, token, expiresAt, status.
- `Policy` (optional separate collection) or embedded in `Organization` to manage defaults and permission rules.

Phase 3 — Auth & RBAC
- Wire auth provider to Hono middleware and session handling (use Hono middleware for protected routes).
- Implement helper `lib/auth.ts` with functions: `requireAuth`, `getSessionUser`, `assertOrgRole(user, orgId, roles[])`.
- Roles: `super-admin` (global), `admin` (org-scoped), `editor` (org-scoped), `viewer` (org-scoped).

Phase 4 — API surface
- API routes (Hono endpoints):
  - `POST /api/orgs` — create org (admin / super-admin)
  - `GET /api/orgs` — list orgs (scoped to user)
  - `GET /api/orgs/:orgId` — org detail
  - `POST /api/orgs/:orgId/invites` — send invite
  - `POST /api/invites/accept` — accept invite
  - `POST /api/orgs/:orgId/spaces` — create space
  - `POST /api/spaces/:spaceId/content-types` — create content model
  - `POST /api/spaces/:spaceId/entries` — create entry
  - `GET /api/spaces/:spaceId/entries` — list entries
  - `PUT /api/entries/:entryId` — update entry
  - `POST /api/orgs/:orgId/assets` — upload asset
  - `GET /api/orgs/:orgId/assets/:assetId` — fetch asset metadata or redirect to URL

Phase 5 — Invite flow & policies
- Implement invite token generation and email sending (or console output for dev).
- Accepting invite creates/updates `User` and assigns org-scoped role.
- Policy management endpoints for org admins: CRUD policies stored on `Organization.policies`.

Phase 6 — Frontend (separate client)
- Build a separate frontend (React, Vue, or similar) that consumes the Hono API:
  - Authentication (sign-in / sign-up / oauth callbacks)
  - Dashboard (list organizations & spaces)
  - Organization settings (members, invites, policies)
  - Space view (content types, entries, assets)
  - Content type editor (define fields)
  - Entry editor (form generated from ContentType fields)
  - Asset manager (upload + select)

Phase 7 — Seed & tests
- Seed a `super-admin` user via script and sample org/space/content model.
- Add basic tests for API routes and RBAC helpers.

## Environment variables 
- `MONGODB_URI` — MongoDB connection string
- `JWT_SECRET` — signing key if using JWT sessions
- `S3_BUCKET`, `S3_REGION`, `S3_KEY`, `S3_SECRET` 

## Development commands (example)
Install deps and run dev server:

```bash
pnpm install
pnpm dev
```

Seed super-admin (example script to add later):

```bash
node scripts/seedSuperAdmin.js
```

## Deliverables (initial MVP)
- Working Next.js app with TypeScript and MongoDB connection.
- Auth integration and session handling.
- Mongoose models for core domain objects.
- API endpoints for orgs, spaces, content-types, entries, assets, invites.
- Minimal UI for managing orgs, content models and entries.
- README with setup and run instructions.

## Risks & open decisions
- Which auth provider to use (BetterAuth recommended). This affects session handling and SDKs.
- Asset storage: local vs S3 — start local, make S3 optional.
- Choice of frontend router (pages vs app router). Recommend `app` router for Next 13+ but can use `pages` for simplicity.

## Next actions (what I'll do after your confirmation)
1. You confirm auth provider (or allow default `betterauth`).
2. I will scaffold the Next.js app and add dependencies.
3. Implement DB connector and base models; then seed a super-admin.

---
File: `plan.md`
