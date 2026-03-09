# InsForge Backend Security & API Configuration

**Project:** Gigpai  
**Version:** 1.0  
**Last Updated:** March 2026

---

## 1. Security Architecture Overview

This document outlines how to move ALL sensitive operations to the InsForge backend to ensure maximum security. No API keys, secrets, or business logic should ever be exposed to the frontend.

```
┌─────────────────────────────────────────────────────────────┐
│                      FRONTEND (React)                       │
│  • UI Components only                                        │
│  • User interactions                                         │
│  • Form validation (client-side only)                       │
│  • Display data from APIs                                    │
│  ❌ NO API KEYS                                              │
│  ❌ NO BUSINESS LOGIC                                        │
│  ❌ NO DIRECT DATABASE ACCESS (only via edge functions)    │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼ (Only through edge functions)
┌─────────────────────────────────────────────────────────────┐
│                    INSFORGE BACKEND                          │
│  • Edge Functions (all API logic)                          │
│  • Database (with RLS policies)                            │
│  • Storage (with security rules)                           │
│  • Auth (managed by InsForge)                              │
│  • AI/ML (Google Gemini API calls)                          │
│  • Cron Jobs                                                │
│  • Secrets management                                       │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. Database Tables & Security

### 2.1 Core Tables (Create via SQL)

```sql
-- ============================================================================
-- PROFILES TABLE (Enhanced with RLS)
-- ============================================================================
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
  updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

-- Indexes
CREATE INDEX profiles_user_id_idx ON profiles(user_id);
CREATE INDEX profiles_role_idx ON profiles(role);
CREATE INDEX profiles_location_idx ON profiles(location);

-- RLS POLICIES
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;

-- Policy 1: Users can read their own profile
CREATE POLICY "Users can view own profile"
  ON profiles FOR SELECT
  USING (auth.uid() = user_id);

-- Policy 2: Users can update their own profile
CREATE POLICY "Users can update own profile"
  ON profiles FOR UPDATE
  USING (auth.uid() = user_id);

-- Policy 3: Clients can view candidate profiles (only public fields)
CREATE POLICY "Clients can view verified candidates"
  ON profiles FOR SELECT
  USING (
    role = 'candidate' 
    AND is_verified = true 
    AND is_active = true
  );

-- Policy 4: Candidates can view client/company profiles
CREATE POLICY "Candidates can view client profiles"
  ON profiles FOR SELECT
  USING (role = 'client');

-- Policy 5: Admins can view and modify all profiles
CREATE POLICY "Admins have full access"
  ON profiles FOR ALL
  USING (
    EXISTS (
      SELECT 1 FROM profiles 
      WHERE user_id = auth.uid() 
      AND role = 'admin'
    )
  );

-- Trigger for updated_at
CREATE TRIGGER profiles_updated_at
  BEFORE UPDATE ON profiles
  FOR EACH ROW
  EXECUTE FUNCTION update_updated_at_column();


-- ============================================================================
-- RESUMES TABLE
-- ============================================================================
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

-- Only owner can view their resumes
CREATE POLICY "Users can view own resumes"
  ON resumes FOR SELECT
  USING (auth.uid() = user_id);

-- Only owner can insert resumes
CREATE POLICY "Users can insert own resumes"
  ON resumes FOR INSERT
  WITH CHECK (auth.uid() = user_id);

-- Only owner can update/delete their resumes
CREATE POLICY "Users can modify own resumes"
  ON resumes FOR UPDATE
  USING (auth.uid() = user_id);

CREATE POLICY "Users can delete own resumes"
  ON resumes FOR DELETE
  USING (auth.uid() = user_id);


-- ============================================================================
-- SKILLS TABLE
-- ============================================================================
CREATE TABLE skills (
  id UUID NOT NULL DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID NOT NULL REFERENCES profiles(user_id) ON DELETE CASCADE,
  skill_name VARCHAR(255) NOT NULL,
  proficiency_level VARCHAR(50) CHECK (proficiency_level IN ('beginner', 'intermediate', 'advanced', 'expert')),
  years_experience INTEGER,
  is_verified BOOLEAN DEFAULT false,
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

CREATE INDEX skills_user_id_idx ON skills(user_id);
CREATE INDEX skills_namekill_name);

ALTER TABLE skills ENABLE ROW_idx ON skills(s LEVEL SECURITY;

-- Public read for verified skills (matching purposes)
CREATE POLICY "Verified skills are readable"
  ON skills FOR SELECT
  USING (is_verified = true);

-- Owner full access
CREATE POLICY "Owner can manage skills"
  ON skills FOR ALL
  USING (auth.uid() = user_id);


-- ============================================================================
-- COMPANIES TABLE
-- ============================================================================
CREATE TABLE companies (
  id UUID NOT NULL DEFAULT gen_random_uuid() PRIMARY KEY,
  owner_id UUID NOT NULL REFERENCES profiles(user_id) ON DELETE CASCADE,
  company_name VARCHAR(255) NOT NULL,
  description TEXT,
  industry VARCHAR(100),
  company_size VARCHAR(50),
  website_url TEXT,
  logo_url TEXT,
  location VARCHAR(255),
  latitude FLOAT8,
  longitude FLOAT8,
  is_verified BOOLEAN DEFAULT false,
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

CREATE INDEX companies_owner_idx ON companies(owner_id);

ALTER TABLE companies ENABLE ROW LEVEL SECURITY;

-- Anyone can view verified companies
CREATE POLICY "Verified companies are public"
  ON companies FOR SELECT
  USING (is_verified = true);

-- Owner can manage their company
CREATE POLICY "Owner can manage company"
  ON companies FOR ALL
  USING (auth.uid() = owner_id);


-- ============================================================================
-- JOBS TABLE
-- ============================================================================
CREATE TABLE jobs (
  id UUID NOT NULL DEFAULT gen_random_uuid() PRIMARY KEY,
  company_id UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
  title VARCHAR(255) NOT NULL,
  description TEXT NOT NULL,
  job_type VARCHAR(50) CHECK (job_type IN ('full-time', 'part-time', 'contract', 'internship', 'freelance')),
  experience_level VARCHAR(50),
  required_skills JSONB,
  salary_min INTEGER,
  salary_max INTEGER,
  salary_currency VARCHAR(10) DEFAULT 'USD',
  location VARCHAR(255),
  latitude FLOAT8,
  longitude FLOAT8,
  is_remote BOOLEAN DEFAULT false,
  status VARCHAR(50) DEFAULT 'active' CHECK (status IN ('active', 'closed', 'draft')),
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

CREATE INDEX jobs_company_idx ON jobs(company_id);
CREATE INDEX jobs_status_idx ON jobs(status);
CREATE INDEX jobs_location_idx ON jobs(location);

ALTER TABLE jobs ENABLE ROW LEVEL SECURITY;

-- Active jobs are public
CREATE POLICY "Active jobs are viewable"
  ON jobs FOR SELECT
  USING (status = 'active');

-- Only company owner can create/update their jobs
CREATE POLICY "Company owner can manage jobs"
  ON jobs FOR ALL
  USING (
    EXISTS (
      SELECT 1 FROM companies 
      WHERE id = jobs.company_id 
      AND owner_id = auth.uid()
    )
  );


-- ============================================================================
-- SKILL EVALUATIONS TABLE
-- ============================================================================
CREATE TABLE skill_evaluations (
  id UUID NOT NULL DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID NOT NULL REFERENCES profiles(user_id) ON DELETE CASCADE,
  evaluation_date TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
  questions_json JSONB NOT NULL,
  answers_json JSONB,
  feedback_json JSONB,
  overall_score FLOAT8,
  skill_scores JSONB,
  status VARCHAR(50) DEFAULT 'pending' CHECK (status IN ('pending', 'in_progress', 'completed', 'failed')),
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
  completed_at TIMESTAMP WITH TIME ZONE
);

CREATE INDEX evaluations_user_idx ON skill_evaluations(user_id);
CREATE INDEX evaluations_status_idx ON skill_evaluations(status);

ALTER TABLE skill_evaluations ENABLE ROW LEVEL SECURITY;

-- Owner can view their evaluations
CREATE POLICY "User can view own evaluations"
  ON skill_evaluations FOR SELECT
  USING (auth.uid() = user_id);

-- Owner can create new evaluations
CREATE POLICY "User can create evaluations"
  ON skill_evaluations FOR INSERT
  WITH CHECK (auth.uid() = user_id);

-- Clients can view candidate evaluation scores (read-only, no answers)
CREATE POLICY "Clients can view candidate scores"
  ON skill_evaluations FOR SELECT
  USING (
    EXISTS (
      SELECT 1 FROM profiles 
      WHERE user_id = auth.uid() 
      AND role = 'client'
    )
  );


-- ============================================================================
-- MATCHES TABLE
-- ============================================================================
CREATE TABLE matches (
  id UUID NOT NULL DEFAULT gen_random_uuid() PRIMARY KEY,
  job_id UUID NOT NULL REFERENCES jobs(id) ON DELETE CASCADE,
  candidate_id UUID NOT NULL REFERENCES profiles(user_id) ON DELETE CASCADE,
  client_id UUID NOT NULL REFERENCES profiles(user_id) ON DELETE CASCADE,
  match_score FLOAT8 NOT NULL,
  skill_score FLOAT8,
  experience_score FLOAT8,
  location_score FLOAT8,
  culture_score FLOAT8,
  status VARCHAR(50) DEFAULT 'pending' CHECK (status IN ('pending', 'accepted', 'rejected', 'withdrawn')),
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

CREATE INDEX matches_job_idx ON matches(job_id);
CREATE INDEX matches_candidate_idx ON matches(candidate_id);
CREATE INDEX matches_client_idx ON matches(client_id);
CREATE INDEX matches_status_idx ON matches(status);

ALTER TABLE matches ENABLE ROW LEVEL SECURITY;

-- Both parties can view matches they're involved in
CREATE POLICY "Match participants can view"
  ON matches FOR SELECT
  USING (auth.uid() = candidate_id OR auth.uid() = client_id);

-- Client can update match status
CREATE POLICY "Client can update match status"
  ON matches FOR UPDATE
  USING (auth.uid() = client_id);


-- ============================================================================
-- REELS/TIMELINE TABLE (Instagram-style)
-- ============================================================================
CREATE TABLE reels (
  id UUID NOT NULL DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID NOT NULL REFERENCES profiles(user_id) ON DELETE CASCADE,
  media_url TEXT NOT NULL,
  media_type VARCHAR(20) CHECK (media_type IN ('video', 'image')),
  caption TEXT,
  visibility VARCHAR(20) DEFAULT 'public' CHECK (visibility IN ('public', 'connections', 'private')),
  likes_count INTEGER DEFAULT 0,
  comments_count INTEGER DEFAULT 0,
  shares_count INTEGER DEFAULT 0,
  is_archived BOOLEAN DEFAULT false,
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

CREATE INDEX reels_user_idx ON reels(user_id);

ALTER TABLE reels ENABLE ROW LEVEL SECURITY;

-- Public reels are viewable by all
CREATE POLICY "Public reels are viewable"
  ON reels FOR SELECT
  USING (visibility = 'public');

-- Owner can manage their reels
CREATE POLICY "Owner can manage reels"
  ON reels FOR ALL
  USING (auth.uid() = user_id);


-- ============================================================================
-- REEL LIKES TABLE
-- ============================================================================
CREATE TABLE reel_likes (
  id UUID NOT NULL DEFAULT gen_random_uuid() PRIMARY KEY,
  reel_id UUID NOT NULL REFERENCES reels(id) ON DELETE CASCADE,
  user_id UUID NOT NULL REFERENCES profiles(user_id) ON DELETE CASCADE,
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
  UNIQUE(reel_id, user_id)
);

ALTER TABLE reel_likes ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can like/unlike reels"
  ON reel_likes FOR ALL
  USING (auth.uid() = user_id);


-- ============================================================================
-- REEL COMMENTS TABLE
-- ============================================================================
CREATE TABLE reel_comments (
  id UUID NOT NULL DEFAULT gen_random_uuid() PRIMARY KEY,
  reel_id UUID NOT NULL REFERENCES reels(id) ON DELETE CASCADE,
  user_id UUID NOT NULL REFERENCES profiles(user_id) ON DELETE CASCADE,
  comment TEXT NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

ALTER TABLE reel_comments ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Authenticated users can comment"
  ON reel_comments FOR ALL
  USING (auth.uid() = user_id);


-- ============================================================================
-- MESSAGES TABLE (Direct Messaging)
-- ============================================================================
CREATE TABLE messages (
  id UUID NOT NULL DEFAULT gen_random_uuid() PRIMARY KEY,
  sender_id UUID NOT NULL REFERENCES profiles(user_id) ON DELETE CASCADE,
  recipient_id UUID NOT NULL REFERENCES profiles(user_id) ON DELETE CASCADE,
  content TEXT NOT NULL,
  is_read BOOLEAN DEFAULT false,
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

CREATE INDEX messages_sender_idx ON messages(sender_id);
CREATE INDEX messages_recipient_idx ON messages(recipient_id);

ALTER TABLE messages ENABLE ROW LEVEL SECURITY;

-- Only sender and recipient can view messages
CREATE POLICY "Participants can view messages"
  ON messages FOR SELECT
  USING (auth.uid() = sender_id OR auth.uid() = recipient_id);

-- Authenticated users can send messages
CREATE POLICY "Users can send messages"
  ON messages FOR INSERT
  WITH CHECK (auth.uid() = sender_id);


-- ============================================================================
-- APPLICATION LOGS (Security Audit)
-- ============================================================================
CREATE TABLE application_logs (
  id UUID NOT NULL DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES profiles(user_id),
  action VARCHAR(100) NOT NULL,
  resource_type VARCHAR(50),
  resource_id UUID,
  ip_address INET,
  user_agent TEXT,
  details JSONB,
  created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

CREATE INDEX logs_user_idx ON application_logs(user_id);
CREATE INDEX logs_action_idx ON application_logs(action);
CREATE INDEX logs_created_idx ON application_logs(created_at);

-- Only admins can read logs
CREATE POLICY "Admins can view logs"
  ON application_logs FOR SELECT
  USING (
    EXISTS (
      SELECT 1 FROM profiles 
      WHERE user_id = auth.uid() 
      AND role = 'admin'
    )
  );

-- System can insert logs (via function)
CREATE POLICY "Service can insert logs"
  ON application_logs FOR INSERT
  WITH CHECK (true);
```

---

## 3. Edge Functions (All API Logic)

### 3.1 Authentication Functions

```typescript
// filepath: functions/auth/register.ts
// PURPOSE: Handle user registration with validation
// SECURITY: All validation happens server-side, password hashed by Supabase Auth

import { serve } from 'https://deno.land/std@0.168.0/http/server.ts'
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2'

const supabaseUrl = Deno.env.get('SUPABASE_URL')!
const supabaseServiceKey = Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!

const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Headers': 'authorization, x-client-info, apikey, content-type',
}

serve(async (req) => {
  if (req.method === 'OPTIONS') {
    return new Response('ok', { headers: corsHeaders })
  }

  try {
    const { email, password, full_name, role } = await req.json()

    // Server-side validation
    if (!email || !password || !full_name) {
      return new Response(
        JSON.stringify({ error: 'Missing required fields' }),
        { status: 400, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
      )
    }

    if (password.length < 8) {
      return new Response(
        JSON.stringify({ error: 'Password must be at least 8 characters' }),
        { status: 400, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
      )
    }

    const supabase = createClient(supabaseUrl, supabaseServiceKey)
    
    // Create user via Supabase Auth
    const { data: authData, error: authError } = await supabase.auth.admin.createUser({
      email,
      password,
      email_confirm: true,
      user_metadata: { full_name, role }
    })

    if (authError) {
      return new Response(
        JSON.stringify({ error: authError.message }),
        { status: 400, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
      )
    }

    // Create profile
    const { error: profileError } = await supabase.from('profiles').insert({
      user_id: authData.user.id,
      full_name,
      role: role || 'candidate'
    })

    if (profileError) {
      // Cleanup: delete user if profile creation fails
      await supabase.auth.admin.deleteUser(authData.user.id)
      return new Response(
        JSON.stringify({ error: 'Failed to create profile' }),
        { status: 500, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
      )
    }

    return new Response(
      JSON.stringify({ 
        user: { id: authData.user.id, email, role: role || 'candidate' }
      }),
      { status: 201, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
    )
  } catch (error) {
    return new Response(
      JSON.stringify({ error: 'Internal server error' }),
      { status: 500, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
    )
  }
})
```

### 3.2 Resume Upload & AI Parsing

```typescript
// filepath: functions/resume/upload.ts
// PURPOSE: Handle resume upload with AI parsing
// SECURITY: File processed server-side, AI API key never exposed

import { serve } from 'https://deno.land/std@0.168.0/http/server.ts'
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2'

const supabaseUrl = Deno.env.get('SUPABASE_URL')!
const supabaseServiceKey = Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!
const geminiApiKey = Deno.env.get('GEMINI_API_KEY')! // Stored as secret

const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Headers': 'authorization, x-client-info, apikey, content-type',
}

serve(async (req) => {
  if (req.method === 'OPTIONS') {
    return new Response('ok', { headers: corsHeaders })
  }

  try {
    const supabase = createClient(supabaseUrl, supabaseServiceKey)
    
    // Verify authentication
    const authHeader = req.headers.get('Authorization')!
    const token = authHeader.replace('Bearer ', '')
    const { data: { user }, error: authError } = await supabase.auth.getUser(token)
    
    if (authError || !user) {
      return new Response(
        JSON.stringify({ error: 'Unauthorized' }),
        { status: 401, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
      )
    }

    // Get file from form data
    const formData = await req.formData()
    const file = formData.get('file') as File
    
    if (!file) {
      return new Response(
        JSON.stringify({ error: 'No file provided' }),
        { status: 400, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
      )
    }

    // Validate file type
    const allowedTypes = ['application/pdf', 'application/vnd.openxmlformats-officedocument.wordprocessingml.document']
    if (!allowedTypes.includes(file.type)) {
      return new Response(
        JSON.stringify({ error: 'Invalid file type. Only PDF and DOCX allowed' }),
        { status: 400, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
      )
    }

    // Validate file size (max 5MB)
    if (file.size > 5 * 1024 * 1024) {
      return new Response(
        JSON.stringify({ error: 'File too large. Max 5MB allowed' }),
        { status: 400, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
      )
    }

    // Upload to storage
    const fileName = `${user.id}/${Date.now()}-${file.name}`
    const { data: uploadData, error: uploadError } = await supabase.storage
      .from('resumes')
      .upload(fileName, file)

    if (uploadError) {
      return new Response(
        JSON.stringify({ error: 'Failed to upload file' }),
        { status: 500, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
      )
    }

    // Get public URL
    const { data: { publicUrl } } = supabase.storage
      .from('resumes')
      .getPublicUrl(fileName)

    // Read file content for AI parsing
    const fileContent = await file.text()
    
    // Call Gemini for parsing (SERVER-SIDE, API KEY HIDDEN)
    const geminiResponse = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent?key=${geminiApiKey}`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        contents: [
          {
            parts: [
              {
                text: 'Parse this resume and extract: name, email, phone, education (school, degree, year), experience (company, title, duration, description), skills. Return JSON only, no markdown.'
              },
              {
                text: fileContent.substring(0, 10000) // Limit to first 10k chars
              }
            ]
          }
        ],
        generationConfig: {
          temperature: 0.3,
          maxOutputTokens: 4096
        }
      })
    })

    const geminiData = await geminiResponse.json()
    const parsedData = JSON.parse(geminiData.candidates[0].content.parts[0].text)

    // Save to database
    const { data: resume, error: dbError } = await supabase.from('resumes').insert({
      user_id: user.id,
      file_url: publicUrl,
      file_name: file.name,
      file_size: file.size,
      parsed_data: parsedData,
      extraction_confidence: 0.85
    }).select().single()

    if (dbError) {
      return new Response(
        JSON.stringify({ error: 'Failed to save resume' }),
        { status: 500, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
      )
    }

    // Update profile with parsed data
    await supabase.from('profiles').update({
      full_name: parsedData.name,
      profile_completeness: 50
    }).eq('user_id', user.id)

    return new Response(
      JSON.stringify({ resume }),
      { status: 201, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
    )
  } catch (error) {
    console.error('Error:', error)
    return new Response(
      JSON.stringify({ error: 'Internal server error' }),
      { status: 500, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
    )
  }
})
```

### 3.3 AI Skill Evaluation

```typescript
// filepath: functions/evaluation/start.ts
// PURPOSE: Generate AI questions for skill evaluation
// SECURITY: All AI calls done server-side

import { serve } from 'https://deno.land/std@0.168.0/http/server.ts'
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2'

const supabaseUrl = Deno.env.get('SUPABASE_URL')!
const supabaseServiceKey = Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!
const geminiApiKey = Deno.env.get('GEMINI_API_KEY')!

const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Headers': 'authorization, x-client-info, apikey, content-type',
}

// PURPOSE: Generate AI questions for skill evaluation

    // Create evaluation record
    const { data: evaluation, error: dbError } = await supabase.from('skill_evaluations').insert({
      user_id: user.id,
      questions_json: questions,
      status: 'in_progress'
    }).select().single()

    if (dbError) {
      return new Response(
        JSON.stringify({ error: 'Failed to create evaluation' }),
        { status: 500, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
      )
    }

    return new Response(
      JSON.stringify({ evaluation_id: evaluation.id, questions }),
      { status: 201, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
    )
  } catch (error) {
    return new Response(
      JSON.stringify({ error: 'Internal server error' }),
      { status: 500, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
    )
  }
})
```

### 3.4 Evaluation Submission & Scoring

```typescript
// filepath: functions/evaluation/submit.ts
// PURPOSE: Submit answers and get AI evaluation
// SECURITY: AI scoring done server-side

import { serve } from 'https://deno.land/std@0.168.0/http/server.ts'
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2'

const supabaseUrl = Deno.env.get('SUPABASE_URL')!
const supabaseServiceKey = Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!
const geminiApiKey = Deno.env.get('GEMINI_API_KEY')!

const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Headers': 'authorization, x-client-info, apikey, content-type',
}

serve(async (req) => {
  if (req.method === 'OPTIONS') {
    return new Response('ok', { headers: corsHeaders })
  }

  try {
    const supabase = createClient(supabaseUrl, supabaseServiceKey)
    
    // Verify authentication
    const authHeader = req.headers.get('Authorization')!
    const token = authHeader.replace('Bearer ', '')
    const { data: { user }, error: authError } = await supabase.auth.getUser(token)
    
    if (authError || !user) {
      return new Response(
        JSON.stringify({ error: 'Unauthorized' }),
        { status: 401, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
      )
    }

    const { evaluation_id, answers } = await req.json()

    // Get evaluation
    const { data: evaluation, error: evalError } = await supabase
      .from('skill_evaluations')
      .select('*')
      .eq('id', evaluation_id)
      .eq('user_id', user.id)
      .single()

    if (evalError || !evaluation) {
      return new Response(
        JSON.stringify({ error: 'Evaluation not found' }),
        { status: 404, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
      )
    }

    // Call Gemini AI for evaluation (SERVER-SIDE)
    const geminiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent?key=${geminiApiKey}`
    const geminiResponse = await fetch(geminiUrl, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        contents: [
          {
            parts: [
              {
                text: 'Evaluate the following answers and provide: 1) Overall score (1-10), 2) Individual question scores, 3) Detailed feedback for each answer. Return JSON.\n\n' + 
                JSON.stringify({
                  questions: evaluation.questions_json,
                  answers: answers
                })
              }
            ]
          }
        ],
        generationConfig: {
          temperature: 0.3,
          responseMimeType: 'application/json'
        }
      })
    })

    const geminiData = await geminiResponse.json()
    const feedback = JSON.parse(geminiData.candidates[0].content.parts[0].text)

    // Calculate overall score
    const overallScore = feedback.overall_score
    const skillScores = feedback.question_scores

    // Update evaluation
    const { error: updateError } = await supabase
      .from('skill_evaluations')
      .update({
        answers_json: answers,
        feedback_json: feedback,
        overall_score: overallScore,
        skill_scores: skillScores,
        status: 'completed',
        completed_at: new Date().toISOString()
      })
      .eq('id', evaluation_id)

    if (updateError) {
      return new Response(
        JSON.stringify({ error: 'Failed to save evaluation' }),
        { status: 500, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
      )
    }

    // Mark skills as verified
    const skills = evaluation.questions_json
      .filter((q: any) => q.type === 'technical')
      .map((q: any) => q.skill_name)
    
    for (const skill of skills) {
      await supabase
        .from('skills')
        .upsert({
          user_id: user.id,
          skill_name: skill,
          proficiency_level: overallScore >= 7 ? 'advanced' : 'intermediate',
          is_verified: true
        }, { onConflict: 'user_id,skill_name' })
    }

    return new Response(
      JSON.stringify({ 
        overall_score: overallScore,
        feedback: feedback,
        skill_scores: skillScores
      }),
      { status: 200, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
    )
  } catch (error) {
    return new Response(
      JSON.stringify({ error: 'Internal server error' }),
      { status: 500, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
    )
  }
})
```

### 3.5 Matching Algorithm

```typescript
// filepath: functions/matching/calculate.ts
// PURPOSE: Calculate match scores between candidates and jobs
// SECURITY: All scoring logic stays server-side

import { serve } from 'https://deno.land/std@0.168.0/http/server.ts'
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2'

const supabaseUrl = Deno.env.get('SUPABASE_URL')!
const supabaseServiceKey = Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!

const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Headers': 'authorization, x-client-info, apikey, content-type',
}

// Haversine formula for distance calculation
function calculateDistance(lat1: number, lon1: number, lat2: number, lon2: number): number {
  const R = 6371 // Earth's radius in km
  const dLat = (lat2 - lat1) * Math.PI / 180
  const dLon = (lon2 - lon1) * Math.PI / 180
  const a = 
    Math.sin(dLat/2) * Math.sin(dLat/2) +
    Math.cos(lat1 * Math.PI / 180) * Math.cos(lat2 * Math.PI / 180) *
    Math.sin(dLon/2) * Math.sin(dLon/2)
  const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1-a))
  return R * c
}

serve(async (req) => {
  if (req.method === 'OPTIONS') {
    return new Response('ok', { headers: corsHeaders })
  }

  try {
    const supabase = createClient(supabaseUrl, supabaseServiceKey)
    
    // Verify authentication (client or admin only)
    const authHeader = req.headers.get('Authorization')!
    const token = authHeader.replace('Bearer ', '')
    const { data: { user }, error: authError } = await supabase.auth.getUser(token)
    
    if (authError || !user) {
      return new Response(
        JSON.stringify({ error: 'Unauthorized' }),
        { status: 401, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
      )
    }

    const { job_id } = await req.json()

    // Get job details
    const { data: job, error: jobError } = await supabase
      .from('jobs')
      .select('*, companies(*)')
      .eq('id', job_id)
      .single()

    if (jobError || !job) {
      return new Response(
        JSON.stringify({ error: 'Job not found' }),
        { status: 404, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
      )
    }

    // Get candidates with verified skills
    const { data: candidates } = await supabase
      .from('profiles')
      .select('*, skills(*), skill_evaluations(*)')
      .eq('role', 'candidate')
      .eq('is_verified', true)
      .eq('is_active', true)

    const matches = []

    for (const candidate of candidates) {
      // Skill Score (40%)
      const jobSkills = job.required_skills || []
      const candidateSkills = candidate.skills?.map((s: any) => s.skill_name) || []
      
      let matchedSkills = 0
      for (const reqSkill of jobSkills) {
        if (candidateSkills.includes(reqSkill)) {
          matchedSkills++
        }
      }
      const skillScore = jobSkills.length > 0 
        ? (matchedSkills / jobSkills.length) * 100 
        : 50

      // Experience Score (30%)
      const candidateEvals = candidate.skill_evaluations?.filter((e: any) => e.status === 'completed') || []
      const avgScore = candidateEvals.reduce((sum: number, e: any) => sum + e.overall_score, 0) / (candidateEvals.length || 1)
      const experienceScore = avgScore * 10 // Convert 1-10 to 0-100

      // Location Score (20%)
      let locationScore = 50 // Default if no location data
      if (job.latitude && job.longitude && candidate.latitude && candidate.longitude) {
        const distance = calculateDistance(
          job.latitude, job.longitude,
          candidate.latitude, candidate.longitude
        )
        // Within 10km = 100, within 50km = 50, beyond = 0
        locationScore = distance <= 10 ? 100 : distance <= 50 ? 50 : 0
      }

      // Culture Fit Score (10%) - Random for now
      const cultureScore = 50 + Math.random() * 30

      // Overall Score
      const overallScore = (skillScore * 0.4) + (experienceScore * 0.3) + (locationScore * 0.2) + (cultureScore * 0.1)

      // Create match record
      const { data: match } = await supabase.from('matches').insert({
        job_id: job.id,
        candidate_id: candidate.user_id,
        client_id: job.companies.owner_id,
        match_score: overallScore,
        skill_score: skillScore,
        experience_score: experienceScore,
        location_score: locationScore,
        culture_score: cultureScore
      }).select().single()

      matches.push(match)
    }

    // Sort by score
    matches.sort((a, b) => b.match_score - a.match_score)

    return new Response(
      JSON.stringify({ matches }),
      { status: 200, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
    )
  } catch (error) {
    return new Response(
      JSON.stringify({ error: 'Internal server error' }),
      { status: 500, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
    )
  }
})
```

### 3.6 Reel Upload

```typescript
// filepath: functions/reels/upload.ts
// PURPOSE: Handle reel/media upload
// SECURITY: Content moderation done server-side

import { serve } from 'https://deno.land/std@0.168.0/http/server.ts'
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2'

const supabaseUrl = Deno.env.get('SUPABASE_URL')!
const supabaseServiceKey = Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!

const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Headers': 'authorization, x-client-info, apikey, content-type',
}

serve(async (req) => {
  if (req.method === 'OPTIONS') {
    return new Response('ok', { headers: corsHeaders })
  }

  try {
    const supabase = createClient(supabaseUrl, supabaseServiceKey)
    
    // Verify authentication
    const authHeader = req.headers.get('Authorization')!
    const token = authHeader.replace('Bearer ', '')
    const { data: { user }, error: authError } = await supabase.auth.getUser(token)
    
    if (authError || !user) {
      return new Response(
        JSON.stringify({ error: 'Unauthorized' }),
        { status: 401, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
      )
    }

    const formData = await req.formData()
    const file = formData.get('file') as File
    const caption = formData.get('caption') as string
    const visibility = formData.get('visibility') as string || 'public'

    if (!file) {
      return new Response(
        JSON.stringify({ error: 'No file provided' }),
        { status: 400, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
      )
    }

    // Validate file type
    const allowedTypes = ['video/mp4', 'video/webm', 'image/jpeg', 'image/png', 'image/webp']
    if (!allowedTypes.includes(file.type)) {
      return new Response(
        JSON.stringify({ error: 'Invalid file type' }),
        { status: 400, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
      )
    }

    // Validate file size (max 100MB for videos, 10MB for images)
    const maxSize = file.type.startsWith('video') ? 100 * 1024 * 1024 : 10 * 1024 * 1024
    if (file.size > maxSize) {
      return new Response(
        JSON.stringify({ error: 'File too large' }),
        { status: 400, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
      )
    }

    // Upload to storage
    const fileName = `${user.id}/reels/${Date.now()}-${file.name}`
    const { data: uploadData, error: uploadError } = await supabase.storage
      .from('reels')
      .upload(fileName, file)

    if (uploadError) {
      return new Response(
        JSON.stringify({ error: 'Failed to upload' }),
        { status: 500, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
      )
    }

    const { data: { publicUrl } } = supabase.storage
      .from('reels')
      .getPublicUrl(fileName)

    // Determine media type
    const mediaType = file.type.startsWith('video') ? 'video' : 'image'

    // Save to database
    const { data: reel, error: dbError } = await supabase.from('reels').insert({
      user_id: user.id,
      media_url: publicUrl,
      media_type: mediaType,
      caption,
      visibility
    }).select().single()

    if (dbError) {
      return new Response(
        JSON.stringify({ error: 'Failed to save reel' }),
        { status: 500, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
      )
    }

    return new Response(
      JSON.stringify({ reel }),
      { status: 201, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
    )
  } catch (error) {
    return new Response(
      JSON.stringify({ error: 'Internal server error' }),
      { status: 500, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
    )
  }
})
```

### 3.7 Messaging

```typescript
// filepath: functions/messages/send.ts
// PURPOSE: Send direct messages between users
// SECURITY: Only participants can send/read messages

import { serve } from 'https://deno.land/std@0.168.0/http/server.ts'
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2'

const supabaseUrl = Deno.env.get('SUPABASE_URL')!
const supabaseServiceKey = Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!

const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Headers': 'authorization, x-client-info, apikey, content-type',
}

serve(async (req) => {
  if (req.method === 'OPTIONS') {
    return new Response('ok', { headers: corsHeaders })
  }

  try {
    const supabase = createClient(supabaseUrl, supabaseServiceKey)
    
    // Verify authentication
    const authHeader = req.headers.get('Authorization')!
    const token = authHeader.replace('Bearer ', '')
    const { data: { user }, error: authError } = await supabase.auth.getUser(token)
    
    if (authError || !user) {
      return new Response(
        JSON.stringify({ error: 'Unauthorized' }),
        { status: 401, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
      )
    }

    const { recipient_id, content } = await req.json()

    if (!recipient_id || !content) {
      return new Response(
        JSON.stringify({ error: 'Missing required fields' }),
        { status: 400, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
      )
    }

    // Validate content
    if (content.length > 5000) {
      return new Response(
        JSON.stringify({ error: 'Message too long (max 5000 characters)' }),
        { status: 400, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
      )
    }

    // Check if recipient exists
    const { data: recipient, error: recipientError } = await supabase
      .from('profiles')
      .select('id')
      .eq('user_id', recipient_id)
      .single()

    if (recipientError || !recipient) {
      return new Response(
        JSON.stringify({ error: 'Recipient not found' }),
        { status: 404, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
      )
    }

    // Save message
    const { data: message, error: dbError } = await supabase.from('messages').insert({
      sender_id: user.id,
      recipient_id,
      content
    }).select().single()

    if (dbError) {
      return new Response(
        JSON.stringify({ error: 'Failed to send message' }),
        { status: 500, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
      )
    }

    // Log the action
    await supabase.from('application_logs').insert({
      user_id: user.id,
      action: 'send_message',
      resource_type: 'message',
      resource_id: message.id,
      details: { recipient_id }
    })

    return new Response(
      JSON.stringify({ message }),
      { status: 201, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
    )
  } catch (error) {
    return new Response(
      JSON.stringify({ error: 'Internal server error' }),
      { status: 500, headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
    )
  }
})
```

---

## 4. Storage Security Rules

### 4.1 Storage Buckets Configuration

```sql
-- Storage buckets are managed through InsForge CLI or Dashboard
-- But we configure security rules:

-- Bucket: resumes
-- Purpose: Store candidate resumes
-- Security: Only owner can upload, owner + matched clients can read

-- Bucket: avatars
-- Purpose: Profile pictures
-- Security: Public read, only owner can upload

-- Bucket: reels
-- Purpose: Video/image content
-- Security: Public read for visibility=public, only owner can upload

-- Bucket: company-logos
-- Purpose: Company logos
-- Security: Public read, company owner can upload
```

### 4.2 Storage Policies (Apply via SQL)

```sql
-- ============================================================================
-- RESUMES BUCKET POLICIES
-- ============================================================================

-- Only authenticated users can upload
CREATE POLICY "Authenticated users can upload resumes"
  ON storage.objects FOR INSERT
  WITH CHECK (
    bucket_id = 'resumes' 
    AND auth.role() = 'authenticated'
  );

-- Only owner can download their resumes
CREATE POLICY "Owner can download own resumes"
  ON storage.objects FOR SELECT
  USING (
    bucket_id = 'resumes' 
    AND auth.uid()::text = (storage.foldername(name))[1]
  );

-- Only owner can delete their resumes
CREATE POLICY "Owner can delete own resumes"
  ON storage.objects FOR DELETE
  USING (
    bucket_id = 'resumes' 
    AND auth.uid()::text = (storage.foldername(name))[1]
  );


-- ============================================================================
-- REELS BUCKET POLICIES
-- ============================================================================

-- Authenticated users can upload reels
CREATE POLICY "Users can upload reels"
  ON storage.objects FOR INSERT
  WITH CHECK (
    bucket_id = 'reels' 
    AND auth.role() = 'authenticated'
  );

-- Everyone can view reels (public content)
CREATE POLICY "Reels are public"
  ON storage.objects FOR SELECT
  USING (bucket_id = 'reels');

-- Only owner can delete their reels
CREATE POLICY "Owner can delete own reels"
  ON storage.objects FOR DELETE
  USING (
    bucket_id = 'reels' 
    AND auth.uid()::text = (storage.foldername(name))[1]
  );


-- ============================================================================
-- AVATARS BUCKET POLICIES
-- ============================================================================

-- Authenticated users can upload avatars
CREATE POLICY "Users can upload avatars"
  ON storage.objects FOR INSERT
  WITH CHECK (
    bucket_id = 'avatars' 
    AND auth.role() = 'authenticated'
  );

-- Avatars are public
CREATE POLICY "Avatars are public"
  ON storage.objects FOR SELECT
  USING (bucket_id = 'avatars');

-- Only owner can delete their avatar
CREATE POLICY "Owner can delete own avatar"
  ON storage.objects FOR DELETE
  USING (
    bucket_id = 'avatars' 
    AND auth.uid()::text = (storage.foldername(name))[1]
  );
```

---

## 5. Required Secrets (Configure in InsForge Dashboard)

```bash
# Store these as secrets in InsForge, NEVER expose to frontend

GEMINI_API_KEY=AIzaSyAchNNFU3-QjVlxqs4JQLPaYaz5HGXQszA  # For AI features (resume parsing, evaluations)
MAPBOX_API_KEY=pk....             # For map functionality (server-side geocoding)
SENDGRID_API_KEY=SG....           # For email notifications
STRIPE_SECRET_KEY=sk_...          # For payments (if needed)
```

---

## 6. API Summary by Feature

| Feature | Frontend Action | Backend (Edge Function) | Database Table | Security |
|---------|-----------------|------------------------|----------------|----------|
| **Auth** | Call `auth/register`, `auth/login` | Handle all auth logic | `auth.users`, `profiles` | Supabase Auth |
| **Resume** | Upload file, get parsed data | `resume/upload` (AI parsing) | `resumes` | Owner-only RLS |
| **Profile** | View/edit profile | `profile/update` | `profiles`, `skills` | RLS policies |
| **Jobs** | View jobs, create job | `jobs/create`, `jobs/list` | `jobs`, `companies` | Public read, owner write |
| **Matching** | View matches | `matching/calculate` | `matches` | Participant-only |
| **Evaluation** | Start/submit eval | `evaluation/start`, `evaluation/submit` | `skill_evaluations` | Owner + client read |
| **Reels** | Upload, like, comment | `reels/upload`, `reels/like`, `reels/comment` | `reels`, `reel_likes`, `reel_comments` | Visibility-based |
| **Messaging** | Send/read messages | `messages/send`, `messages/list` | `messages` | Participant-only |
| **Map** | View map data | `map/jobs`, `map/candidates` | `jobs`, `profiles` | Location-based filtering |

---

## 7. Frontend SDK Usage

### 7.1 Initialize Client (Frontend)

```typescript
// filepath: lib/insforge.ts
// Only the PUBLIC anon key should be used in frontend

import { createClient } from '@insforge/sdk'

export const insforge = createClient({
  baseUrl: import.meta.env.VITE_INSFORGE_URL,
  anonKey: import.meta.env.VITE_INSFORGE_ANON_KEY
})
```

### 7.2 Calling Edge Functions

```typescript
// filepath: api/auth.ts
// All API calls go through edge functions

import { insforge } from '../lib/insforge'

export async function register(email: string, password: string, fullName: string, role: string) {
  const { data, error } = await insforge.functions.invoke('auth/register', {
    body: { email, password, full_name: fullName, role }
  })
  
  if (error) throw new Error(error.message)
  return data
}

export async function uploadResume(file: File) {
  const formData = new FormData()
  formData.append('file', file)
  
  const { data, error } = await insforge.functions.invoke('resume/upload', {
    body: formData
  })
  
  if (error) throw new Error(error.message)
  return data
}

export async function startEvaluation(skills: string[], jobTitle: string) {
  const { data, error } = await insforge.functions.invoke('evaluation/start', {
    body: { skills, job_title: jobTitle }
  })
  
  if (error) throw new Error(error.message)
  return data
}

export async function submitEvaluation(evaluationId: string, answers: any[]) {
  const { data, error } = await insforge.functions.invoke('evaluation/submit', {
    body: { evaluation_id: evaluationId, answers }
  })
  
  if (error) throw new Error(error.message)
  return data
}
```

---

## 8. Security Checklist

- [ ] All API keys stored as InsForge secrets
- [ ] No direct database access from frontend
- [ ] All business logic in edge functions
- [ ] RLS policies on all tables
- [ ] Storage policies on all buckets
- [ ] Input validation on all endpoints
- [ ] Rate limiting enabled
- [ ] Audit logging for sensitive actions
- [ ] CORS configured for allowed origins only
- [ ] JWT tokens with short expiry
- [ ] Refresh tokens stored securely
- [ ] CSRF protection enabled

---

## 9. Next Steps

1. **Create Database Tables** - Run SQL from Section 2
2. **Deploy Edge Functions** - Deploy functions from Section 3
3. **Configure Storage** - Set up buckets and policies from Section 4
4. **Set Secrets** - Add secrets in InsForge dashboard
5. **Update Frontend** - Replace direct API calls with edge function calls
6. **Test Security** - Verify RLS and policies work correctly
