# 01. Product Requirements Document (PRD)

## Project: Gigpai - AI-Powered Hiring Platform

**Version:** 1.0  
**Last Updated:** March 2025  
**Status:** Active Development

---

## 1. Executive Summary

Gigpai is a full-stack web application designed to revolutionize GenZ hiring by leveraging AI-powered resume parsing, intelligent matching algorithms, and skill evaluations. The platform connects GenZ candidates with hiring clients/companies through:

- **AI-Powered Profile Generation** - Automatic resume parsing and profile creation
- **Intelligent Matching System** - Bidirectional matching with skill-based compatibility scoring
- **Interactive Map Integration** - Location-based job discovery
- **Skill Evaluation Engine** - AI-driven technical and soft skill assessment
- **Public Profile Showcase** - Instagram-style scrollable portfolio rendering

---

## 2. Product Vision & Goals

### 2.1 Vision Statement
"Empower GenZ talent to showcase their skills authentically while helping companies discover the perfect candidate match through AI-driven intelligence."

### 2.2 Business Goals
1. **User Acquisition** - Attract 10,000+ GenZ candidates in Year 1
2. **Client Growth** - Onboard 500+ hiring companies
3. **Engagement** - Achieve 40%+ monthly active users
4. **Quality Matches** - Achieve 25%+ successful hire rate
5. **Revenue Growth** - Establish subscription and premium features model

### 2.3 Success Metrics
- **User Metrics**
  - Total registered users: >10,000
  - DAU (Daily Active Users): >200
  - Profile completion rate: >80%
  - Evaluation completion rate: >60%

- **Business Metrics**
  - Successful matches per month: >100
  - Client retention rate: >70%
  - Average job posting per client: >3
  - Platform revenue: $X/month

- **Technical Metrics**
  - Page load time: <2 seconds
  - API response time: <500ms
  - System uptime: >99.5%
  - Test coverage: >80%

---

## 3. Target Users & Personas

### 3.1 Primary User Personas

#### Persona 1: GenZ Candidate
- **Name:** Alex (Age 21-25)
- **Background:** Engineering/Design student or recent graduate
- **Pain Points:**
  - Difficult to showcase achievements effectively
  - Struggling to find relevant internships/gigs
  - Unsure about skill gaps
- **Goals:**
  - Build impressive online profile
  - Find flexible gig/internship opportunities
  - Improve professional skills

#### Persona 2: Hiring Manager
- **Name:** Priya (Age 28-35)
- **Role:** Tech Recruiter at a growing startup
- **Pain Points:**
  - Difficulty finding qualified candidates
  - Lengthy screening process
  - Lack of skill verification
- **Goals:**
  - Quickly identify talented candidates
  - Reduce hiring cycle time
  - Verify candidate skills efficiently

### 3.2 User Segments
| Segment | Size | Priority |
|---------|------|----------|
| GenZ Candidate | 70% | P0 |
| Hiring Companies | 20% | P0 |
| Agencies/Recruiters | 7% | P1 |
| Admin/Moderators | 3% | P2 |

---

## 4. Core Features & Requirements

### 4.1 Resume Upload & AI Processing (P0)

**Description:** Enable candidates to upload resumes and auto-generate profiles using AI.

**Requirements:**
- ✅ Support PDF and DOCX formats
- ✅ Auto-extract: name, email, phone, education, experience, skills
- ✅ Manual editing capability for all extracted fields
- ✅ Real-time validation feedback
- ✅ Store parsed data in structured JSON format
- ✅ Rate limit: 5 uploads per hour per user

**Acceptance Criteria:**
- Candidate can upload resume < 5MB
- AI extraction accuracy > 85%
- Extracted fields can be edited and saved
- No data loss on validation failure

---

### 4.2 AI-Based Matching System (P0)

**Description:** Create intelligent bidirectional matching between candidates and jobs.

**Requirements:**
- ✅ Skill-based compatibility scoring (0-100)
- ✅ Experience level alignment
- ✅ Location proximity matching
- ✅ Culture fit indicators
- ✅ Real-time match updates
- ✅ Match notification system

**Matching Algorithm:**
```
Match Score = (Skill Match × 0.4) + (Experience Match × 0.3) + 
              (Location Match × 0.2) + (Culture Fit × 0.1)

Skill Match: Exact match % of job requirements vs candidate skills
Experience Match: Years of experience comparison
Location Match: Distance from job location (in km)
Culture Fit: Company values vs candidate preferences
```

**Acceptance Criteria:**
- Matching algorithm produces consistent results
- Match score differs by <5% on repeated calculations
- System processes 1000 matches/minute without degradation
- Match notifications deliver within 2 minutes

---

### 4.3 Interactive Map Feature (P0)

**Description:** Display job locations on interactive map with filtering capabilities.

**Requirements:**
- ✅ Display job markers on map
- ✅ Filter by: radius (1-50km), job type, industry
- ✅ Cluster markers for high-density areas
- ✅ Click-to-view job details popup
- ✅ Search by location autocomplete
- ✅ Responsive on mobile devices

**Technical Specifications:**
- Map library: Mapbox or Leaflet
- Max markers displayed: 500 (with clustering)
- Response time for filter: <500ms
- Mobile optimization: Touch-friendly

**Acceptance Criteria:**
- Map loads within 3 seconds
- Clustering works for 100+ markers
- Filters respond within 500ms
- Mobile usability score: >90

---

### 4.4 Profile Showcase & Rendering (P0)

**Description:** Create beautiful public portfolio profiles with Instagram-style scrolling.

**Requirements:**
- ✅ Public profile page with custom URL
- ✅ Smooth infinite scroll rendering
- ✅ Rich media support (images, videos, links)
- ✅ Share profile functionality
- ✅ Save to favorites (for clients)
- ✅ Direct messaging from profile view
- ✅ Candidate statistics display

**Features:**
- Profile sections: About, Skills, Experience, Projects, Education
- Portfolio cards with images and descriptions
- Smooth animations and transitions
- Dark/Light mode support

**Acceptance Criteria:**
- Profile loads in <2 seconds
- Scroll performance: 60 FPS
- Share generates working link (unique token)
- Save functionality persists across sessions

---

### 4.5 Authentication System (P0)

**Description:** Secure user authentication with multiple providers.

**Requirements:**
- ✅ Email/Password authentication
- ✅ OAuth (Google, LinkedIn)
- ✅ Role-based access control (Candidate, Client, Admin)
- ✅ JWT token management
- ✅ Row Level Security (RLS) policies
- ✅ 2FA support (future)

**Backend Services Supported:**
- **Supabase** (Primary): Auth, Database, Realtime, Storage
- **Firebase** (Alternative): Auth, Firestore, Cloud Storage
- **Custom OAuth**: Integrable provider system

**Acceptance Criteria:**
- Login completion time: <2 seconds
- OAuth flow completes in <3 seconds
- Invalid credentials show error within 500ms
- Session tokens refresh automatically

---

### 4.6 AI Skill Evaluation System (P1)

**Description:** Comprehensive skill assessment through AI-generated questions and evaluation.

**Requirements:**
- ✅ LLM generates 20 technical + soft skill questions
- ✅ Single-page interface with all questions visible
- ✅ User submits answers for all questions at once
- ✅ LLM evaluates answers with feedback
- ✅ Returns rating on 1-10 scale
- ✅ Stores evaluations with detailed feedback
- ✅ Visible scores to matched clients

**Evaluation Flow:**
```
1. User initiates skill evaluation
2. System sends skill category to LLM API
3. LLM generates 20 diverse questions
4. Frontend displays all questions
5. User answers and submits
6. Backend sends answers to LLM for evaluation
7. LLM returns structured feedback + scores
8. Results stored and displayed
```

**LLM Provider:**
- Primary: Google Gemini 2.0 Flash
- Fallback: Gemini 1.5 Flash
- Custom provider support available

**Acceptance Criteria:**
- Question generation time: <5 seconds
- Evaluation time per answer: <2 seconds
- Feedback quality score: >8/10 (user survey)
- Scores consistent across evaluations (variance <10%)

---

### 4.7 Real-Time Notifications (P1)

**Description:** Real-time updates for important platform events.

**Requirements:**
- ✅ New match notifications
- ✅ Client profile viewed notification
- ✅ Message notifications
- ✅ Job-related alerts
- ✅ Email digest option
- ✅ In-app notification center

**Channels:**
- In-app notifications
- Email notifications
- Push notifications (future)
- SMS alerts (premium feature)

**Acceptance Criteria:**
- Notification delivery time: <5 seconds
- User can customize notification preferences
- No duplicate notifications
- Notification read status persists

---

## 5. User Roles & Permissions

### 5.1 Role Definitions

| Role | Capabilities | Limitations |
|------|--------------|------------|
| **Candidate** | Upload resume, edit profile, take evaluations, view matches, apply to jobs, save jobs | Max resume size: 5MB, Max evaluations: 5/month |
| **Client** | Post jobs, view candidates, shortlist, manage company profile | Job postings: Limited by plan, Candidate views: Limited by plan |
| **Admin** | Full platform access, user management, analytics, content moderation | None |
| **Moderator** | Review flagged content, manage violations, customer support | Cannot modify system settings |

### 5.2 Permission Matrix

```
                    Candidate  Client  Admin  Moderator
Upload Resume            ✓        ✗       ✓       ✗
Create Job Posting       ✗        ✓       ✓       ✗
View Candidates          ✗        ✓       ✓       ✓
Evaluate Skills          ✓        ✗       ✓       ✗
View Analytics           ✗        ✓       ✓       ✗
Manage Users             ✗        ✗       ✓       ✗
Content Moderation       ✗        ✗       ✓       ✓
```

---

## 6. Non-Functional Requirements

### 6.1 Performance Requirements
- **Page Load Time:** < 2 seconds (90th percentile)
- **API Response Time:** < 500ms (95th percentile)
- **Database Query Time:** < 200ms (99th percentile)
- **JavaScript Bundle Size:** < 250KB (gzipped)

### 6.2 Scalability Requirements
- **Concurrent Users:** Support 5,000+
- **Requests/Second:** Handle 10,000+ RPS
- **Data Volume:** Scale to 1M+ users
- **Auto-scaling:** Enabled for all services

### 6.3 Availability Requirements
- **Uptime SLA:** 99.5%
- **Recovery Time Objective (RTO):** < 1 hour
- **Recovery Point Objective (RPO):** < 15 minutes
- **Disaster Recovery:** Multi-region backup

### 6.4 Security Requirements
- **Data Encryption:** TLS 1.3 in transit, AES-256 at rest
- **Authentication:** JWT with 1-hour expiry
- **Authorization:** RLS policies on all tables
- **Input Validation:** Zod schema validation
- **Rate Limiting:** 100 req/min per user

### 6.5 Accessibility Requirements
- **WCAG Compliance:** Level AA minimum
- **Keyboard Navigation:** Fully supported
- **Screen Reader:** Compatible
- **Contrast Ratio:** >4.5:1 for body text

---

## 7. Dependencies & Integrations

### 7.1 External Services
| Service | Purpose | Status |
|---------|---------|--------|
| Supabase | Auth, Database, Realtime | Required |
| Google Gemini API | Resume parsing, Skill evaluation | Required |
| Mapbox/Leaflet | Interactive maps | Required |
| AWS S3 / Supabase Storage | File storage | Required |
| SendGrid / AWS SES | Email delivery | Required |
| Stripe (Future) | Payment processing | Optional |

### 7.2 Third-Party Integrations
- LinkedIn OAuth integration
- Google OAuth integration
- Email provider (SendGrid/SES)
- SMS provider (Twilio - future)
- Analytics (Mixpanel/PostHog)

---

## 8. Constraints & Assumptions

### 8.1 Constraints
- Budget: Limited cloud infrastructure costs
- Timeline: MVP in 3 months
- Team Size: 5-7 developers
- Supported Browsers: Chrome, Firefox, Safari, Edge (latest 2 versions)

### 8.2 Assumptions
- Users have modern browsers with JavaScript enabled
- Cloud services remain available (99.9% uptime)
- Resume files are in valid PDF/DOCX format
- Location data is accurate within 1km
- Users have valid email addresses

---

## 9. Success Criteria & KPIs

### 9.1 Launch Day (Week 1)
- ✅ 100+ candidate registrations
- ✅ 10+ client registrations
- ✅ Zero critical bugs reported
- ✅ Platform uptime: 100%

### 9.2 Month 1
- ✅ 1,000+ candidates
- ✅ 50+ clients
- ✅ 100+ matches created
- ✅ 10+ successful placements

### 9.3 Month 3
- ✅ 10,000+ candidates
- ✅ 500+ clients
- ✅ 1,000+ matches/month
- ✅ 100+ successful placements

---

## 10. Glossary

| Term | Definition |
|------|-----------|
| **Match** | Compatibility pairing between candidate and job |
| **Skill Evaluation** | AI-driven assessment of candidate skills |
| **RLS** | Row Level Security - database-level access control |
| **RTO** | Recovery Time Objective - max downtime allowed |
| **RPO** | Recovery Point Objective - max data loss allowed |
| **SLA** | Service Level Agreement - uptime guarantee |
| **JWT** | JSON Web Token - stateless authentication |
| **OAuth** | Open Authorization protocol for third-party login |

---

## Document Control

**Version History:**
| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | Mar 2025 | Product Team | Initial PRD |

**Review & Approval:**
- [ ] Product Manager Sign-off
- [ ] Engineering Lead Sign-off  
- [ ] Design Lead Sign-off
- [ ] Stakeholder Approval
