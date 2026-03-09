# 04. System Architecture

**Project:** Gigpai  
**Version:** 1.0  
**Last Updated:** March 2025

---

## 1. High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    CLIENT LAYER (Browser)                    │
│  React 18 + TypeScript + Vite + Tailwind CSS                │
│  (Web & Mobile Web - Single Codebase)                       │
└──────────────────────┬──────────────────────────────────────┘
                       │
          ┌────────────┴────────────┐
          │                         │
┌─────────▼─────────┐      ┌────────▼──────────┐
│  REST API Calls   │      │  Real-time Events │
│  (JSON/HTTP)      │      │  (WebSocket)      │
└─────────┬─────────┘      └────────┬──────────┘
          │                         │
          └────────────┬────────────┘
                       │
┌──────────────────────▼───────────────────────────────────────┐
│                    API GATEWAY / Authentication              │
│              (Supabase Auth + RLS Policies)                  │
└──────────────────────┬───────────────────────────────────────┘
                       │
        ┌──────────────┼──────────────┐
        │              │              │
┌───────▼──────┐  ┌───▼───────┐  ┌───▼─────────────┐
│   Database   │  │  Storage  │  │ Edge Functions  │
│  (Postgres)  │  │  (S3-like)│  │ (Serverless)    │
└───────┬──────┘  └───┬───────┘  └───┬─────────────┘
        │             │              │
        └─────────────┼──────────────┘
                      │
        ┌─────────────┼─────────────┐
        │             │             │
    ┌───▼────┐   ┌───▼────┐   ┌───▼────┐
    │ Google Gemini │   │ SendGrid│   │Analytics│
    │ (LLM)  │   │(Email)  │   │         │
    └────────┘   └────────┘   └─────────┘
```

---

## 2. Technology Stack

### 2.1 Frontend Stack

```
Framework & Build
├── React 18.2+
├── TypeScript 5.0+
├── Vite (Build tool)
├── TailwindCSS (Styling)
└── Framer Motion (Animations)

State Management
├── React Query (Server state)
├── Zustand (Client state)
└── Context API (Global UI state)

Forms & Validation
├── React Hook Form
├── Zod (Schema validation)
└── React Hook Form Validators

Maps & Visualization
├── Leaflet + React-Leaflet
├── Mapbox GL (Alternative)
├── Recharts (Analytics charts)
└── React-PDF-Viewer

Testing & Quality
├── Vitest (Unit tests)
├── React Testing Library (Component tests)
├── Cypress (E2E tests)
├── ESlint + Prettier (Code quality)
└── Husky (Git hooks)

Utilities
├── Axios (HTTP client)
├── date-fns (Date handling)
├── lodash (Utilities)
├── clsx (Class names)
└── react-hot-toast (Notifications)
```

### 2.2 Backend Stack

```
Runtime & Framework
├── Next.js 14 (API Routes)
├── Node.js 18+
└── TypeScript

Authentication & Authorization
├── Supabase Auth (JWT)
├── NextAuth.js (Session management - optional)
└── RLS (Row Level Security)

Database
├── PostgreSQL (via Supabase)
├── Prisma ORM (Optional, for more control)
└── Supabase Realtime (Real-time subscriptions)

Caching & Queue
├── Redis (Caching, rate limiting)
├── Bull (Job queue)
└── Supabase Edge Functions (Serverless)

File Storage
├── Supabase Storage (S3-compatible)
├── AWS S3 (Alternative)
└── Signed URLs (Secure access)

External Services
├── Google Gemini API (Gemini 2.0 Flash)
├── SendGrid API (Email delivery)
├── AWS SES (Email - Alternative)
├── Stripe (Payments - Future)
└── Twilio (SMS - Future)

Monitoring & Logging
├── Supabase Logs
├── Sentry (Error tracking)
├── LogRocket (Session replay)
└── DataDog (Infrastructure monitoring)
```

### 2.3 Infrastructure Stack

```
Hosting & Deployment
├── Vercel (Frontend + Next.js API Routes)
├── AWS / Google Cloud (Alternative)
└── Docker (Containerization)

Database Hosting
├── Supabase Managed PostgreSQL
├── AWS RDS (Alternative)
└── Point-in-time recovery enabled

CDN & Edge Services
├── Vercel Edge Network
├── Cloudflare (Alternative)
└── Image optimization (Next.js Image)

CI/CD
├── GitHub Actions
├── Automated testing on PR
├── Automated deployment on merge
└── Environment-specific deployments

Monitoring & Observability
├── Sentry (Error tracking)
├── Datadog/New Relic (APM)
├── CloudWatch (AWS logs)
└── Vercel Analytics
```

---

## 3. Detailed Component Architecture

### 3.1 Frontend Architecture

```
src/
├── components/
│   ├── common/
│   │   ├── Header.tsx
│   │   ├── Sidebar.tsx
│   │   ├── Footer.tsx
│   │   ├── Button.tsx
│   │   ├── Card.tsx
│   │   ├── Modal.tsx
│   │   └── Toast.tsx
│   │
│   ├── auth/
│   │   ├── LoginForm.tsx
│   │   ├── RegisterForm.tsx
│   │   ├── OAuthButtons.tsx
│   │   └── ProtectedRoute.tsx
│   │
│   ├── candidate/
│   │   ├── CandidateDashboard.tsx
│   │   ├── ProfileForm.tsx
│   │   ├── ResumeUploader.tsx
│   │   ├── JobCard.tsx
│   │   ├── JobFilters.tsx
│   │   ├── MatchesList.tsx
│   │   ├── EvaluationForm.tsx
│   │   └── PublicProfile.tsx
│   │
│   ├── client/
│   │   ├── ClientDashboard.tsx
│   │   ├── JobPostingForm.tsx
│   │   ├── CandidateCard.tsx
│   │   ├── CompanyForm.tsx
│   │   └── CandidateList.tsx
│   │
│   └── common/
│       ├── Map.tsx
│       ├── MessageThread.tsx
│       ├── NotificationCenter.tsx
│       └── SearchBar.tsx
│
├── pages/
│   ├── index.tsx              (Landing)
│   ├── auth/login.tsx
│   ├── auth/register.tsx
│   ├── dashboard/index.tsx
│   ├── profile/[username].tsx
│   ├── jobs/index.tsx
│   ├── jobs/[id].tsx
│   ├── evaluations/index.tsx
│   └── [404].tsx
│
├── hooks/
│   ├── useAuth.ts
│   ├── useJobs.ts
│   ├── useCandidates.ts
│   ├── useMatches.ts
│   ├── useEvaluation.ts
│   └── useMessages.ts
│
├── store/
│   ├── authStore.ts           (Zustand)
│   ├── uiStore.ts
│   └── filtersStore.ts
│
├── services/
│   ├── api.ts                 (Axios instance)
│   ├── supabase.ts            (Supabase client)
│   ├── auth.service.ts
│   ├── job.service.ts
│   ├── candidate.service.ts
│   ├── evaluation.service.ts
│   └── message.service.ts
│
├── utils/
│   ├── validation.ts          (Zod schemas)
│   ├── formatters.ts
│   ├── constants.ts
│   └── helpers.ts
│
├── types/
│   ├── index.ts               (Shared types)
│   ├── user.ts
│   ├── job.ts
│   ├── match.ts
│   └── evaluation.ts
│
├── styles/
│   ├── globals.css
│   ├── components.css
│   └── tailwind.config.js
│
└── App.tsx
```

### 3.2 Backend Architecture (Next.js API Routes)

```
pages/api/
├── auth/
│   ├── register.ts            POST /register
│   ├── login.ts               POST /login
│   ├── logout.ts              POST /logout
│   └── me.ts                  GET  /me
│
├── profile/
│   ├── index.ts               GET/PUT profile
│   ├── [id].ts                GET  /profile/:id
│   ├── upload-resume.ts       POST upload resume
│   └── public/[username].ts   GET  public profile
│
├── jobs/
│   ├── index.ts               GET/POST jobs
│   ├── [id].ts                GET/PUT/DELETE job
│   ├── search.ts              POST search jobs
│   └── nearby.ts              POST get nearby jobs
│
├── candidates/
│   ├── search.ts              POST search candidates
│   ├── [id].ts                GET candidate details
│   └── save.ts                POST save candidate
│
├── evaluation/
│   ├── start.ts               POST start evaluation
│   ├── questions.ts           GET  get 20 questions
│   └── submit.ts              POST submit answers
│
├── matches/
│   ├── index.ts               GET matches
│   ├── create.ts              POST create match
│   └── [id]/status.ts         PUT  update match status
│
├── messages/
│   ├── index.ts               GET/POST messages
│   ├── [conversationId].ts    GET conversation
│   └── send.ts                POST send message
│
├── admin/
│   ├── users/index.ts         GET all users
│   ├── users/[id].ts          GET/PUT/DELETE user
│   ├── moderation/index.ts    GET flagged content
│   └── analytics.ts           GET analytics
│
└── middleware.ts              (Auth validation)
```

---

## 4. Database Architecture (PostgreSQL)

### Schema Overview

```
┌─────────────────────┐
│   auth.users        │ (Supabase)
│  (Managed)          │
└──────────┬──────────┘
           │
    ┌──────▼──────┐
    │   profiles  │ (User base data)
    └──┬─────────────────────────────┬──────────────┐
       │                             │              │
    ┌──▼────┐           ┌──────────▼──┐      ┌─────▼──────┐
    │resumes│           │   companies  │      │   skills   │
    └───────┘           └─────┬────────┘      └───────┬────┘
                               │                      │
                        ┌──────▼──────┐       ┌───────▼────┐
                        │    jobs     │       │evaluations │
                        └──────┬──────┘       └────────────┘
                               │
                        ┌──────▼──────────┐
                        │    matches      │
                        └─────────────────┘
```

### Core Tables

```sql
-- Authentication (Supabase managed)
auth.users (id, email, encrypted_password, email_confirmed_at, ...)

-- Profiles
profiles (
  id UUID PRIMARY KEY,
  user_id UUID UNIQUE REFERENCES auth.users(id),
  role ENUM('candidate', 'client', 'admin'),
  full_name VARCHAR(255),
  avatar_url TEXT,
  bio TEXT,
  headline VARCHAR(255),
  location VARCHAR(255),
  latitude FLOAT,
  longitude FLOAT,
  website_url TEXT,
  github_url TEXT,
  linkedin_url TEXT,
  created_at TIMESTAMP,
  updated_at TIMESTAMP
)

-- Companies (for clients)
companies (
  id UUID PRIMARY KEY,
  user_id UUID UNIQUE REFERENCES profiles(user_id),
  name VARCHAR(255),
  description TEXT,
  logo_url TEXT,
  website TEXT,
  industry VARCHAR(100),
  size VARCHAR(50),
  location VARCHAR(255),
  created_at TIMESTAMP,
  updated_at TIMESTAMP
)

-- Resumes
resumes (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES profiles(user_id),
  file_url TEXT,
  file_name VARCHAR(255),
  parsed_data JSONB,
  created_at TIMESTAMP,
  updated_at TIMESTAMP
)

-- Skills
skills (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES profiles(user_id),
  skill_name VARCHAR(100),
  proficiency_level ENUM('beginner', 'intermediate', 'advanced', 'expert'),
  verified BOOLEAN,
  endorsements INTEGER,
  created_at TIMESTAMP
)

-- Experience
experience (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES profiles(user_id),
  company_name VARCHAR(255),
  position VARCHAR(255),
  description TEXT,
  start_date DATE,
  end_date DATE,
  current BOOLEAN,
  created_at TIMESTAMP
)

-- Education
education (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES profiles(user_id),
  school_name VARCHAR(255),
  degree VARCHAR(100),
  field_of_study VARCHAR(100),
  start_date DATE,
  end_date DATE,
  created_at TIMESTAMP
)

-- Jobs
jobs (
  id UUID PRIMARY KEY,
  company_id UUID REFERENCES companies(id),
  title VARCHAR(255),
  description TEXT,
  requirements JSONB,
  location VARCHAR(255),
  latitude FLOAT,
  longitude FLOAT,
  salary_min INTEGER,
  salary_max INTEGER,
  currency VARCHAR(3),
  job_type ENUM('full-time', 'part-time', 'intern', 'freelance'),
  industry VARCHAR(100),
  status ENUM('draft', 'published', 'closed'),
  created_at TIMESTAMP,
  updated_at TIMESTAMP
)

-- Skill Evaluations
evaluations (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES profiles(user_id),
  skill_category VARCHAR(100),
  questions JSONB,
  answers JSONB,
  feedback JSONB,
  score INTEGER,
  completed_at TIMESTAMP,
  created_at TIMESTAMP
)

-- Matches (AI-generated compatibility)
matches (
  id UUID PRIMARY KEY,
  candidate_id UUID REFERENCES profiles(user_id),
  job_id UUID REFERENCES jobs(id),
  match_score FLOAT,
  skill_score FLOAT,
  experience_score FLOAT,
  location_score FLOAT,
  culture_fit_score FLOAT,
  status ENUM('pending', 'accepted', 'rejected', 'viewed'),
  created_at TIMESTAMP,
  updated_at TIMESTAMP
)

-- Messages
messages (
  id UUID PRIMARY KEY,
  sender_id UUID REFERENCES profiles(user_id),
  receiver_id UUID REFERENCES profiles(user_id),
  conversation_id UUID,
  content TEXT,
  read BOOLEAN,
  created_at TIMESTAMP
)

-- Saved Items
saved_jobs (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES profiles(user_id),
  job_id UUID REFERENCES jobs(id),
  created_at TIMESTAMP
)

saved_candidates (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES profiles(user_id),
  candidate_id UUID REFERENCES profiles(user_id),
  created_at TIMESTAMP
)

-- Notifications
notifications (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES profiles(user_id),
  type VARCHAR(50),
  title VARCHAR(255),
  message TEXT,
  read BOOLEAN,
  created_at TIMESTAMP
)
```

---

## 5. API Architecture

### Request/Response Flow

```
Client Request
    ↓
Vercel/Next.js Server
    ↓
Authentication Middleware (Check JWT)
    ↓
Route Handler
    ↓
Supabase Client (with RLS)
    ↓
PostgreSQL Database
    ↓
Cache Check (Redis)
    ↓
Response JSON
```

### Authentication Flow

```
Frontend
    │
    ├─→ POST /api/auth/login
    │       │
    │       ├─→ Supabase.auth.signInWithPassword()
    │       │
    │       ├─→ Get JWT Token + Refresh Token
    │       │
    │       └─→ Return access_token
    │
    └─→ Store token in localStorage/sessionStorage
            │
            ├─→ Set Authorization header: "Bearer {token}"
            │
            └─→ All subsequent requests include token
                    │
                    ├─→ Server validates JWT
                    │
                    ├─→ Supabase enforces RLS policies
                    │
                    └─→ Return authorized data
```

---

## 6. Integration Points

### 6.1 Backend Service Flexibility

The architecture supports multiple backend providers:

```
┌─────────────────────────────────────────────┐
│           Abstraction Layer                  │
│    (Service Interface - TypeScript)          │
└────────┬──────────────────────┬──────────────┘
         │                      │
    ┌────▼─────┐           ┌────▼──────┐
    │ Supabase │           │ Firebase  │
    │ Adapter  │           │ Adapter   │
    └────┬─────┘           └────┬──────┘
         │                      │
    ┌────▼─────┐           ┌────▼──────┐
    │Auth       │           │Auth        │
    │Realtime   │           │Firestore   │
    │Storage    │           │Cloud Msgs  │
    │Edge Func  │           │Cloud Func  │
    └───────────┘           └────────────┘
```

### 6.2 External Services Integration

```
Google Gemini API
├── Resume Parsing (GPT-4)
├── Question Generation (GPT-4)
└── Answer Evaluation (GPT-4)

SendGrid
├── Email Verification
├── Notification Emails
└── Job Alert Digests

Mapbox
├── Map Rendering
├── Geocoding
└── Distance Calculations

Stripe (Future)
├── Subscription Management
├── Payment Processing
└── Invoice Generation
```

---

## 7. Deployment Architecture

### 7.1 Environments

```
Development
├── Vercel Preview Deployments (PR deployments)
├── Development Database (Supabase)
└── Staging API keys

Staging
├── Vercel Staging Environment
├── Staging Database (Supabase)
├── Production-like Configuration
└── Internal Testing

Production
├── Vercel Production Domain
├── Production Database (Supabase)
├── SSL/TLS Enabled
├── Backup Enabled (Daily)
└── Monitoring & Alerts Enabled
```

### 7.2 CI/CD Pipeline

```
Git Push
    ↓
GitHub Actions Trigger
    ↓
├─→ Run Tests (Vitest, Jest)
├─→ Run E2E Tests (Cypress)
├─→ Lint Check (ESLint)
├─→ Build Check (Vite)
└─→ Type Check (TypeScript)
    ↓
All Checks Pass?
    ├─→ Yes: Create Preview Deployment
    └─→ No: Fail & Notify
    ↓
PR Review & Approval
    ↓
Merge to main
    ↓
Deploy to Production (Vercel)
    ↓
Smoke Tests
    ↓
Notify Team
```

---

## 8. Security Architecture

### 8.1 Security Layers

```
┌─────────────────────────────────┐
│  HTTPS/TLS (In Transit)         │
└────────────┬────────────────────┘
             │
┌────────────▼────────────────────┐
│  Rate Limiting (Nginx/Supabase) │
└────────────┬────────────────────┘
             │
┌────────────▼────────────────────┐
│  Authentication (JWT)            │
└────────────┬────────────────────┘
             │
┌────────────▼────────────────────┐
│  Authorization (RLS Policies)    │
└────────────┬────────────────────┘
             │
┌────────────▼────────────────────┐
│  Input Validation (Zod)          │
└────────────┬────────────────────┘
             │
┌────────────▼────────────────────┐
│  Data Encryption (AES-256 at rest)│
└─────────────────────────────────┘
```

---

## Document Control

**Version:** 1.0  
**Last Updated:** March 2025  
**Next Review:** Every quarter or after major changes
