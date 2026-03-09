# Tech Stack & Dependencies

## 1. Technology Stack Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                         FRENDEND                                    │
├─────────────────────────────────────────────────────────────────────┤
│  Framework:     React 18.2+ with TypeScript 5.x                   │
│  Build Tool:    Vite 5.x (fast HMR, optimized builds)             │
│  Routing:       React Router DOM 6.x                              │
│  State:         Zustand (lightweight) + TanStack Query             │
│  Forms:         React Hook Form + Zod schema validation           │
│  Styling:       Tailwind CSS 3.x + CSS Modules                    │
│  Maps:          React Leaflet + Leaflet (open source)             │
│  Animations:    Framer Motion 11.x                                 │
│  UI Components: Radix UI (headless, accessible)                   │
│  Icons:         Lucide React                                        │
│  Date/Time:     date-fns                                           │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                         BACKEND                                     │
├─────────────────────────────────────────────────────────────────────┤
│  Framework:     Next.js 14.x (App Router)                         │
│  Runtime:       Node.js 20.x LTS                                  │
│  Auth:          Supabase Auth (JWT-based)                         │
│  Database:      Supabase PostgreSQL                               │
│  Storage:       Supabase Storage (file uploads)                   │
│  Edge Functions: Supabase Edge Functions (Deno)                   │
│  AI:            Google Gemini API (gemini-2.0-flash)              │
│  Validation:    Zod + Yup                                          │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                         DATABASE & SERVICES                        │
├─────────────────────────────────────────────────────────────────────┤
│  Database:      Supabase PostgreSQL 15.x                          │
│  ORM:           Kysely (type-safe SQL builder)                    │
│  Auth Provider: Supabase Auth                                      │
│  File Storage:  Supabase Storage                                   │
│  Real-time:     Supabase Realtime                                  │
│  AI Provider:   Google Gemini 2.0 Flash                          │
│  Maps:          OpenStreetMap / Mapbox (optional)                 │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                         DEVELOPMENT TOOLS                           │
├─────────────────────────────────────────────────────────────────────┤
│  Linting:       ESLint 8.x + TypeScript ESLint                    │
│  Formatting:    Prettier 3.x                                      │
│  Git Hooks:     Husky + lint-staged                               │
│  Testing:       Vitest + React Testing Library + Cypress          │
│  Type Checking: TypeScript strict mode                            │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 2. Frontend Dependencies

### 2.1 Core Dependencies (`package.json`)

```json
{
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-router-dom": "^6.22.0",
    "zustand": "^4.5.0",
    "@tanstack/react-query": "^5.24.0",
    "react-hook-form": "^7.51.0",
    "@hookform/resolvers": "^3.3.4",
    "zod": "^3.22.4",
    "tailwindcss": "^3.4.1",
    "framer-motion": "^11.0.8",
    "@radix-ui/react-dialog": "^1.0.5",
    "@radix-ui/react-dropdown-menu": "^2.0.6",
    "@radix-ui/react-tabs": "^1.0.4",
    "@radix-ui/react-avatar": "^1.0.4",
    "@radix-ui/react-select": "^2.0.0",
    "@radix-ui/react-toast": "^1.1.5",
    "leaflet": "^1.9.4",
    "react-leaflet": "^4.2.1",
    "lucide-react": "^0.344.0",
    "date-fns": "^3.3.1",
    "clsx": "^2.1.0",
    "tailwind-merge": "^2.2.1"
  },
  "devDependencies": {
    "@types/react": "^18.2.55",
    "@types/react-dom": "^18.2.19",
    "@types/leaflet": "^1.9.8",
    "@vitejs/plugin-react": "^4.2.1",
    "typescript": "^5.3.3",
    "vite": "^5.1.0",
    "eslint": "^8.56.0",
    "prettier": "^3.2.5",
    "husky": "^9.0.11",
    "lint-staged": "^15.2.2"
  }
}
```

---

## 3. Backend Dependencies

### 3.1 API Routes (`package.json` for Next.js)

```json
{
  "dependencies": {
    "next": "14.1.0",
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "@supabase/supabase-js": "^2.39.3",
    "@supabase/ssr": "^0.1.0",
    "@google/generative-ai": "^0.1.0",
    "zod": "^3.22.4",
    "kysely": "^0.27.2",
    "pg": "^8.11.3",
    "date-fns": "^3.3.1",
    "nanoid": "^5.0.5"
  },
  "devDependencies": {
    "@types/node": "^20.11.17",
    "@types/pg": "^8.10.9",
    "typescript": "^5.3.3",
    "eslint": "^8.56.0",
    "prettier": "^3.2.5"
  }
}
```

---

## 4. Supabase Configuration

### 4.1 Environment Variables

```env
# Supabase (Frontend)
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key

# Supabase (Backend/Service Role - Keep Secret!)
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key

# Google Gemini
GEMINI_API_KEY=your-api-key

# App Config
VITE_APP_URL=http://localhost:5173
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

### 4.2 Database Migrations

```sql
-- Enable required extensions
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

-- Create enum types
CREATE TYPE user_role AS ENUM ('candidate', 'client', 'admin');
CREATE TYPE job_type AS ENUM ('full-time', 'part-time', 'contract', 'internship');
CREATE TYPE match_status AS ENUM ('pending', 'accepted', 'rejected');
```

---

## 5. Project Structure

```
genzhire/
├── .github/
│   └── workflows/
│       └── ci.yml
├── apps/
│   ├── web/                    # Frontend (Vite + React)
│   │   ├── src/
│   │   │   ├── components/     # Reusable UI components
│   │   │   ├── features/       # Feature-based modules
│   │   │   ├── hooks/          # Custom React hooks
│   │   │   ├── lib/            # Utilities & helpers
│   │   │   ├── pages/          # Route pages
│   │   │   ├── stores/         # Zustand stores
│   │   │   ├── styles/         # Global styles
│   │   │   ├── types/          # TypeScript types
│   │   │   ├── App.tsx
│   │   │   └── main.tsx
│   │   ├── index.html
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   ├── vite.config.ts
│   │   └── tailwind.config.js
│   │
│   └── api/                    # Backend (Next.js)
│       ├── src/
│       │   ├── app/            # App Router pages
│       │   │   ├── api/        # API routes
│       │   │   ├── auth/       # Auth pages
│       │   │   └── (routes)/
│       │   ├── lib/            # Utilities
│       │   ├── services/       # Business logic
│       │   └── types/          # Shared types
│       ├── package.json
│       └── tsconfig.json
│
├── packages/
│   ├── ui/                     # Shared UI components
│   ├── config/                 # Shared config
│   └── database/               # DB types & queries
│
├── docs/                       # Documentation
├── scripts/                    # Build & migration scripts
├── .eslintrc.js
├── .prettierrc
├── package.json                # Root package.json
├── pnpm-workspace.yaml         # Monorepo config
├── turbo.json                  # Turborepo config
└── README.md
```

---

## 6. Package Manager

**Recommended:** pnpm (fast, disk efficient)

```bash
# Install pnpm if not installed
npm install -g pnpm

# Install dependencies
pnpm install

# Run development
pnpm dev

# Build for production
pnpm build

# Lint & format check
pnpm lint
pnpm format
```

---

## 7. Scripts

### 7.1 Root Scripts

```json
{
  "scripts": {
    "dev": "turbo run dev",
    "build": "turbo run build",
    "lint": "turbo run lint",
    "format": "prettier --write \"**/*.{ts,tsx,js,jsx,json,md}\"",
    "typecheck": "turbo run typecheck",
    "test": "turbo run test"
  }
}
```

### 7.2 Frontend Scripts

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "preview": "vite preview",
    "lint": "eslint src --ext ts,tsx",
    "typecheck": "tsc --noEmit"
  }
}
```

### 7.3 Backend Scripts

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "typecheck": "tsc --noEmit",
    "db:generate": "kysely-codegen --out-file ./src/lib/database/types.ts",
    "db:migrate": "tsx scripts/migrate.ts"
  }
}
```

---

## 8. Lock Files & Reproducibility

### 8.1 Package Lock Strategy

- **Frontend (web):** `pnpm-lock.yaml`
- **Backend (api):** `pnpm-lock.yaml`
- **Root:** `pnpm-workspace.yaml` for monorepo

### 8.2 Version Pinning Rules

| Package Type | Pinning Strategy |
|--------------|------------------|
| React | `^18.2.0` (minor updates OK) |
| Next.js | `14.x` (major locked) |
| TypeScript | `^5.3.3` (minor updates OK) |
| Tailwind | `^3.4.x` |
| Supabase | `^2.39.x` |
| Google Gemini | `latest` |
| Dev Tools | Latest stable |

---

## 9. Adding New Dependencies

### 9.1 Frontend

```bash
cd apps/web
pnpm add <package>          # Production
pnpm add -D <package>       # Development
```

### 9.2 Backend

```bash
cd apps/api
pnpm add <package>          # Production  
pnpm add -D <package>       # Development
```

---

## 10. Recommended VS Code Extensions

```json
{
  "recommendations": [
    "dbaeumer.vscode-eslint",
    "esbenp.prettier-vscode",
    "bradlc.vscode-tailwindcss",
    "ms-vscode.vscode-typescript-next",
    "silvenon.mdx",
    "usernamehw.errorlens",
    "github.copilot"
  ]
}
```
