# Security Guidelines & Best Practices

## 1. Authentication Security

### 1.1 Supabase Auth Configuration

```typescript
// lib/auth.ts
import { createClient } from '@supabase/supabase-js'

const supabaseUrl = import.meta.env.VITE_SUPABASE_URL
const supabaseAnonKey = import.meta.env.VITE_SUPABASE_ANON_KEY

export const supabase = createClient(supabaseUrl, supabaseAnonKey, {
  auth: {
    autoRefreshToken: true,
    persistSession: true,
    detectSessionInUrl: true,
    storageKey: 'genzhire-auth',
    storage: {
      getItem: (key) => {
        const value = window.localStorage.getItem(key)
        return value ? JSON.parse(value) : null
      },
      setItem: (key, value) => {
        window.localStorage.setItem(key, JSON.stringify(value))
      },
      removeItem: (key) => {
        window.localStorage.removeItem(key)
      }
    }
  }
})
```

### 1.2 Token Management

```typescript
// Never expose service role key in frontend!
// Use edge functions for privileged operations

// Access token: 1 hour expiry (configured in Supabase dashboard)
// Refresh token: 30 days expiry

// Validate session before API calls
async function requireAuth() {
  const { data: { session }, error } = await supabase.auth.getSession()
  
  if (error || !session) {
    throw new AuthError('Not authenticated')
  }
  
  return session
}
```

---

## 2. Row Level Security (RLS) Policies

### 2.1 Profiles Table

```sql
-- Enable RLS
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;

-- Users can read their own profile
CREATE POLICY "Users can view own profile"
  ON profiles FOR SELECT
  USING (auth.uid() = id);

-- Users can update their own profile
CREATE POLICY "Users can update own profile"
  ON profiles FOR UPDATE
  USING (auth.uid() = id);

-- Anyone can view public profile fields
CREATE POLICY "Public profiles are viewable by everyone"
  ON profiles FOR SELECT
  USING (
    (is_public = true) 
    OR (auth.uid() = id)
  );
```

### 2.2 Skill Evaluations Table

```sql
ALTER TABLE skill_evaluations ENABLE ROW LEVEL SECURITY;

-- Candidates can view their own evaluations
CREATE POLICY "Candidates view own evaluations"
  ON skill_evaluations FOR SELECT
  USING (auth.uid() = user_id);

-- Candidates can create evaluations
CREATE POLICY "Candidates create evaluations"
  ON skill_evaluations FOR INSERT
  WITH CHECK (auth.uid() = user_id);

-- Clients can view candidate evaluations (for matched jobs)
CREATE POLICY "Clients view candidate evaluations"
  ON skill_evaluations FOR SELECT
  USING (
    EXISTS (
      SELECT 1 FROM matches
      WHERE matches.candidate_id = skill_evaluations.user_id
      AND matches.client_id = auth.uid()
      AND matches.status = 'accepted'
    )
  );
```

### 2.3 Jobs Table

```sql
ALTER TABLE jobs ENABLE ROW LEVEL SECURITY;

-- All users can view active jobs
CREATE POLICY "Active jobs are public"
  ON jobs FOR SELECT
  USING (status = 'active');

-- Clients can manage their own job postings
CREATE POLICY "Clients manage own jobs"
  ON jobs FOR ALL
  USING (
    auth.uid() IN (
      SELECT user_id FROM companies WHERE id = company_id
    )
  );
```

---

## 3. Input Validation

### 3.1 Zod Schemas

```typescript
// schemas/profile.ts
import { z } from 'zod'

export const profileSchema = z.object({
  full_name: z
    .string()
    .min(2, 'Name must be at least 2 characters')
    .max(100, 'Name must be less than 100 characters')
    .regex(/^[a-zA-Z\s]+$/, 'Name can only contain letters'),
  
  email: z
    .string()
    .email('Invalid email address'),
  
  phone: z
    .string()
    .regex(/^\+?[\d\s-()]+$/, 'Invalid phone number')
    .optional()
    .or(z.literal('')),
  
  bio: z
    .string()
    .max(1000, 'Bio must be less than 1000 characters')
    .optional(),
  
  skills: z.array(z.object({
    name: z.string().min(1).max(50),
    level: z.enum(['beginner', 'intermediate', 'advanced', 'expert'])
  })).max(50)
})

export type ProfileInput = z.infer<typeof profileSchema>
```

### 3.2 Resume Upload Validation

```typescript
// schemas/resume.ts
import { z } from 'zod'

const MAX_FILE_SIZE = 5 * 1024 * 1024 // 5MB
const ALLOWED_FILE_TYPES = [
  'application/pdf',
  'application/vnd.openxmlformats-officedocument.wordprocessingml.document'
]

export const resumeUploadSchema = z.object({
  file: z
    .any()
    .refine((file) => file?.size <= MAX_FILE_SIZE, 'File must be less than 5MB')
    .refine(
      (file) => ALLOWED_FILE_TYPES.includes(file?.type),
      'Only PDF and DOCX files are allowed'
    )
})
```

### 3.3 Skill Evaluation Schema

```typescript
// schemas/evaluation.ts
import { z } from 'zod'

export const evaluationAnswerSchema = z.object({
  questionId: z.string().uuid(),
  answer: z
    .string()
    .min(10, 'Answer must be at least 10 characters')
    .max(2000, 'Answer must be less than 2000 characters')
})

export const evaluationSubmitSchema = z.object({
  evaluationType: z.enum(['technical', 'soft-skills', 'mixed']),
  answers: z.array(evaluationAnswerSchema).length(20, 'All 20 questions must be answered')
})

export type EvaluationSubmit = z.infer<typeof evaluationSubmitSchema>
```

---

## 4. API Route Security

### 4.1 Server-Side Validation

```typescript
// app/api/evaluation/submit/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { createClient } from '@supabase/ssr'
import { evaluationSubmitSchema } from '@/schemas/evaluation'

export async function POST(request: NextRequest) {
  try {
    // 1. Authenticate
    const supabase = createClient(
      process.env.NEXT_PUBLIC_SUPABASE_URL!,
      process.env.SUPABASE_SERVICE_ROLE_KEY!
    )
    
    const { data: { user }, error: authError } = await supabase.auth.getUser()
    
    if (authError || !user) {
      return NextResponse.json(
        { error: 'Unauthorized' },
        { status: 401 }
      )
    }

    // 2. Parse & Validate Body
    const body = await request.json()
    const validation = evaluationSubmitSchema.safeParse(body)
    
    if (!validation.success) {
      return NextResponse.json(
        { error: 'Validation failed', details: validation.error.flatten() },
        { status: 400 }
      )
    }

    // 3. Process evaluation (call Gemini)
    const result = await processEvaluation(validation.data, user.id)
    
    return NextResponse.json(result)
    
  } catch (error) {
    console.error('Evaluation error:', error)
    return NextResponse.json(
      { error: 'Internal server error' },
      { status: 500 }
    )
  }
}
```

### 4.2 Rate Limiting

```typescript
// Rate limiting can be implemented via Edge Functions
// or external service like Upstash Redis

// Example Edge Function rate limiting
const RATE_LIMIT_WINDOW = 60 // seconds
const RATE_LIMIT_MAX = 10    // requests

async function checkRateLimit(userId: string): Promise<boolean> {
  const supabase = createClient(process.env.SUPABASE_URL!, process.env.SUPABASE_SERVICE_KEY!)
  
  const { data } = await supabase
    .from('rate_limits')
    .select('count')
    .eq('user_id', userId)
    .gte('created_at', new Date(Date.now() - RATE_LIMIT_WINDOW * 1000))
    .single()
  
  return (data?.count || 0) < RATE_LIMIT_MAX
}
```

---

## 5. Data Sanitization

### 5.1 XSS Prevention

```typescript
// React escapes by default, but be careful with:
// - dangerouslySetInnerHTML
// - innerHTML assignment
// - URL parameters

// Always sanitize user content
import DOMPurify from 'isomorphic-dompurify'

function sanitizeUserInput(input: string): string {
  return DOMPurify.sanitize(input, {
    ALLOWED_TAGS: ['b', 'i', 'em', 'strong', 'p', 'br', 'ul', 'ol', 'li'],
    ALLOWED_ATTR: []
  })
}

// For URLs, validate protocol
function validateUrl(url: string): boolean {
  try {
    const parsed = new URL(url)
    return ['http:', 'https:'].includes(parsed.protocol)
  } catch {
    return false
  }
}
```

### 5.2 SQL Injection Prevention

```typescript
// Always use parameterized queries via Supabase/Kysely

// ❌ NEVER do this (SQL injection risk!)
const query = `SELECT * FROM users WHERE id = '${userInput}'`

// ✅ Use parameterized queries
const { data } = await supabase
  .from('users')
  .select('*')
  .eq('id', userInput)  // Properly escaped

// With Kysely
const user = await db
  .selectFrom('users')
  .where('id', '=', userInput)
  .executeTakeFirst()
```

---

## 6. File Upload Security

### 6.1 Storage Bucket Policies

```sql
-- Create storage bucket
INSERT INTO storage.buckets (id, name, public, file_size_limit, allowed_mime_types)
VALUES ('resumes', 'resumes', false, 5242880, ARRAY['application/pdf', 'application/vnd.openxmlformats-officedocument.wordprocessingml.document']);

-- Only authenticated users can upload
CREATE POLICY "Authenticated users can upload resumes"
  ON storage.objects FOR INSERT
  WITH CHECK (
    bucket_id = 'resumes'
    AND auth.role() = 'authenticated'
  );

-- Users can only access their own files
CREATE POLICY "Users access own resumes"
  ON storage.objects FOR SELECT
  USING (
    bucket_id = 'resumes'
    AND auth.uid()::text = (storage.foldername(name))[1]
  );
```

### 6.2 Signed URLs

```typescript
// Generate signed URL for downloading (expires in 60 seconds)
async function getSignedDownloadUrl(filePath: string): Promise<string> {
  const { data, error } = await supabase
    .storage
    .from('resumes')
    .createSignedUrl(filePath, 60)
  
  if (error) throw error
  return data.signedUrl
}

// Generate signed URL for uploading
async function getSignedUploadUrl(fileName: string): Promise<{ url: string; path: string }> {
  const filePath = `${userId}/${crypto.randomUUID()}-${fileName}`
  
  const { data, error } = await supabase
    .storage
    .from('resumes')
    .createSignedUploadUrl(filePath)
  
  if (error) throw error
  return { url: data.signedUrl, path: filePath }
}
```

---

## 7. Environment Security

### 7.1 Required Environment Variables

```env
# Frontend (VITE_* = public)
VITE_SUPABASE_URL=https://xxx.supabase.co
VITE_SUPABASE_ANON_KEY=eyJxxx  # Public, safe to expose

# Backend (NEXT_PUBLIC_* = public, others = secret)
NEXT_PUBLIC_SUPABASE_URL=https://xxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJxxx
SUPABASE_SERVICE_ROLE_KEY=eyJxxx  # SECRET - never expose!
GEMINI_API_KEY=your-api-key             # SECRET
```

### 7.2 Security Checklist

- [ ] All secrets in `.env.local` (not committed to git)
- [ ] Supabase service role key never in frontend code
- [ ] RLS policies on ALL tables
- [ ] Input validation on all forms
- [ ] Rate limiting on auth endpoints
- [ ] File type validation on uploads
- [ ] HTTPS enforced in production
- [ ] CORS configured properly
- [ ] Error messages don't leak sensitive info

---

## 8. Audit & Monitoring

### 8.1 Logging

```typescript
// Structured logging for security events
import { createClient } from '@supabase/supabase-js'

const auditLog = async (
  event: string,
  userId: string | null,
  metadata: Record<string, unknown>
) => {
  await supabase.from('audit_logs').insert({
    event,
    user_id: userId,
    ip_address: headers().get('x-forwarded-for'),
    user_agent: headers().get('user-agent'),
    metadata,
    created_at: new Date().toISOString()
  })
}

// Log important security events
await auditLog('evaluation_submitted', user.id, { type: 'skill_evaluation' })
await auditLog('profile_updated', user.id, { fields: ['bio', 'skills'] })
await auditLog('resume_uploaded', user.id, { file_size: file.size })
```

### 8.2 Error Handling

```typescript
// Never expose internal errors to users
export function handleApiError(error: unknown) {
  console.error('Internal error:', error) // Log internally
  
  if (error instanceof ZodError) {
    return { error: 'Validation failed', details: error.errors }
  }
  
  if (error instanceof AuthError) {
    return { error: 'Authentication required' }
  }
  
  // Generic message for unknown errors
  return { error: 'Something went wrong. Please try again.' }
}
```

---

## 9. Code Review Security Checklist

Before merging any PR, verify:

- [ ] No secrets/keys in code
- [ ] All inputs validated with Zod
- [ ] SQL queries use parameterization
- [ ] RLS policies applied to new tables
- [ ] Error messages sanitized
- [ ] File uploads validated
- [ ] Authentication checks on protected routes
- [ ] No `any` types for user data
- [ ] TypeScript strict mode passes
