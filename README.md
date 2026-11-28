Horizon Portal — GrowMar Aura Workforce

A responsive, role-based workforce management portal developed for the GrowMar Aura Workforce Full Stack Developer training project.

Repository: "NavaneethaSelvam/horizon-portal" (https://github.com/NavaneethaSelvam/horizon-portal)
Default branch: "main"
Completed development phases: Phase 1, Phase 2, Phase 3 and Phase 4 (development and verification activities).

Project overview

Horizon Portal is a Next.js application for employee self-service and workforce operations. It includes a design system, authentication and role-based access, employee management, leave and attendance workflows, payslips, approvals, payroll and finance workspaces, task coordination, capacity planning and aggregate AI-assisted insights.

The application source, database schema, migrations and tests remain at the repository root in "src/", "prisma/" and "tests/". The "phase-1/", "phase-2/" and "phase-3/" folders contain phase-specific design evidence, screenshots, reports and documentation; they do not contain duplicated application source.

Technology

- Next.js 15 App Router, React 19 and TypeScript
- Tailwind CSS v4
- Prisma ORM
- SQLite for local development
- PostgreSQL for production deployment
- Next.js API routes
- Lucide React, next-themes and dnd-kit
- Playwright for end-to-end testing

Phase 1 — UI foundation and core portal (Tasks 1–5)

- Task 1: Responsive UI foundation, design tokens, reusable components, light/dark themes and the design showcase.
- Task 2: Prisma schema, employee data and employee API foundation.
- Task 3: Login flow, signed session handling and role-aware access.
- Task 4: Responsive application shell, navigation, theme support and UI states.
- Task 5: Employee directory, search, department filtering, pagination and employee profiles.

Evidence and task details: "phase-1/README.md" (phase-1/README.md).

Application locations: "src/app/design/", "src/app/login/", "src/app/employees/", "src/app/api/v1/auth/", "src/app/api/v1/employees/", "src/components/", "src/lib/" and "prisma/".

Phase 2 — Workforce management (Tasks 6–10)

- Leave requests, balances, holidays and attendance summaries.
- Employee payslips, notifications and announcements.
- Role-scoped approvals, employee administration and audit history.
- Server-side authorization and workflow validation.

Evidence, verification notes and task details: "phase-2/README.md" (phase-2/README.md).

Application locations: the shared "src/app/[section]/page.tsx" route, "src/app/api/v1/" and the "src/components/phase2/" and "src/components/admin/" workspaces.

Main routes include:

- "/leave"
- "/attendance"
- "/payslips"
- "/notifications"
- "/approvals"
- "/admin"
- "/audit-history"

Phase 3 — Advanced workforce operations (Tasks 11–15)

- Task 11: Payroll console for HR and Admin.
- Task 12: Admin finance console for invoice and expense review.
- Task 13: Team task board with team/sprint filters and version-aware updates.
- Task 14: Workload and capacity planning with leave and overload indicators.
- Task 15: Aggregate AI insights with privacy suppression and human-review disclosures.

Evidence, report, screenshots and task details: "phase-3/README.md" (phase-3/README.md).

Application locations: "src/app/[section]/page.tsx", "src/app/api/v1/", "src/components/operations/" and "src/lib/".

Main routes:

- "/payroll"
- "/finance"
- "/team-board"
- "/workload-capacity"
- "/insights"

Phase 4 — Release, deployment, accessibility and testing (Tasks 16–20)

Phase 4 focuses on completing the remaining workforce features, deployment preparation, application security, responsive accessibility and end-to-end testing.

Task 16 — HR Assistant

- HR assistant available throughout the signed-in portal.
- Answers questions using the seeded HR FAQ.
- Supports personal leave and payslip-related queries.
- Uses the authenticated user's session for personal record lookups.
- Prevents users from accessing other employees' confidential payroll information.
- Uses the seeded "hr_faq" and "chatbot_responses" datasets.
- Personal lookups are resolved server-side.
- Employee names or IDs supplied in chat are not used to select personal records.
- Focused assistant tests cover FAQ questions, personal-intent routing, refusal detection and safe fallback behavior.

Task 17 — Hosting choice and deployment setup

Pricing and limits checked on 2026-11-17 against provider documentation.

Option| Free limits and sleep behavior| Database size| Approx. monthly price
Vercel Hobby + Neon Free| Vercel includes 100 GB monthly data transfer. Neon Free provides 100 compute-hours and 5 GB network transfer per project.| Neon: 1 GB per project| $0 within quotas
Render Free web + Free Postgres| Web service sleeps after 15 minutes of inactivity. Free database expires after 30 days.| 1 GB| $0
Render Starter web + paid Postgres| Web service stays available.| Storage billed separately| About $13/month before storage

Sources:

- "Vercel Pricing" (https://vercel.com/pricing)
- "Neon Pricing" (https://neon.com/pricing)
- "Render Free Services" (https://render.com/docs/free)
- "Render Pricing" (https://render.com/pricing)

Deployment decision: Vercel Hobby + Neon Free was selected for the public training/demo release.

The production PostgreSQL schema and initial baseline migration are maintained under "prisma/postgresql/". The root SQLite schema and migrations remain the local development and testing setup.

The production build uses the PostgreSQL Prisma schema and runs the appropriate database migration process.

Required environment variables:

- "DATABASE_URL" — pooled PostgreSQL connection.
- "DIRECT_URL" — direct PostgreSQL connection for migrations.
- "SESSION_SECRET" — random secret containing at least 32 characters.

Never commit production credentials or environment secrets to GitHub.

The deployment configuration and account authorization must be verified before treating the application as a production-ready live service.

Task 18 — Release preparation

Release preparation includes:

- Production database configuration.
- Environment variable validation.
- PostgreSQL schema and migration preparation.
- Build configuration and deployment readiness.
- Application security considerations.
- Documentation of hosting and deployment requirements.

Task 19 — Responsive accessibility and test verification

Task 19 focuses on improving the accessibility, responsiveness and reliability of the application.

Completed development activities include:

- Responsive layout improvements.
- Accessibility enhancements.
- Application security updates.
- Test verification.
- Responsive accessibility documentation.
- Phase 4 implementation report.

Documentation:

"docs/phase4-task19-responsive-accessibility-report.md"

Commit: "065e495"

Task 20 — End-to-End Testing

Task 20 includes Playwright-based end-to-end test development for important application workflows.

Test journeys include:

- Employee login.
- Leave application.
- Manager approval.
- Payslip verification.
- Team Board workflow.
- Role-based application navigation.

Test file:

"e2e/task20-journeys.spec.ts"

The E2E test execution and environment verification must be completed successfully before reporting all Task 20 journeys as passed.

Phase 4 Deliverables

Important Phase 4 files and directories include:

- "docs/phase4-task19-responsive-accessibility-report.md"
- "e2e/task20-journeys.spec.ts"
- "scripts/"
- "prisma/postgresql/"
- "src/"

Phase 4 Status

Phase 4 development, deployment preparation, accessibility improvements and testing activities have been carried out.

Task 19 implementation and documentation have been committed to the repository. Task 20 E2E testing has been developed and requires successful execution verification.

The live deployment, hosted database and role-based production smoke tests should be treated as verified only after checking the deployed application and its database.

Install and run

Prerequisites

- Node.js 20 or newer
- npm
- Python 3 for isolated SQLite migration/API integration tests

Install dependencies

From the repository root:

npm.cmd install

Configure the environment

Copy ".env.example" to ".env", then configure:

- "DATABASE_URL" to the intended SQLite database.
- "SESSION_SECRET" to a random secret of at least 32 characters.

Never commit ".env" or production credentials.

Prepare the Prisma client and database

The root SQLite schema is used for local development and tests.

Generate the local Prisma client:

npm.cmd run generate:local

"npm.cmd run dev", "npm.cmd test" and "npm.cmd run seed" use the currently generated client.

Run "npm.cmd run generate:local" after a production build before returning to SQLite.

Production builds generate from "prisma/postgresql/schema.prisma".

"npm.cmd run seed:production" uses the PostgreSQL client and must only be run against a newly created hosted database.

Prisma writes both generated clients to the same package location, so stop the local development server before switching schemas on Windows.

Before applying migrations to an existing database, inspect its "_prisma_migrations" history and make a backup.

The historical "20261020155234_map_table_names" migration drops original PascalCase tables without copying their rows. Do not apply it to a populated Phase 1 database while it is still pending without first preparing a data-preserving migration plan.

The seed process clears and reloads seeded tables. Do not run it against a database whose records must be preserved.

Reseeding is not required to start the application.

Start the development server

npm.cmd run dev

Open:

http://localhost:3000

To use port 3002:

npm.cmd run dev -- --port 3002

Useful checks

Run lint:

npm.cmd run lint

Run TypeScript checks:

npx.cmd tsc --noEmit

Run tests:

npm.cmd test

Run production build:

npm.cmd run build

Docker

Build the Docker image:

docker build -t horizon-portal .

Run the container:

docker run --env-file .env -p 3000:3000 horizon-portal

Apply only the migrations appropriate for the configured database before using the container. Follow the database safety notes above.

Repository structure

horizon-portal/
├── phase-1/                 # Phase 1 design evidence and screenshots
├── phase-2/                 # Phase 2 verification documentation
├── phase-3/                 # Phase 3 reports and screenshots
├── docs/                    # Project and Phase 4 documentation
├── e2e/                     # End-to-end test specifications
├── prisma/
│   ├── postgresql/          # Production PostgreSQL schema and migrations
│   └── ...                  # Local SQLite schema and migrations
├── public/
├── scripts/
├── src/                     # Shared Next.js application source
├── tests/                   # Application and integration tests
├── package.json
├── package-lock.json
├── next.config.ts
├── postcss.config.mjs
└── tsconfig.json

Data and responsible use

Supplied workforce datasets and demo credentials are for development and demonstration, not production.

Review authentication, authorization, entitlement data, approval policies and database migration history before using real employee information.

AI outputs are estimates for human review. They are not confirmed findings and must not be the sole basis for employment decisions.

See "phase-3/docs/ai-insights-privacy.md" (phase-3/docs/ai-insights-privacy.md).

Project completion

Horizon Portal covers four development phases:

- Phase 1 — UI foundation and core portal.
- Phase 2 — Workforce management.
- Phase 3 — Advanced workforce operations.
- Phase 4 — Release preparation, accessibility, deployment and testing.

GitHub Repository: https://github.com/NavaneethaSelvam/horizon-portal

Default Branch: "main"

Project: GrowMar Aura Workforce — Full Stack Developer Training Project
