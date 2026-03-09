# 09. Engineering Scope Definition

**Project:** Gigpai  
**Version:** 1.0  
**Last Updated:** March 2025

---

## 1. MVP Scope (Months 1-3)

### 1.1 Must-Have (P0 Features)

#### Authentication System
- ✅ Email/Password registration & login
- ✅ OAuth integration (Google, LinkedIn)
- ✅ Email verification
- ✅ JWT token management
- ✅ Password reset flow
- ✅ Role-based access (Candidate vs Client)

#### Candidate Profile
- ✅ Resume upload (PDF/DOCX)
- ✅ AI resume parsing
- ✅ Profile editing (name, education, experience, skills)
- ✅ Profile picture upload
- ✅ Public profile view
- ✅ Profile completeness indicator

#### Job Management (Client)
- ✅ Post new job
- ✅ Edit job posting
- ✅ View job applications
- ✅ Publish/close jobs
- ✅ Job search & filtering (basic)

#### Matching System
- ✅ AI-powered matching algorithm (development)
- ✅ Bidirectional match display
- ✅ Match score calculation
- ✅ Basic notifications on matches

#### Skill Evaluation
- ✅ Skill category selection
- ✅ LLM question generation
- ✅ Answer submission form
- ✅ Basic evaluation results
- ✅ Score storage

#### Core UI/UX
- ✅ Responsive design (mobile, tablet, desktop)
- ✅ Dark/Light theme support
- ✅ Navigation structure
- ✅ Dashboard layouts

### 1.2 Nice-to-Have (P1 Features)

- ⏳ Interactive map view (basic)
- ⏳ User messaging system
- ⏳ Save jobs/candidates (basic)
- ⏳ Advanced job filtering
- ⏳ Profile view notifications
- ⏳ Evaluation score sharing
- ⏳ Analytics dashboard (basic)

### 1.3 Out of Scope (Phase 2+)

- ❌ Mobile native apps
- ❌ Payment/subscription management
- ❌ Advanced admin features
- ❌ Content moderation system
- ❌ SMS notifications
- ❌ Video interview integration
- ❌ Social profiles (Pinterest, Twitter)

---

## 2. Phase Breakdown

### Phase 1: Foundation (Month 1)
**Duration:** 4 weeks  
**Team:** 5-6 developers

**Deliverables:**
- Authentication system (auth, registration, OAuth)
- Basic profile structure (Candidate & Client)
- Resume upload & AI parsing (integrated with Google Gemini)
- Database schema & RLS policies
- API endpoints (auth, profile, resume)
- Basic frontend layouts
- Deployment pipeline

**Key Milestones:**
- Week 1: Auth + Database
- Week 2: Profile + Resume parsing
- Week 3: API development
- Week 4: Integration & testing

### Phase 2: Matching & Evaluation (Month 2)
**Duration:** 4 weeks  
**Team:** 5-6 developers (+ Phase 1 refinements)

**Deliverables:**
- Job posting system
- Matching algorithm (refined)
- Skill evaluation system
- Notification system
- Advanced filtering

**Key Milestones:**
- Week 1: Job management API
- Week 2: Matching algorithm development
- Week 3: Skill evaluation system
- Week 4: Integration & optimization

### Phase 3: Polish & Launch (Month 3)
**Duration:** 4 weeks  
**Team:** 5-6 developers

**Deliverables:**
- UI/UX refinement
- Performance optimization
- Security hardening
- Comprehensive testing
- Documentation
- Marketing materials

**Key Milestones:**
- Week 1: UX improvements
- Week 2: Performance optimization
- Week 3: Security audit
- Week 4: Final testing & launch

---

## 3. Technical Components Breakdown

### Frontend Components (React)

```
Components to Build: 25+

Authentication (3)
- LoginForm
- RegisterForm
- OAuthButtons

Profile (5)
- ProfileForm
- ProfileView
- SkillsEditor
- ExperienceEditor
- EducationEditor

Jobs (8)
- JobCard
- JobList
- JobFilter
- JobPostForm
- JobDetails
- MapView
- JobSearch
- SavedJobs

Evaluations (4)
- EvaluationStart
- SkillSelector
- EvaluationForm
- ResultsDisplay

Common (5)
- Header
- Sidebar
- Modal
- Toast
- Loading

Layouts (4)
- DashboardLayout
- AuthLayout
- PublicLayout
- AdminLayout
```

### Backend APIs (Next.js)

```
API Routes: 35+

Authentication (4)
- /api/auth/register
- /api/auth/login
- /api/auth/refresh
- /api/auth/me

Profile (5)
- /api/profile
- /api/profile/:id
- /api/profile/upload-resume
- /api/profile/public/:username
- /api/profile/avatar

Jobs (6)
- /api/jobs
- /api/jobs/:id
- /api/jobs/search
- /api/jobs/nearby
- /api/jobs/:id/edit
- /api/jobs/:id/delete

Evaluation (4)
- /api/evaluation/start
- /api/evaluation/:id/questions
- /api/evaluation/:id/submit
- /api/evaluation/:id/results

Matches (4)
- /api/matches
- /api/matches/create
- /api/matches/:id/status
- /api/matches/candidates

Admin (3)
- /api/admin/stats
- /api/admin/users
- /api/admin/jobs

Miscellaneous (9)
- /api/skills
- /api/companies
- /api/messages
- /api/notifications
- /api/saved-jobs
- /api/saved-candidates
- /api/health
- /api/search
- /api/analytics
```

### Database Tables

```
Tables to Create: 15

Core (2)
- profiles
- companies

Resume & Education (2)
- resumes
- education

Employment (1)
- experience

Skills & Evaluation (3)
- skills
- skill_endorsements
- evaluations

Job Management (3)
- jobs
- matches
- job_applications

Communication (2)
- messages
- notifications

User Interactions (2)
- saved_jobs
- saved_candidates
```

---

## 4. Effort Estimation

### Frontend Development
```
Component Development:    350 hours
Page Layouts:            200 hours
State Management:        150 hours
Form Validation:         100 hours
Styling & Responsive:    200 hours
Testing:                 150 hours
─────────────────────────────────
Total Frontend:          1,150 hours
```

### Backend Development
```
Authentication:          150 hours
Profile Management:      200 hours
Resume Parsing:          100 hours
Job Management:          180 hours
Matching Algorithm:      250 hours
Evaluation System:       200 hours
API Development:         300 hours
Database Design:         150 hours
Testing:                 200 hours
─────────────────────────────────
Total Backend:           1,730 hours
```

### DevOps & Infrastructure
```
Database Setup:          80 hours
Deployment:              100 hours
Monitoring:              60 hours
─────────────────────────────────
Total DevOps:            240 hours
```

**Grand Total:** ~3,120 hours (~78 weeks at 40 hrs/week)  
**Team of 5:** ~15-16 weeks  
**Team of 7:** ~11-12 weeks

---

## 5. Risk Assessment

### High Risk

| Risk | Impact | Mitigation |
|------|--------|-----------|
| AI parsing accuracy | High | Test with 100+ real resumes early; have fallback to manual |
| Matching algorithm performance | High | Optimize queries early; use Redis caching |
| Supabase scalability | Medium | Load testing at Month 2; monitor metrics |

### Medium Risk

| Risk | Impact | Mitigation |
|------|--------|-----------|
| Integration delays | Medium | Use mock APIs during development; integration testing weekly |
| Requirement creep | Medium | Strict scope management; publish scope document weekly |
| Team turnover | Low | Clear documentation; knowledge sharing sessions |

---

## 6. Success Criteria

### Launch Criteria
- [ ] 100% of P0 features implemented
- [ ] >85% test coverage
- [ ] Page load time < 2 seconds
- [ ] Zero critical bugs
- [ ] Security audit passed
- [ ] Documentation complete
- [ ] Team trained & ready

### Post-Launch (First Month)
- [ ] 500+ user registrations
- [ ] <2% error rate in production
- [ ] 99%+ uptime
- [ ] User satisfaction > 4/5 stars
- [ ] <1% data loss incident rate

---

## 7. Team Allocation

### Team Structure (5-7 developers)

```
Engineering Lead (1)
├── Backend Lead (1)
│   ├── Backend Engineer #1 (2 devs)
│   └── Backend Engineer #2 (1 dev)
├── Frontend Lead (1)
│   └── Frontend Engineers (2 devs)
└── DevOps Engineer (0.5 dev)
```

### Skills Required
- TypeScript/JavaScript expertise
- React fundamentals
- Node.js/Next.js
- PostgreSQL/Database design
- API design & RESTful principles
- Git & GitHub workflows
- Testing frameworks

---

## Document Control

**Version:** 1.0  
**Last Updated:** March 2025  
**Next Review:** Monthly during development
