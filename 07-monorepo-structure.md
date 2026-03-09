# 07. Monorepo Structure & Organization

**Project:** Gigpai  
**Version:** 1.0  
**Last Updated:** March 2025

---

## 1. Monorepo Overview

This document describes the structure of the Gigpai monorepo using a turbo-based approach (Turborepo or similar).

```
gigpai/
├── packages/
│   ├── web/                 # Main React web application
│   ├── api/                 # Next.js API routes
│   ├── shared/              # Shared types, utilities, constants
│   ├── design-system/       # Design system components
│   ├── scripts/             # Utility scripts
│   └── database/            # Database migrations and seeders
│
├── apps/
│   ├── admin/               # Admin dashboard (future)
│   └── mobile/              # Mobile app (future)
│
├── tools/
│   ├── lint-config/         # ESLint configs
│   └── typescript-config/   # TypeScript configs
│
├── .github/
│   └── workflows/           # CI/CD workflows
│
├── docs/                    # Documentation (this directory)
├── .env.example
├── turbo.json
├── package.json (root)
├── pnpm-workspace.yaml (or yarn workspaces)
└── README.md
```

---

## 2. Detailed Structure

### 2.1 `/packages/web` - React Frontend

```
packages/web/
├── src/
│   ├── components/
│   │   ├── common/          # Reusable UI components
│   │   ├── auth/            # Auth-related components
│   │   ├── candidate/       # Candidate-specific
│   │   ├── client/          # Client/company-specific
│   │   └── layout/          # Layout components (Header, Sidebar)
│   │
│   ├── pages/
│   │   ├── index.tsx        # Landing page
│   │   ├── auth/
│   │   ├── dashboard/
│   │   ├── profile/
│   │   ├── jobs/
│   │   ├── evaluations/
│   │   ├── messages/
│   │   └── 404.tsx
│   │
│   ├── hooks/               # Custom React hooks
│   │   ├── useAuth.ts
│   │   ├── useJobs.ts
│   │   ├── useCandidates.ts
│   │   ├── useMatches.ts
│   │   ├── useEvaluation.ts
│   │   └── useMessages.ts
│   │
│   ├── stores/              # Zustand stores
│   │   ├── authStore.ts
│   │   ├── uiStore.ts
│   │   └── filtersStore.ts
│   │
│   ├── services/            # API and external services
│   │   ├── api.ts           # Axios instance
│   │   ├── supabase.ts      # Supabase client
│   │   ├── auth.service.ts
│   │   ├── job.service.ts
│   │   ├── candidate.service.ts
│   │   ├── evaluation.service.ts
│   │   └── message.service.ts
│   │
│   ├── utils/
│   │   ├── validation.ts    # Zod schemas
│   │   ├── formatters.ts
│   │   ├── constants.ts
│   │   └── helpers.ts
│   │
│   ├── types/
│   │   ├── index.ts
│   │   ├── user.ts
│   │   ├── job.ts
│   │   ├── match.ts
│   │   └── evaluation.ts
│   │
│   ├── styles/
│   │   ├── globals.css
│   │   ├── components.css
│   │   └── tailwind.config.ts
│   │
│   ├── layouts/
│   │   ├── DashboardLayout.tsx
│   │   ├── PublicLayout.tsx
│   │   └── AuthLayout.tsx
│   │
│   └── App.tsx              # Main app component
│
├── public/                  # Static assets
│   ├── favicon.ico
│   ├── images/
│   └── icons/
│
├── tests/
│   ├── unit/                # Unit tests
│   ├── integration/         # Integration tests
│   └── e2e/                 # E2E tests (Cypress)
│
├── .env.example
├── vite.config.ts
├── tsconfig.json
├── package.json
└── README.md
```

### 2.2 `/packages/api` - Next.js Backend

```
packages/api/
├── pages/api/
│   ├── auth/
│   │   ├── register.ts
│   │   ├── login.ts
│   │   ├── logout.ts
│   │   ├── refresh.ts
│   │   └── me.ts
│   │
│   ├── profile/
│   │   ├── index.ts
│   │   ├── [id].ts
│   │   ├── upload-resume.ts
│   │   └── public/[username].ts
│   │
│   ├── jobs/
│   │   ├── index.ts
│   │   ├── [id].ts
│   │   ├── search.ts
│   │   └── nearby.ts
│   │
│   ├── candidates/
│   │   ├── search.ts
│   │   ├── [id].ts
│   │   └── save.ts
│   │
│   ├── evaluation/
│   │   ├── start.ts
│   │   ├── questions.ts
│   │   └── submit.ts
│   │
│   ├── matches/
│   │   ├── index.ts
│   │   ├── create.ts
│   │   └── [id]/status.ts
│   │
│   ├── messages/
│   │   ├── index.ts
│   │   ├── [conversationId].ts
│   │   └── send.ts
│   │
│   ├── admin/
│   │   ├── users/
│   │   ├── moderation/
│   │   └── analytics.ts
│   │
│   └── middleware.ts        # Auth middleware
│
├── lib/
│   ├── supabase.ts          # Supabase client
│   ├── redis.ts             # Redis client
│   ├── gemini.ts            # Google Gemini client
│   ├── email.ts             # Email service
│   └── validation.ts        # Input validation
│
├── services/
│   ├── auth.service.ts
│   ├── job.service.ts
│   ├── candidate.service.ts
│   ├── evaluation.service.ts
│   ├── matching.service.ts
│   ├── message.service.ts
│   └── resume.service.ts
│
├── utils/
│   ├── jwt.ts               # JWT utilities
│   ├── formatters.ts
│   ├── constants.ts
│   └── helpers.ts
│
├── types/
│   ├── index.ts
│   └── api.ts
│
├── middleware/
│   ├── auth.ts              # Authentication middleware
│   ├── errorHandler.ts
│   ├── rateLimit.ts
│   └── validation.ts
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── fixtures/
│
├── .env.example
├── next.config.js
├── tsconfig.json
├── package.json
└── README.md
```

### 2.3 `/packages/shared` - Shared Code

```
packages/shared/
├── src/
│   ├── types/
│   │   ├── user.ts
│   │   ├── job.ts
│   │   ├── match.ts
│   │   ├── evaluation.ts
│   │   ├── api.ts
│   │   └── index.ts
│   │
│   ├── constants/
│   │   ├── roles.ts
│   │   ├── job-types.ts
│   │   ├── skills.ts
│   │   └── index.ts
│   │
│   ├── validation/
│   │   ├── user.schema.ts
│   │   ├── job.schema.ts
│   │   ├── evaluation.schema.ts
│   │   └── index.ts
│   │
│   ├── utils/
│   │   ├── formatters.ts
│   │   ├── validators.ts
│   │   └── helpers.ts
│   │
│   └── index.ts
│
├── tsconfig.json
├── package.json
└── README.md
```

### 2.4 `/packages/design-system` - Reusable Components

```
packages/design-system/
├── src/
│   ├── components/
│   │   ├── Button.tsx
│   │   ├── Card.tsx
│   │   ├── Input.tsx
│   │   ├── Modal.tsx
│   │   ├── Dropdown.tsx
│   │   ├── Badge.tsx
│   │   ├── Toast.tsx
│   │   ├── Skeleton.tsx
│   │   └── index.ts
│   │
│   ├── hooks/
│   │   ├── useTheme.ts
│   │   └── useMediaQuery.ts
│   │
│   ├── styles/
│   │   ├── colors.ts
│   │   ├── typography.ts
│   │   ├── spacing.ts
│   │   ├── breakpoints.ts
│   │   └── themes.ts
│   │
│   └── index.ts
│
├── package.json
└── README.md
```

### 2.5 `/packages/database` - Database Management

```
packages/database/
├── migrations/
│   ├── 001_initial_schema.sql
│   ├── 002_add_indexes.sql
│   ├── 003_add_rls_policies.sql
│   └── ...
│
├── seeds/
│   ├── dev-users.seed.ts
│   ├── sample-jobs.seed.ts
│   └── sample-matches.seed.ts
│
├── schemas/
│   ├── profiles.sql
│   ├── jobs.sql
│   ├── evaluations.sql
│   └── ...
│
├── seeders.ts               # Seed runner
└── package.json
```

### 2.6 Root `package.json`

```json
{
  "name": "gigpai-monorepo",
  "version": "1.0.0",
  "private": true,
  "engines": {
    "node": ">=18.0.0",
    "pnpm": ">=8.0.0"
  },
  "scripts": {
    "dev": "turbo run dev",
    "build": "turbo run build",
    "test": "turbo run test",
    "test:e2e": "turbo run test:e2e",
    "lint": "turbo run lint",
    "format": "turbo run format",
    "type-check": "turbo run type-check",
    "db:migrate": "cd packages/database && npm run migrate",
    "db:seed": "cd packages/database && npm run seed"
  },
  "devDependencies": {
    "turbo": "latest",
    "typescript": "^5.0.0",
    "eslint": "^8.0.0",
    "prettier": "^3.0.0"
  },
  "workspaces": [
    "packages/*",
    "tools/*"
  ]
}
```

---

## 3. Package Dependencies

```
Dependencies Graph:

web/
├── depends on: shared, design-system
├── external: react, react-query, zustand, axios, zod

api/
├── depends on: shared
├── external: next, supabase, gemini, prisma

design-system/
├── depends on: none
├── external: react, tailwindcss

shared/
├── depends on: none
├── external: zod, date-fns

database/
├── depends on: none
├── external: supabase-js, postgres
```

---

## 4. Development Workflow

### Setting Up Locally

```bash
# Clone repo
git clone https://github.com/gigpai/gigpai.git
cd gigpai

# Install dependencies (using pnpm)
pnpm install

# Copy environment files
cp .env.example .env.local

# Setup database
cd packages/database
pnpm run migrate
pnpm run seed

# Return to root and start development
cd ../../
pnpm run dev

# Now running:
# - Frontend: http://localhost:3000
# - API: http://localhost:3001
```

### Building

```bash
# Build all packages
pnpm run build

# Build specific package
pnpm run build --filter=web
pnpm run build --filter=api
```

### Testing

```bash
# Run all tests
pnpm run test

# Run tests in watch mode
pnpm run test -- --watch

# Run E2E tests
pnpm run test:e2e

# Run tests for specific package
pnpm run test --filter=web
```

---

## 5. CI/CD Pipeline

### GitHub Actions Workflow

```yaml
# .github/workflows/ci.yml
name: CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: pnpm/action-setup@v2
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'pnpm'
      - run: pnpm install
      - run: pnpm run lint
      - run: pnpm run type-check
      - run: pnpm run test
  
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: pnpm/action-setup@v2
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'pnpm'
      - run: pnpm install
      - run: pnpm run build
```

---

## 6. Naming Conventions

### Branches
- `feature/description` - New features
- `bugfix/issue-number` - Bug fixes
- `refactor/description` - Code refactoring
- `docs/description` - Documentation only

### Commits
```
feat: Add skill evaluation feature
fix: Resolve profile loading issue
docs: Update API documentation
refactor: Simplify matching algorithm
test: Add unit tests for auth service
chore: Update dependencies
```

### File Naming
- Components: PascalCase (`CandidateDashboard.tsx`)
- Utilities: camelCase (`formatDate.ts`)
- Types: PascalCase (`User.ts`)
- Styles: kebab-case (`card-layout.css`)

---

## 7. Deployment

Each package is deployed independently:

- **web**: Vercel (frontend)
- **api**: Vercel (serverless functions) or AWS Lambda
- **database**: Supabase managed database

---

## Document Control

**Version:** 1.0  
**Last Updated:** March 2025
