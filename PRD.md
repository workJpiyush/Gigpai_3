# GenZ Hire - AI-Powered Hiring Platform

## 1. Project Overview

**Project Name:** Gigpai 
**Project Type:** Full-stack Web Application (Recruitment Platform)  
**Core Functionality:** AI-powered hiring platform connecting GenZ candidates with clients through intelligent resume parsing, profile generation, skill evaluation, and matching.  
**Target Users:** GenZ job/Gig/internship seekers and hiring clients/companies

---

## 2. Core Features

### 2.1 Resume Upload & AI Processing
- PDF/DOCX resume upload functionality
- AI automatic profile filling from resume content
- Manual editing capability for all AI-generated fields
- Supported data: name, contact info, education, experience, skills

### 2.2 AI-Based Matching System
- Bidirectional matching algorithm (candidate ↔ client)
- Skill-based compatibility scoring
- Experience level alignment
- Culture fit indicators
- Real-time matching updates

### 2.3 Interactive Map
- Responsive map displaying job locations
- Filter by radius, job type, industry
- Cluster markers for high-density areas
- Click-to-view job details popup

### 2.4 Profile Showcase & Rendering
- Beautiful portfolio/profile showcase on website
- One Click Share of Profile. 
- Public profile pages for candidates
- Company profile pages for clients
- Rich media support (images, videos, project links)

### 2.5 Authentication (Supabase)
- Email/password authentication
- OAuth (Google, LinkedIn)
- Role-based access (Candidate, Client, Admin)
- JWT token management
- Row Level Security (RLS) policies

### 2.6 AI Skill Evaluation System
- **Evaluation Flow:**
  1. LLM generates 20 technical + soft skill questions
  2. All questions displayed at once (single-page interface)
  3. User submits answers for all questions
  4. Answers sent to LLM API for evaluation
  5. LLM returns descriptive feedback + rating (1-10 scale)
  6. Scores stored in database, visible to clients

### 2.7 Instagram-style type of real scrolling rendering- Should work smoothly ( It should have an option for sharing. It should have an option to save and if the client is viewing that as a reel of professional or student, the client should have an option around sharing that directly in a message to that user in one click. )

- **Database Schema:**
  - `skill_evaluations` table: user_id, evaluation_date, questions_json, answers_json, feedback_json, score, created_at

---

## 3. User Roles & Permissions

| Role | Permissions |
|------|-------------|
| **Candidate** | Upload resume, edit profile, take evaluations, view matched jobs, apply to positions |
| **Client** | Post jobs, view candidate profiles & scores, manage company profile, use map |
| **Admin** | Full platform access, user management, analytics dashboard |

---

## 4. Technical Architecture

### 4.1 Tech Stack

```
┌─────────────────────────────────────────────────────────────┐
│                        FRONTEND                             │
│  React 18 + TypeScript + Vite + Tailwind CSS               │
│  React Query (server state) + Zustand (client state)       │
│  React Hook Form + Zod (validation)                        │
│  Leaflet / Mapbox (interactive maps)                        │
│  Framer Motion (animations)                                │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                        BACKEND                               │
│  Next.js 14 (App Router) API Routes                        │
│  Supabase (Auth, Database, Storage, Edge Functions)        │
| Google Gemini API (Gemini 2.0 Flash for resume parsing & evaluations)       │
│  Supabase Realtime (live updates)                          │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                        DATABASE                              │
│  Supabase PostgreSQL                                        │
│  Row Level Security (RLS)                                   │
│  Point-in-time recovery enabled                            │
└─────────────────────────────────────────────────────────────┘
```

### 4.2 Database Schema (Core Tables)

```sql
-- Users (extends Supabase auth.users)
profiles (id, email, role, full_name, avatar_url, created_at, updated_at)

-- Candidate-specific
resumes (id, user_id, file_url, parsed_data JSONB, created_at)
skills (id, user_id, skill_name, proficiency_level, verified)
skill_evaluations (id, user_id, evaluation_type, questions JSONB, answers JSONB, feedback JSONB, score, created_at)

-- Client-specific  
companies (id, user_id, name, description, logo_url, website, industry, location, created_at)
jobs (id, company_id, title, description, requirements JSONB, location, salary_range, job_type, status, created_at)

-- Matching
matches (id, candidate_id, job_id, score, status, created_at)
saved_candidates (client_id, candidate_id, created_at)
saved_jobs (candidate_id, job_id, created_at)
```

---

## 5. API Endpoints

### 5.1 Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `POST /api/auth/logout` - Logout user
- `GET /api/auth/me` - Get current user

### 5.2 Profile Management
- `POST /api/profile/upload-resume` - Upload & parse resume
- `PUT /api/profile` - Update profile
- `GET /api/profile/:id` - Get user profile
- `GET /api/profile/public/:username` - Public profile

### 5.3 Skill Evaluation
- `POST /api/evaluation/start` - Initialize evaluation
- `GET /api/evaluation/questions` - Get 20 questions
- `POST /api/evaluation/submit` - Submit answers & get results

### 5.4 Matching
- `GET /api/matches` - Get user's matches
- `POST /api/matches/request` - Request match
- `PUT /api/matches/:id/status` - Accept/reject match

### 5.5 Jobs
- `GET /api/jobs` - List jobs (with filters)
- `POST /api/jobs` - Create job posting
- `GET /api/jobs/:id` - Get job details
- `GET /api/jobs/nearby` - Jobs near location

---

## 6. UI/UX Requirements

### 6.1 Design System
- **Color Palette:**
  - Primary: `#6366F1` (Indigo)
  - Secondary: `#10B981` (Emerald)
  - Accent: `#F59E0B` (Amber)
  - Background: `#F9FAFB` (Light) / `#111827` (Dark)
  - Text: `#1F2937` (Light) / `#F9FAFB` (Dark)

- **Typography:**
  - Headings: Inter (600-700)
  - Body: Inter (400-500)
  - Monospace: JetBrains Mono

- **Spacing:** 4px base unit (4, 8, 12, 16, 24, 32, 48, 64)

### 6.2 Responsive Breakpoints
- Mobile: < 640px
- Tablet: 640px - 1024px
- Desktop: > 1024px

### 6.3 Key Pages
1. **Landing Page** - Hero, features, testimonials, CTA
2. **Auth Pages** - Login, Register, Forgot Password
3. **Candidate Dashboard** - Profile, Matches, Evaluations, Map
4. **Client Dashboard** - Company, Candidates, Job Posts
5. **Public Profile** - Portfolio showcase
6. **Evaluation Page** - 20 questions at once

---

## 7. Security Requirements

### 7.1 Authentication Security
- Supabase Auth with JWT
- Access tokens: 1 hour expiry
- Refresh tokens: 30 day expiry
- Rate limiting on auth endpoints

### 7.2 Data Security
- RLS policies on all tables
- Input validation with Zod
- SQL injection prevention (parameterized queries)
- XSS prevention (React auto-escaping)
- CSRF protection (Supabase handles)

### 7.3 API Security
- Server-side API routes only
- Validate auth tokens on every request
- Sanitize all user inputs
- Limit request payload size

### 7.4 File Upload Security
- Max file size: 5MB
- Allowed types: PDF, DOCX
- Virus scanning (future)
- Signed URLs for downloads

---

## 8. Development Guidelines

### 8.1 Code Standards
- TypeScript strict mode enabled
- ESLint + Prettier configuration
- Component naming: PascalCase
- File naming: kebab-case
- Max function length: 50 lines
- Max component lines: 200 lines

### 8.2 Git Workflow
- Branch naming: `feature/description`, `bugfix/description`
- Commit messages: Conventional commits
- PR require 1 approval
- CI/CD pipeline runs tests + lint

### 8.3 Environment Variables
```
# Supabase
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=

# Google Gemini
GEMINI_API_KEY=

# App
VITE_APP_URL=
```

---

## 9. Evaluation System Details

### 9.1 Question Generation (LLM API)
```typescript
// Request to Gemini
{
  model: "gemini-2.0-flash",
  messages: [
    {
      role: "system",
      content: "You are a technical recruiter. Generate 20 interview questions..."
    },
    {
      role: "user",
      content: "Generate questions for: [SKILL_CATEGORY]"
    }
  ]
}
```

### 9.2 Answer Evaluation (LLM API)
```typescript
// Request to Gemini
{
  model: "gemini-2.0-flash",
  messages: [
    {
      role: "system", 
      content: "Evaluate the candidate's answer and provide feedback..."
    },
    {
      role: "user", 
      content: "Question: [QUESTION]\nAnswer: [USER_ANSWER]"
    }
  ]
}

// Response format
{
  feedback: "Descriptive feedback...",
  score: 8,
  strengths: [...],
  improvements: [...]
}
```

### 9.3 Storage
- All evaluations stored in `skill_evaluations` table
- Scores visible to clients (via RLS policy)
- History preserved for candidate reference

---

## 10. Milestones

### Phase 1: Foundation (Week 1-2)
- [ ] Project setup (Next.js + React + Supabase)
- [ ] Authentication system
- [ ] Basic database schema

### Phase 2: Core Features (Week 3-4)
- [ ] Resume upload & AI parsing
- [ ] Profile management
- [ ] Basic matching algorithm

### Phase 3: Evaluation System (Week 5-6)
- [ ] Question generation
- [ ] Answer submission UI
- [ ] LLM evaluation integration
- [ ] Score storage & display

### Phase 4: Map & Showcase (Week 7-8)
- [ ] Interactive map
- [ ] Profile showcase pages
- [ ] Public portfolio rendering

### Phase 5: Polish (Week 9-10)
- [ ] Security audit
- [ ] Performance optimization
- [ ] Testing & bug fixes

---

## 11. Future Enhancements

- Video interview scheduling
- AI-powered job recommendations
- Resume templates
- Application tracking system
- Salary prediction engine
- Skills certification badges
- Real-time chat between candidates & clients
- Analytics dashboard for clients
