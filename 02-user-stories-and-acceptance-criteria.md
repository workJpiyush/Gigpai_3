# 02. User Stories & Acceptance Criteria

**Project:** Gigpai  
**Version:** 1.0  
**Last Updated:** March 2025

---

## Overview

This document defines user stories for Gigpai organized by feature area with detailed acceptance criteria, definition of done, and estimation.

---

## Authentication & Profile Setup

### US-001: Candidate Registration with Email
**As a** GenZ job seeker  
**I want to** register using email and password  
**So that** I can access the platform and start my profile

**Acceptance Criteria:**
- [ ] User can enter email and password on registration page
- [ ] System validates email format and password strength (min 8 chars, 1 uppercase, 1 number, 1 special char)
- [ ] User receives verification email within 2 minutes
- [ ] Email verification link works for 24 hours
- [ ] User redirects to resume upload page post-verification
- [ ] Duplicate email registration is prevented with clear error message

**Definition of Done:**
- Code reviewed and merged to main
- Unit tests pass (>90% coverage)
- E2E test for complete flow
- Documentation updated

**Estimation:** 5 story points

---

### US-002: OAuth Registration (Google & LinkedIn)
**As a** GenZ candidate  
**I want to** register using Google or LinkedIn  
**So that** I can quickly create an account without entering credentials

**Acceptance Criteria:**
- [ ] Google OAuth login flow completes successfully
- [ ] LinkedIn OAuth login flow completes successfully
- [ ] User profile auto-populates from OAuth provider (name, email, profile picture)
- [ ] Duplicate account detection works correctly
- [ ] User lands on profile completion page post-signup
- [ ] Error handling for failed OAuth connections

**Definition of Done:**
- OAuth tokens securely stored
- Integration tests with real OAuth providers
- Rate limiting on OAuth endpoints
- Analytics tracking implemented

**Estimation:** 8 story points

---

### US-003: Resume Upload & AI Parsing
**As a** candidate  
**I want to** upload my resume and have it automatically parsed  
**So that** my profile is quickly populated with my experience and skills

**Acceptance Criteria:**
- [ ] User can select PDF or DOCX file (max 5MB)
- [ ] File validation shows clear error for invalid formats/sizes
- [ ] AI parsing completes within 30 seconds
- [ ] Extracted data displays in editable form (name, email, education, experience, skills)
- [ ] User can edit any extracted field
- [ ] Changes are saved and stored in database
- [ ] Parsing accuracy > 85% (manual verification)

**Definition of Done:**
- AI parsing tested on >50 real resumes
- File virus scanning implemented
- Progress indicator shown during parsing
- Error logging for failed parses

**Estimation:** 13 story points

---

## Profile Management

### US-004: Create & Edit Public Profile
**As a** candidate  
**I want to** create and edit my public profile  
**So that** employers can see my complete professional background

**Acceptance Criteria:**
- [ ] User can add/edit: about, skills, experience, education, projects
- [ ] Profile can include images and project links
- [ ] User can preview profile as public sees it
- [ ] Profile changes save automatically (with confirmation message)
- [ ] Public profile URL is unique and shareable
- [ ] Profile completeness indicator shows progress

**Definition of Done:**
- All fields validated with Zod schemas
- Auto-save debounced to prevent excessive DB writes
- Real-time preview mode
- Mobile responsive

**Estimation:** 8 story points

---

### US-005: View Public Profile as Client
**As a** hiring manager  
**I want to** view a candidate's public profile  
**So that** I can evaluate their qualifications and experience

**Acceptance Criteria:**
- [ ] Public profile displays all candidate information clearly
- [ ] Images and media render correctly
- [ ] Profile includes skill badges with proficiency levels
- [ ] Experience timeline is visually organized
- [ ] Client can save profile to favorites
- [ ] Direct message option available from profile
- [ ] Profile view triggers notification to candidate

**Definition of Done:**
- RLS policies prevent unauthorized edits
- View tracking implemented
- Mobile-optimized layout
- Performance < 2 second load time

**Estimation:** 5 story points

---

## Skill Evaluation System

### US-006: Initiate Skill Evaluation
**As a** candidate  
**I want to** start a skill evaluation for a specific skill  
**So that** I can demonstrate my proficiency to potential employers

**Acceptance Criteria:**
- [ ] Candidate selects from list of available skills
- [ ] System generates 20 unique questions (via LLM)
- [ ] All questions display on single page
- [ ] Questions are clear and profession-appropriate
- [ ] Timer shows remaining evaluation time (30 minutes)
- [ ] User can save and resume evaluation later
- [ ] Rate limit: 5 evaluations per month per user

**Definition of Done:**
- LLM prompt optimized for question quality
- Question diversity tested across skill categories
- Resume functionality verified
- Analytics tracking for engagement

**Estimation:** 8 story points

---

### US-007: Submit Evaluation & Receive Feedback
**As a** candidate  
**I want to** submit my evaluation answers and receive AI feedback  
**So that** I understand my skill strengths and gaps

**Acceptance Criteria:**
- [ ] User answers all 20 questions (validation prevents submission if incomplete)
- [ ] Answers submitted to LLM for evaluation
- [ ] Feedback delivered within 2 minutes
- [ ] Feedback includes: score (1-10), strengths, improvements, comments
- [ ] User can view results immediately
- [ ] Results stored in database with timestamp
- [ ] Client can view candidates' evaluation scores

**Definition of Done:**
- LLM evaluation tested for consistency (variance < 10%)
- Feedback quality reviewed (min 8/10 rating)
- Results page UI approved by design
- Evaluation scores searchable by clients

**Estimation:** 10 story points

---

## Matching System

### US-008: View Matched Candidates (for Clients)
**As a** hiring manager  
**I want to** see candidates matched to my job postings  
**So that** I can review qualified candidates quickly

**Acceptance Criteria:**
- [ ] Matched candidates list displays with match scores
- [ ] Sort by: match score, most recent, rating
- [ ] Filter by: skill, experience level, location
- [ ] Click candidate to view full profile
- [ ] Match score breakdown shows skill/experience/location components
- [ ] Quick actions: message, save, invite
- [ ] Notification shows when new matches appear

**Definition of Done:**
- Matching algorithm tested and validated
- UI shows real-time updates
- Search performance < 500ms for 1000+ candidates
- A/B testing on sort/filter options

**Estimation:** 13 story points

---

### US-009: View Matched Jobs (for Candidates)
**As a** candidate  
**I want to** see job postings matched to my profile  
**So that** I can find relevant opportunities easily

**Acceptance Criteria:**
- [ ] Matched jobs list organized by match score
- [ ] Sort: match score, salary, location, most recent
- [ ] Filter: job type, industry, location radius, salary range
- [ ] Job card shows: title, company, match score, salary range, location
- [ ] Click job to view full details
- [ ] Save jobs to favorites
- [ ] Instant notifications for top matches

**Definition of Done:**
- Matching algorithm validated
- Filters tested for performance
- Mobile-optimized card layout
- Analytics on save/view actions

**Estimation:** 10 story points

---

## Job Management

### US-010: Post New Job (for Clients)
**As a** hiring manager  
**I want to** create and post a new job listing  
**So that** I can receive applications from qualified candidates

**Acceptance Criteria:**
- [ ] Form allows input: title, description, requirements, salary range, location, job type
- [ ] Requirements can be tagged (comma-separated or tag selector)
- [ ] Location can be searched via autocomplete
- [ ] Salary range with currency selector
- [ ] Job type options: Full-time, Part-time, Intern, Freelance
- [ ] Form validation prevents submission with missing required fields
- [ ] Job publishes immediately and shows in candidate feed
- [ ] Client sees job in "My Postings" list

**Definition of Done:**
- Form validation with Zod schemas
- Rich text editor for job description
- SEO meta tags for job posting
- Publishing analytics tracked

**Estimation:** 8 story points

---

### US-011: Interactive Map View
**As a** candidate  
**I want to** view jobs on an interactive map  
**So that** I can find opportunities near me or in specific locations

**Acceptance Criteria:**
- [ ] Map displays job markers at posted locations
- [ ] Clustering for high-density areas (100+ markers)
- [ ] Filter by: radius (1-50km), job type, industry, salary range
- [ ] Click marker to view job preview popup
- [ ] Search location via autocomplete
- [ ] Mobile-responsive touchscreen controls
- [ ] Map loads within 3 seconds

**Definition of Done:**
- Map library tested (Mapbox vs Leaflet)
- Clustering algorithm performance tested
- Mobile UX approved
- Accessibility tested for map navigation

**Estimation:** 13 story points

---

## Messaging & Notifications

### US-012: Direct Messaging
**As a** candidate or client  
**I want to** send direct messages to other platform users  
**So that** I can discuss opportunity details

**Acceptance Criteria:**
- [ ] User can initiate message from profile or match
- [ ] Messages list shows conversations with latest message preview
- [ ] Chat interface allows text messages
- [ ] Message read/unread status tracked
- [ ] Notifications alert user to new messages
- [ ] Messages persist and load on return
- [ ] User can delete messages
- [ ] Real-time message delivery using Supabase Realtime

**Definition of Done:**
- Message encryption for sensitive data
- Rate limiting to prevent spam
- Reporting/blocking feature for abusive messages
- Chat UI tested for responsiveness

**Estimation:** 10 story points

---

### US-013: Real-Time Notifications
**As a** user  
**I want to** receive real-time notifications for important events  
**So that** I stay updated on opportunities and interactions

**Acceptance Criteria:**
- [ ] New match notifications appear in-app
- [ ] Message notifications alert user
- [ ] Job application notifications (for clients)
- [ ] Profile view notifications (for candidates)
- [ ] User can customize notification preferences
- [ ] Email digest option (daily/weekly)
- [ ] Notification badge on app icon
- [ ] Push notifications (future phase)

**Definition of Done:**
- Notification delivery tested for latency < 5 seconds
- User preferences stored and respected
- Duplicate notification prevention
- Analytics on notification click-through

**Estimation:** 8 story points

---

## Admin & Moderation

### US-014: User Management Dashboard (Admin)
**As a** platform admin  
**I want to** manage users and view platform statistics  
**So that** I can maintain platform health and quality

**Acceptance Criteria:**
- [ ] Admin dashboard shows total users, registrations, active users
- [ ] Admin can view list of all users with: email, role, registration date, status
- [ ] Admin can suspend/activate user accounts
- [ ] Admin can delete user data (with confirmation)
- [ ] Search and filter users by: email, name, role, status
- [ ] View user activity logs
- [ ] View reported content/violations

**Definition of Done:**
- Role-based access control tested
- Audit logging for all admin actions
- Data export functionality (CSV)
- Admin activity dashboard

**Estimation:** 13 story points

---

### US-015: Content Moderation
**As a** moderator  
**I want to** review and act on flagged content  
**So that** platform maintains quality standards

**Acceptance Criteria:**
- [ ] Flagged content appears in moderation queue
- [ ] Flag reason visible to moderator
- [ ] Moderator can: approve, reject, or request edit
- [ ] Rejected content hidden from public
- [ ] User notified of moderation action
- [ ] Appeal process available to users
- [ ] Moderation history visible

**Definition of Done:**
- Moderation workflow tested end-to-end
- Clear guidelines documented
- Moderator training materials ready
- Analytics on moderation decisions

**Estimation:** 8 story points

---

## Search & Discovery

### US-016: Advanced Search
**As a** user  
**I want to** search for jobs/candidates with multiple filters  
**So that** I can find exactly what I need quickly

**Acceptance Criteria:**
- [ ] Full-text search across job titles and descriptions
- [ ] Full-text search across candidate profiles
- [ ] Multi-filter support: skill, experience, location, salary, job type
- [ ] Saved searches feature
- [ ] Search results display relevant matches first
- [ ] Search suggestions/autocomplete
- [ ] Response time < 500ms for search

**Definition of Done:**
- Search algorithm optimized for relevance
- Elasticsearch integration for advanced search
- Popular searches tracked
- Search analytics dashboard

**Estimation:** 13 story points

---

## Analytics & Reporting

### US-017: User Analytics Dashboard
**As a** platform admin or client  
**I want to** view analytics about my usage  
**So that** I can understand engagement and optimize my strategy

**Acceptance Criteria:**
- [ ] View profile views, applications, matches over time
- [ ] Charts for: daily active users, registrations, job postings
- [ ] Filter by: date range, region, job type
- [ ] Export reports as PDF/CSV
- [ ] Real-time dashboard updates
- [ ] Comparison metrics (week-over-week, month-over-month)

**Definition of Done:**
- Analytics data pipeline tested
- Visualizations approved by product
- Performance for large datasets
- GDPR compliance for analytics

**Estimation:** 10 story points

---

## Estimation Summary

| Feature | Total Story Points |
|---------|-------------------|
| Authentication & Setup | 26 |
| Profile Management | 13 |
| Skill Evaluation | 18 |
| Matching System | 23 |
| Job Management | 21 |
| Messaging | 18 |
| Admin & Moderation | 21 |
| Search | 13 |
| Analytics | 10 |
| **TOTAL** | **163** |

---

## Release Planning

**MVP (3 months):** 100 story points
- Authentication, Profile, Resume Upload
- Basic Matching Algorithm
- Skill Evaluation MVP
- Job Posting & Browsing
- Direct Messaging

**Phase 2 (Months 4-6):** 30 story points
- Advanced Matching
- Map View
- Advanced Search
- Admin Dashboard

**Phase 3 (Months 7-9):** 33 story points
- Content Moderation
- Analytics Dashboard
- Mobile App
- Payment Integration

---

## Document Control

**Review Checklist:**
- [ ] Product Manager Review
- [ ] Engineering Lead Review
- [ ] QA Lead Review
- [ ] Design Lead Review

**Last Updated:** March 2025  
**Next Review:** Every 2 weeks during development
