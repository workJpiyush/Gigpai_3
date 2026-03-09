# 05. Database Schema & Design

**Project:** Gigpai  
**Version:** 1.0  
**Last Updated:** March 2025

---

## 1. Entity Relationship Diagram (ERD)

```
┌──────────────────┐
│   auth.users     │ (Managed by Supabase)
│  (id, email,     │
│   password_hash) │
└────────┬─────────┘
         │
         │ 1:1
         │
    ┌────▼──────────────────────────────────────┐
    │         profiles (Core User)               │
    │  ┌──────────────────────────────────────┐ │
    │  │ • id (PK)                            │ │
    │  │ • user_id (FK) UNIQUE                │ │
    │  │ • role (candidate/client/admin)      │ │
    │  │ • full_name, avatar_url              │ │
    │  │ • bio, headline, location            │ │
    │  │ • website_url, github, linkedin      │ │
    │  │ • created_at, updated_at             │ │
    │  └──────────────────────────────────────┘ │
    └─┬───────────┬────────┬──────────┬─────────┘
      │           │        │          │
    1:N       1:N       1:N        1:1
      │           │        │          │
   ┌──┴───┐  ┌───┴──┐ ┌────┴─┐  ┌─────┴──┐
   │resumes│ │skills│ │exper-│  │companies│
   │       │ │      │ │ience │  │         │
   └───────┘ └──────┘ └──────┘  └────┬────┘
                                      │
                                    1:N
                                      │
                                  ┌───▼──┐
                                  │ jobs │
                                  └───┬──┘
                                      │
                                    1:N
                                      │
                                  ┌───▼──────┐
                                  │ matches  │
                                  └──────────┘
```

---

## 2. Detailed Table Schemas

### 2.1 Authentication & Core

```sql
-- auth.users (Supabase Managed - DO NOT ALTER)
CREATE TABLE auth.users (
  id UUID NOT NULL PRIMARY KEY,
  instance_id UUID,
  email VARCHAR(255) UNIQUE,
  encrypted_password VARCHAR(255),
  email_confirmed_at TIMESTAMP WITH TIME ZONE,
  phone VARCHAR(15),
  phone_confirmed_at TIMESTAMP WITH TIME ZONE,
  raw_app_meta_data JSONB,
  raw_user_meta_data JSONB,
  aud VARCHAR(255),
  confirmationtoken VARCHAR(255),
  confirmation_sent_at TIMESTAMP WITH TIME ZONE,
  recovery_token VARCHAR(255),
  recovery_sent_at TIMESTAMP WITH TIME ZONE,
  email_change_token_new VARCHAR(255),
  email_change VARCHAR(255),
  email_change_sent_at TIMESTAMP WITH TIME ZONE,
  last_sign_in_at TIMESTAMP WITH TIME ZONE,
  raw_identity_data JSONB,
  identities JSONB,
  created_at TIMESTAMP WITH TIME ZONE,
  updated_at TIMESTAMP WITH TIME ZONE,
  deleted_at TIMESTAMP WITH TIME ZONE
);

-- Profiles table
CREATE TABLE profiles (
  id UUID NOT NULL DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID NOT NULL UNIQUE REFERENCES auth.users(id) ON DELETE CASCADE,
  role VARCHAR(50) NOT NULL DEFAULT 'candidate' CHECK (role IN ('candidate', 'client', 'admin')),
  full_name VARCHAR(255),
  avatar_url TEXT,
  bio TEXT,
  headline VARCHAR(255),
  location VARCHAR(255),
  latitude FLOAT8,
  longitude FLOAT8,
  website_url TEXT,
  github_url TEXT,
  linkedin_url TEXT,
  profile_completeness INTEGER DEFAULT 0,
  is_verified BOOLEAN DEFAULT false,
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
  
  CONSTRAINT website_url_format CHECK (website_url IS NULL OR website_url LIKE 'http%'),
  CONSTRAINT github_url_format CHECK (github_url IS NULL OR github_url LIKE '%github%')
);

CREATE INDEX profiles_user_id_idx ON profiles(user_id);
CREATE INDEX profiles_role_idx ON profiles(role);
CREATE INDEX profiles_location_idx ON profiles(location);

-- Enable RLS
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view their own profile" ON profiles
  FOR SELECT USING (
    auth.uid() = user_id OR is_verified = true
  );

CREATE POLICY "Users can update their own profile" ON profiles
  FOR UPDATE USING (auth.uid() = user_id);

-- Audit trigger
CREATE TRIGGER profiles_updated_at
  BEFORE UPDATE ON profiles
  FOR EACH ROW
  EXECUTE FUNCTION update_updated_at_column();
```

### 2.2 Resume & Education

```sql
CREATE TABLE resumes (
  id UUID NOT NULL DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID NOT NULL REFERENCES profiles(user_id) ON DELETE CASCADE,
  file_url TEXT NOT NULL,
  file_name VARCHAR(255) NOT NULL,
  file_size INTEGER NOT NULL,
  parsed_data JSONB,
  extraction_confidence FLOAT8,
  is_primary BOOLEAN DEFAULT false,
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

CREATE INDEX resumes_user_id_idx ON resumes(user_id);
ALTER TABLE resumes ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view own resumes" ON resumes
  FOR SELECT USING (auth.uid() = user_id);

CREATE POLICY "Users can insert own resumes" ON resumes
  FOR INSERT WITH CHECK (auth.uid() = user_id);

-- Education
CREATE TABLE education (
  id UUID NOT NULL DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID NOT NULL REFERENCES profiles(user_id) ON DELETE CASCADE,
  school_name VARCHAR(255) NOT NULL,
  degree VARCHAR(100) NOT NULL,
  field_of_study VARCHAR(100),
  start_date DATE,
  end_date DATE,
  description TEXT,
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

CREATE INDEX education_user_id_idx ON education(user_id);
ALTER TABLE education ENABLE ROW LEVEL SECURITY;
```

### 2.3 Experience & Skills

```sql
CREATE TABLE experience (
  id UUID NOT NULL DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID NOT NULL REFERENCES profiles(user_id) ON DELETE CASCADE,
  company_name VARCHAR(255) NOT NULL,
  position VARCHAR(255) NOT NULL,
  description TEXT,
  industry VARCHAR(100),
  employment_type VARCHAR(50),
  start_date DATE NOT NULL,
  end_date DATE,
  is_current BOOLEAN DEFAULT false,
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

CREATE INDEX experience_user_id_idx ON experience(user_id);
ALTER TABLE experience ENABLE ROW LEVEL SECURITY;

-- Skills
CREATE TABLE skills (
  id UUID NOT NULL DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID NOT NULL REFERENCES profiles(user_id) ON DELETE CASCADE,
  skill_name VARCHAR(100) NOT NULL,
  category VARCHAR(50),
  proficiency_level VARCHAR(50) NOT NULL CHECK (proficiency_level IN ('beginner', 'intermediate', 'advanced', 'expert')),
  is_verified BOOLEAN DEFAULT false,
  endorsements INTEGER DEFAULT 0,
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
  
  UNIQUE(user_id, skill_name)
);

CREATE INDEX skills_user_id_idx ON skills(user_id);
CREATE INDEX skills_skill_name_idx ON skills(skill_name);
ALTER TABLE skills ENABLE ROW LEVEL SECURITY;

-- Skill endorsements
CREATE TABLE skill_endorsements (
  id UUID NOT NULL DEFAULT gen_random_uuid() PRIMARY KEY,
  skill_id UUID NOT NULL REFERENCES skills(id) ON DELETE CASCADE,
  endorsed_by UUID NOT NULL REFERENCES profiles(user_id) ON DELETE CASCADE,
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
  
  UNIQUE(skill_id, endorsed_by)
);
```

### 2.4 Companies & Jobs

```sql
CREATE TABLE companies (
  id UUID NOT NULL DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID NOT NULL UNIQUE REFERENCES profiles(user_id) ON DELETE CASCADE,
  name VARCHAR(255) NOT NULL,
  slug VARCHAR(255) UNIQUE NOT NULL,
  description TEXT,
  logo_url TEXT,
  website TEXT,
  industry VARCHAR(100),
  company_size VARCHAR(50),
  location VARCHAR(255),
  latitude FLOAT8,
  longitude FLOAT8,
  founded_year INTEGER,
  is_verified BOOLEAN DEFAULT false,
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

CREATE INDEX companies_slug_idx ON companies(slug);
ALTER TABLE companies ENABLE ROW LEVEL SECURITY;

-- Jobs
CREATE TABLE jobs (
  id UUID NOT NULL DEFAULT gen_random_uuid() PRIMARY KEY,
  company_id UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
  title VARCHAR(255) NOT NULL,
  slug VARCHAR(255),
  description TEXT NOT NULL,
  requirements JSONB,
  nice_to_have JSONB,
  location VARCHAR(255) NOT NULL,
  latitude FLOAT8,
  longitude FLOAT8,
  salary_min INTEGER,
  salary_max INTEGER,
  currency VARCHAR(3) DEFAULT 'USD',
  job_type VARCHAR(50) NOT NULL CHECK (job_type IN ('full-time', 'part-time', 'intern', 'contract', 'freelance')),
  industry VARCHAR(100),
  experience_level VARCHAR(50),
  status VARCHAR(50) NOT NULL DEFAULT 'draft' CHECK (status IN ('draft', 'published', 'closed', 'archived')),
  available_positions INTEGER DEFAULT 1,
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
  published_at TIMESTAMP WITH TIME ZONE,
  closed_at TIMESTAMP WITH TIME ZONE
);

CREATE INDEX jobs_company_id_idx ON jobs(company_id);
CREATE INDEX jobs_status_idx ON jobs(status);
CREATE INDEX jobs_location_idx ON jobs USING GiST (ll_to_earth(latitude, longitude));
ALTER TABLE jobs ENABLE ROW LEVEL SECURITY;
```

### 2.5 Evaluations & Matches

```sql
CREATE TABLE evaluations (
  id UUID NOT NULL DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID NOT NULL REFERENCES profiles(user_id) ON DELETE CASCADE,
  skill_category VARCHAR(100) NOT NULL,
  skill_id UUID REFERENCES skills(id),
  questions JSONB NOT NULL,
  answers JSONB NOT NULL,
  feedback JSONB,
  overall_score INTEGER,
  time_spent_seconds INTEGER,
  status VARCHAR(50) DEFAULT 'completed' CHECK (status IN ('draft', 'in_progress', 'completed')),
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
  completed_at TIMESTAMP WITH TIME ZONE
);

CREATE INDEX evaluations_user_id_idx ON evaluations(user_id);
CREATE INDEX evaluations_skill_category_idx ON evaluations(skill_category);
ALTER TABLE evaluations ENABLE ROW LEVEL SECURITY;

-- Matches (AI-generated candidate-job compatibility)
CREATE TABLE matches (
  id UUID NOT NULL DEFAULT gen_random_uuid() PRIMARY KEY,
  candidate_id UUID NOT NULL REFERENCES profiles(user_id) ON DELETE CASCADE,
  job_id UUID NOT NULL REFERENCES jobs(id) ON DELETE CASCADE,
  match_score FLOAT8 NOT NULL CHECK (match_score >= 0 AND match_score <= 100),
  skill_score FLOAT8,
  experience_score FLOAT8,
  location_score FLOAT8,
  culture_fit_score FLOAT8,
  matching_skills JSONB,
  missing_skills JSONB,
  status VARCHAR(50) NOT NULL DEFAULT 'matched' CHECK (status IN ('matched', 'viewed', 'applied', 'accepted', 'rejected')),
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
  
  UNIQUE(candidate_id, job_id)
);

CREATE INDEX matches_candidate_id_idx ON matches(candidate_id);
CREATE INDEX matches_job_id_idx ON matches(job_id);
CREATE INDEX matches_score_idx ON matches(match_score DESC);
ALTER TABLE matches ENABLE ROW LEVEL SECURITY;
```

### 2.6 Messaging & Notifications

```sql
CREATE TABLE conversations (
  id UUID NOT NULL DEFAULT gen_random_uuid() PRIMARY KEY,
  participant1_id UUID NOT NULL REFERENCES profiles(user_id) ON DELETE CASCADE,
  participant2_id UUID NOT NULL REFERENCES profiles(user_id) ON DELETE CASCADE,
  last_message_at TIMESTAMP WITH TIME ZONE,
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
  
  CHECK (participant1_id != participant2_id)
);

CREATE INDEX conversations_participants_idx ON conversations(participant1_id, participant2_id);

-- Messages
CREATE TABLE messages (
  id UUID NOT NULL DEFAULT gen_random_uuid() PRIMARY KEY,
  conversation_id UUID NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
  sender_id UUID NOT NULL REFERENCES profiles(user_id) ON DELETE CASCADE,
  content TEXT NOT NULL,
  is_read BOOLEAN DEFAULT false,
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

CREATE INDEX messages_conversation_id_idx ON messages(conversation_id);
CREATE INDEX messages_sender_id_idx ON messages(sender_id);
ALTER TABLE messages ENABLE ROW LEVEL SECURITY;

-- Notifications
CREATE TABLE notifications (
  id UUID NOT NULL DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID NOT NULL REFERENCES profiles(user_id) ON DELETE CASCADE,
  type VARCHAR(50) NOT NULL,
  title VARCHAR(255) NOT NULL,
  message TEXT,
  data JSONB,
  is_read BOOLEAN DEFAULT false,
  is_archived BOOLEAN DEFAULT false,
  read_at TIMESTAMP WITH TIME ZONE,
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

CREATE INDEX notifications_user_id_idx ON notifications(user_id);
CREATE INDEX notifications_created_at_idx ON notifications(created_at DESC);
ALTER TABLE notifications ENABLE ROW LEVEL SECURITY;
```

### 2.7 Saved Items & Interactions

```sql
CREATE TABLE saved_jobs (
  id UUID NOT NULL DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID NOT NULL REFERENCES profiles(user_id) ON DELETE CASCADE,
  job_id UUID NOT NULL REFERENCES jobs(id) ON DELETE CASCADE,
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
  
  UNIQUE(user_id, job_id)
);

CREATE INDEX saved_jobs_user_id_idx ON saved_jobs(user_id);

-- Saved candidates (for clients)
CREATE TABLE saved_candidates (
  id UUID NOT NULL DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID NOT NULL REFERENCES profiles(user_id) ON DELETE CASCADE,
  candidate_id UUID NOT NULL REFERENCES profiles(user_id) ON DELETE CASCADE,
  notes TEXT,
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
  
  UNIQUE(user_id, candidate_id),
  CHECK (user_id != candidate_id)
);

CREATE INDEX saved_candidates_user_id_idx ON saved_candidates(user_id);

-- Profile views
CREATE TABLE profile_views (
  id UUID NOT NULL DEFAULT gen_random_uuid() PRIMARY KEY,
  profile_id UUID NOT NULL REFERENCES profiles(user_id) ON DELETE CASCADE,
  viewed_by UUID NOT NULL REFERENCES profiles(user_id) ON DELETE CASCADE,
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
  
  CHECK (profile_id != viewed_by)
);

CREATE INDEX profile_views_profile_id_idx ON profile_views(profile_id);
```

---

## 3. Indexes & Query Optimization

### 3.1 Critical Indexes

```sql
-- Full-text search indexes
CREATE INDEX profiles_full_text_idx ON profiles USING GIN (
  to_tsvector('english', COALESCE(full_name, '') || ' ' || COALESCE(headline, ''))
);

CREATE INDEX jobs_full_text_idx ON jobs USING GIN (
  to_tsvector('english', COALESCE(title, '') || ' ' || COALESCE(description, ''))
);

-- Geospatial indexes (for map queries)
CREATE INDEX jobs_location_gist_idx ON jobs USING GIST (
  ll_to_earth(latitude, longitude)
);

-- Performance indexes for common queries
CREATE INDEX matches_score_status_idx ON matches(match_score DESC, status);
CREATE INDEX jobs_status_published_idx ON jobs(status, published_at DESC);
CREATE INDEX evaluations_user_recent_idx ON evaluations(user_id, created_at DESC);
```

### 3.2 Query Patterns

```sql
-- Find best matches for a candidate
SELECT * FROM matches
WHERE candidate_id = $1
ORDER BY match_score DESC
LIMIT 20;

-- Find jobs near location
SELECT * FROM jobs 
WHERE d <-> ll_to_earth($1, $2) < 3000
AND status = 'published'
LIMIT 20;

-- Get candidate profile with skills and experience
SELECT p.*, 
       s.skill_name, s.proficiency_level,
       e.company_name, e.position
FROM profiles p
LEFT JOIN skills s ON p.user_id = s.user_id
LEFT JOIN experience e ON p.user_id = e.user_id
WHERE p.id = $1;
```

---

## 4. RLS (Row Level Security) Policies

### 4.1 Profile Policies

```sql
-- Anyone can view public profiles
CREATE POLICY "Public profiles are viewable" ON profiles
  FOR SELECT USING (is_verified = true OR auth.uid() = user_id);

-- Users can only edit their own profile
CREATE POLICY "Users can update own profile" ON profiles
  FOR UPDATE USING (auth.uid() = user_id);

-- Users can insert their own profile
CREATE POLICY "Users can insert own profile" ON profiles
  FOR INSERT WITH CHECK (auth.uid() = user_id);
```

### 4.2 Job Policies

```sql
-- Anyone can view published jobs
CREATE POLICY "Published jobs viewable" ON jobs
  FOR SELECT USING (status = 'published');

-- Companies can edit their own jobs
CREATE POLICY "Companies can edit own jobs" ON jobs
  FOR UPDATE USING (
    auth.uid() IN (SELECT user_id FROM companies WHERE id = company_id)
  );
```

---

## 5. Data Relationships

### Foreign Key Strategy
- No orphaned records: CASCADE DELETE on profile_id
- Maintain referential integrity
- Soft deletes for critical data (add `deleted_at` column)

---

## Document Control

**Version:** 1.0  
**Last Updated:** March 2025  
**Database Version:** PostgreSQL 14+
**Supabase Version:** Latest
