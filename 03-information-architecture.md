# 03. Information Architecture (IA)

**Project:** Gigpai  
**Version:** 1.0  
**Last Updated:** March 2025

---

## 1. Site Map & Navigation Structure

```
Gigpai Platform
│
├── PUBLIC PAGES (No Auth Required)
│   ├── Landing Page
│   ├── Public Profile (/profile/:username)
│   ├── Company Profile (/company/:slug)
│   └── Pricing Page
│
├── AUTHENTICATION
│   ├── Login Page
│   ├── Register Page
│   ├── OAuth (Google/LinkedIn)
│   ├── Forgot Password
│   └── Email Verification
│
├── CANDIDATE DASHBOARD (Authenticated)
│   ├── Dashboard (Main)
│   │   ├── Matches Feed
│   │   ├── Recommended Jobs
│   │   └── Quick Stats
│   │
│   ├── Profile Management
│   │   ├── My Profile
│   │   ├── Upload Resume
│   │   ├── Edit Experience
│   │   ├── Edit Education
│   │   ├── Skills Management
│   │   └── Profile Preview
│   │
│   ├── Jobs
│   │   ├── Explore Jobs
│   │   ├── Saved Jobs
│   │   ├── Map View
│   │   ├── Job Search & Filters
│   │   └── Job Details
│   │
│   ├── Skill Evaluations
│   │   ├── Available Skills
│   │   ├── Start Evaluation
│   │   ├── Evaluation Page (20 Questions)
│   │   ├── Results & Feedback
│   │   └── Evaluation History
│   │
│   ├── Interactions
│   │   ├── Matches
│   │   ├── Messages
│   │   └── Notifications
│   │
│   └── Settings
│       ├── Account Settings
│       ├── Privacy & Visibility
│       ├── Notification Preferences
│       └── Logout
│
├── CLIENT DASHBOARD (Authenticated)
│   ├── Dashboard (Main)
│   │   ├── Job Postings Stats
│   │   ├── Matched Candidates
│   │   └── Recent Activity
│   │
│   ├── Company Management
│   │   ├── Company Profile
│   │   ├── Edit Company Info
│   │   ├── Team Members (invite)
│   │   └── Logo Upload
│   │
│   ├── Job Management
│   │   ├── Post New Job
│   │   ├── My Job Postings
│   │   ├── Matched Candidates
│   │   ├── Job Analytics
│   │   └── Edit Job
│   │
│   ├── Candidate Search
│   │   ├── Search Candidates
│   │   ├── Candidate Profiles
│   │   ├── Shortlist
│   │   └── Saved Candidates
│   │
│   ├── Interactions
│   │   ├── Messages
│   │   ├── Notifications
│   │   └── Applications
│   │
│   └── Settings
│       ├── Account Settings
│       ├── Billing (future)
│       ├── Notification Preferences
│       └── Logout
│
├── ADMIN PANEL (Admin Only)
│   ├── Dashboard
│   │   ├── Platform Stats
│   │   ├── User Growth
│   │   ├── Match Success Rate
│   │   └── System Health
│   │
│   ├── User Management
│   │   ├── All Users
│   │   ├── User Details
│   │   ├── Suspend/Activate Users
│   │   └── User Activity Log
│   │
│   ├── Content Moderation
│   │   ├── Flagged Content Queue
│   │   ├── User Reports
│   │   ├── Moderation Actions
│   │   └── Appeal Requests
│   │
│   ├── Analytics & Reports
│   │   ├── User Analytics
│   │   ├── Match Analytics
│   │   ├── Job Analytics
│   │   └── Revenue Analytics
│   │
│   ├── System Management
│   │   ├── Logs
│   │   ├── API Health
│   │   ├── Database Status
│   │   └── Backups
│   │
│   └── Settings
│       ├── Platform Settings
│       ├── Email Templates
│       └── Feature Flags

└── LEGAL & SUPPORT
    ├── Privacy Policy
    ├── Terms of Service
    ├── Help Center
    └── Contact Us
```

---

## 2. User Flows

### 2.1 Candidate Onboarding Flow

```
Register/Login
    ↓
[Google/Email/LinkedIn]
    ↓
Upload Resume
    ↓
Resume AI Parsing
    ↓
Edit Profile (Auto-populated fields)
    ↓
Skills Selection
    ↓
Profile Verification Email
    ↓
Dashboard → Explore Jobs/Matches
```

### 2.2 Client Onboarding Flow

```
Register/Login
    ↓
Create Company Profile
    ↓
Company Info (Name, Logo, Description)
    ↓
Post First Job
    ↓
Job Details Entry
    ↓
Review & Publish
    ↓
Dashboard → Receive Matches
    ↓
Review Candidates
```

### 2.3 Job Search Flow (Candidate)

```
Dashboard
    ↓
Click "Explore Jobs"
    ↓
View Job Feed / Map
    ↓
[Apply Filters]
    ↓
View Results
    ↓
Click Job
    ↓
Job Details Page
    ↓
[Save / Apply / Message]
    ↓
View Matches or Back
```

### 2.4 Skill Evaluation Flow

```
Dashboard > Evaluations
    ↓
Select Skill Category
    ↓
Start Evaluation
    ↓
LLM Generates 20 Questions
    ↓
Answer All Questions
    ↓
Submit
    ↓
LLM Evaluation (2 min)
    ↓
View Results & Feedback
    ↓
Share Scores with Clients
```

---

## 3. Key Page Structures

### 3.1 Dashboard (Candidate)

**Layout:** Header + Sidebar + Main Content

**Main Content Sections:**
1. **Quick Stats Card**
   - Profile Completion %
   - Pending Matches
   - Messages Count
   - Evaluations Completed

2. **Matches Feed**
   - List of matched jobs
   - Match % score
   - Company info
   - Action buttons (Save, Apply, Dismiss)

3. **Recommended Jobs**
   - Based on profile & skills
   - Top 5 recommendations
   - Quick preview cards

4. **Recent Activity**
   - Profile views
   - Messages received
   - New matches

---

### 3.2 Job Details Page

**Layout:** Header + Hero Section + Tabbed Content

**Sections:**
1. **Hero**
   - Company logo
   - Job title
   - Company name
   - Location
   - Salary range
   - Job type badge

2. **Match Score Card**
   - Overall match %
   - Component breakdown (skill, exp, location)
   - Top matching skills

3. **Tabs**
   - **Description** - Full job description, responsibilities
   - **Requirements** - Skills, experience needed
   - **Company** - Company profile, size, industry
   - **Matches** - Other candidates (if admin)

4. **Action Bar**
   - Save button
   - Apply button
   - Message company
   - Share

---

### 3.3 Public Profile (Candidate)

**Layout:** Cover + Profile Header + Scrollable Sections

**Sections:**
1. **Header**
   - Profile image
   - Name, title
   - Location
   - Links (website, GitHub, portfolio)
   - Follow/Message buttons

2. **About**
   - Bio/headline
   - Verified skills with %
   - Evaluation scores visible

3. **Experience**
   - Timeline of past jobs
   - Roles, companies, durations

4. **Education**
   - School, degree, field
   - Graduation date

5. **Projects/Portfolio**
   - Image + description cards
   - Links to live projects

6. **Testimonials**
   - Reviews from clients
   - Star ratings

---

## 4. Component Hierarchy

### Navigation Components
- **Main Header**
  - Logo
  - Search & Filters
  - User Menu
  - Notifications
  - Settings

- **Sidebar Navigation** (Dashboard)
  - Profile
  - Jobs/Candidates
  - Evaluations
  - Messages
  - Settings

- **Mobile Bottom Nav**
  - Explore
  - Messages
  - My Jobs/Gigs
  - Profile

### Content Components
- **Card Components**
  - JobCard
  - CandidateCard
  - MatchCard
  - MessageCard

- **Form Components**
  - ResumeUploadForm
  - ProfileEditForm
  - JobPostingForm
  - EvaluationForm

- **Data Display**
  - JobsList
  - CandidatesList
  - MatchesList
  - EvaluationResults

- **Interactive Elements**
  - Interactive Map
  - Message Thread
  - Notification Center
  - Filters & Sorting

---

## 5. Information Architecture Principles

### 5.1 Organization Approach
- **By User Role:** Candidate vs Client dashboards
- **By Task:** Jobs, Profile, Evaluations are primary task areas
- **By Action:** Search, Filter, View, Apply

### 5.2 Navigation Hierarchy
```
Level 1: Main Section (Candidates, Jobs, Evaluations)
  ↓
Level 2: Subsection (My Jobs, Saved Jobs, Recommended)
  ↓
Level 3: Item Details (Job Details, Candidate Profile)
  ↓
Level 4: Related Content (Company Info, Recommendations)
```

### 5.3 URL Structure

```
# Candidate Routes
/dashboard                          - Main dashboard
/profile                            - My profile
/profile/:username                  - Public profile
/profile/edit                       - Edit my profile
/resume/upload                      - Upload resume
/jobs                               - Job feed
/jobs/explore                       - Explore with map
/jobs/:id                           - Job details
/jobs/saved                         - Saved jobs
/evaluations                        - Evaluations home
/evaluations/:skillId              - Start evaluation
/evaluations/results/:evaluationId - View results
/messages                           - Messages home
/messages/:conversationId          - Message thread
/matches                            - My matches
/settings                           - Settings

# Client Routes
/client/dashboard                   - Dashboard
/client/company                     - Company profile
/client/jobs/post                   - Post new job
/client/jobs                        - My job postings
/client/jobs/:id                    - Job details & analytics
/client/candidates                  - Search candidates
/client/candidates/:username       - Candidate profile
/client/candidates/saved           - Saved candidates
/client/matches                     - Matched candidates
/client/messages                    - Messages
/client/settings                    - Settings

# Admin Routes
/admin/dashboard                    - Dashboard
/admin/users                        - User management
/admin/users/:id                    - User details
/admin/moderation                   - Content moderation
/admin/analytics                    - Analytics
/admin/settings                     - System settings
```

---

## 6. Data Model & Content Relationships

### Entities

```
User (Parent)
├── Profile (Candidate)
│   ├── Resume (many)
│   ├── Skills (many)
│   ├── Experience (many)
│   ├── Education (many)
│   ├── Projects (many)
│   └── Evaluations (many)
│
├── Messages (Send/Receive)
├── Saved Items (Jobs/Candidates)
└── Notifications

Company (Parent)
├── Jobs (many)
├── Team Members
└── Saved Candidates

Job (Parent)
├── Applications (many)
├── Matches (many)
└── Analytics

Match (Parent)
├── Candidate
└── Job
```

---

## 7. Interaction Patterns

### 7.1 Discovery Patterns
- **Browse:** Job feed, candidate list
- **Search:** Full-text search with filters
- **Map:** Geographical discovery
- **Personalized:** AI-powered recommendations

### 7.2 Action Patterns
- **Primary:** Apply, Save, Message
- **Secondary:** Share, Report, Archive
- **Bulk:** Select multiple items

### 7.3 Communication Patterns
- **Synchronous:** In-app messaging
- **Asynchronous:** Notifications, email digests
- **Real-time:** Realtime updates for matches

---

## 8. Accessibility Considerations

### 8.1 Keyboard Navigation
- All interactive elements reachable via Tab
- Clear focus indicators
- Escape key closes modals
- Enter submits forms

### 8.2 Screen Reader Support
- Semantic HTML structure
- Descriptive alt text for images
- ARIA labels for icons
- Form field associations

### 8.3 Visual Accessibility
- Color contrast > 4.5:1
- Clear typography hierarchy
- Readable font sizes
- Reduced motion support

---

## 9. Mobile Considerations

### 9.1 Mobile-First Approach
- Single column layout
- Stacked navigation
- Touch-friendly buttons (>48px)
- Swipe gestures for navigation

### 9.2 Responsive Breakpoints
```
Mobile:    < 640px   (1 column)
Tablet:    640-1024px (1-2 columns)
Desktop:   > 1024px  (2-3 columns)
```

### 9.3 Mobile-Specific Features
- Bottom tab navigation
- Pull-to-refresh
- Share to native apps
- One-touch apply
- SMS notifications (future)

---

## 10. Search & Discoverability

### 10.1 Search Scope
- **Job Search:** Title, description, requirements, company
- **Candidate Search:** Name, skills, experience, education
- **Company Search:** Name, industry, location

### 10.2 Filters
- **Job Filters:** Salary, location, experience, job type, industry
- **Candidate Filters:** Skills, experience, location, availability
- **Saved Filters:** Users can save common filter combinations

### 10.3 Sorting Options
- **Relevance** (default)
- **Most Recent**
- **Match Score** (personalized)
- **Popular**
- **Distance**

---

## Document Control

**Version History:**
| Version | Date | Changes |
|---------|------|---------|
| 1.0 | Mar 2025 | Initial IA |

**Review Status:**
- [ ] UX Lead Review
- [ ] Product Manager Review
- [ ] Engineering Lead Review
