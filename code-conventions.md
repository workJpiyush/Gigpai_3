# Code Conventions & Clean Code Guidelines

## 1. General Principles

### 1.1 Core Rules

```typescript
// ✅ DO: Write self-documenting code with clear names
function calculateMonthlyPayment(
  principalAmount: number,
  annualInterestRate: number,
  loanTermMonths: number
): number {
  const monthlyRate = annualInterestRate / 12 / 100
  const payment = (principalAmount * monthlyRate) / 
    (1 - Math.pow(1 + monthlyRate, -loanTermMonths))
  return Math.round(payment * 100) / 100
}

// ❌ DON'T: Use vague names or magic numbers
function calc(p: number, r: number, t: number): number {
  return Math.round((p * (r / 12 / 100)) / (1 - Math.pow(1 + (r / 12 / 100), -t)) * 100) / 100
}
```

### 1.2 Code Readability Rules

```typescript
// ✅ DO: Use meaningful variable names
const candidateProfile = await getCandidateProfile(candidateId)
const matchingJobs = await findJobsForCandidate(candidateProfile)

// ✅ DO: Extract complex logic into well-named functions
const isEligibleForPosition = checkCandidateEligibility(candidateProfile, jobRequirements)
const matchScore = calculateMatchScore(candidateProfile, job)

// ✅ DO: Use early returns to reduce nesting
async function getCandidateWithEvaluation(candidateId: string) {
  if (!candidateId) {
    return null
  }
  
  const candidate = await db.query('candidates').where('id', candidateId).first()
  if (!candidate) {
    return null
  }
  
  const evaluation = await db.query('evaluations')
    .where('candidate_id', candidateId)
    .orderBy('created_at', 'desc')
    .first()
  
  return { candidate, evaluation }
}
```

---

## 2. TypeScript Conventions

### 2.1 Type Definitions

```typescript
// ✅ DO: Define explicit types for all function parameters and returns

// Good: Explicit types
interface JobListing {
  id: string
  title: string
  companyId: string
  description: string
  requirements: string[]
  location: Location
  salary: SalaryRange
  createdAt: Date
  status: JobStatus
}

type JobStatus = 'draft' | 'active' | 'closed' | 'archived'

interface SalaryRange {
  min: number
  max: number
  currency: string
  period: 'hourly' | 'monthly' | 'yearly'
}

interface Location {
  address: string
  city: string
  country: string
  coordinates?: {
    latitude: number
    longitude: number
  }
}

// ❌ DON'T: Use 'any' type
function processData(data: any): any { ... }

// ✅ DO: Use 'unknown' when type is truly unknown, then narrow
function parseResponse(response: unknown): ParsedResponse {
  if (isValidResponse(response)) {
    return response
  }
  throw new Error('Invalid response')
}
```

### 2.2 Generics

```typescript
// ✅ DO: Use generics for reusable components
interface ApiResponse<T> {
  data: T
  success: boolean
  message?: string
}

interface PaginatedResponse<T> extends ApiResponse<T> {
  pagination: {
    page: number
    limit: number
    total: number
    totalPages: number
  }
}

function fetchJobs(page: number = 1): Promise<PaginatedResponse<JobListing>> {
  // Implementation
}

// ✅ DO: Constrain generics appropriately
function findById<T extends { id: string }>(items: T[], id: string): T | undefined {
  return items.find(item => item.id === id)
}
```

### 2.3 Enums and Constants

```typescript
// ✅ DO: Use const assertions for type-safe constants
const JobStatus = {
  DRAFT: 'draft',
  ACTIVE: 'active',
  CLOSED: 'closed',
  ARCHIVED: 'archived'
} as const

type JobStatus = typeof JobStatus[keyof typeof JobStatus]

// ✅ DO: Group related constants
const EvaluationCategory = {
  TECHNICAL: 'technical',
  SOFT_SKILLS: 'soft-skills',
  MIXED: 'mixed'
} as const

const EvaluationConfig = {
  QUESTION_COUNT: 20,
  MAX_ANSWER_LENGTH: 2000,
  MIN_ANSWER_LENGTH: 10,
  PASSING_SCORE: 7
} as const
```

---

## 3. React/Next.js Conventions

### 3.1 Component Structure

```typescript
// ✅ DO: Use functional components with explicit prop types
interface ButtonProps {
  /** The button's visual variant */
  variant?: 'primary' | 'secondary' | 'outline' | 'ghost'
  /** Button size */
  size?: 'sm' | 'md' | 'lg'
  /** Disable the button */
  disabled?: boolean
  /** Button content */
  children: React.ReactNode
  /** Click handler */
  onClick?: () => void
  /** Optional loading state */
  loading?: boolean
  /** Full width button */
  fullWidth?: boolean
  /** Additional CSS classes */
  className?: string
}

export function Button({
  variant = 'primary',
  size = 'md',
  disabled = false,
  children,
  onClick,
  loading = false,
  fullWidth = false,
  className = ''
}: ButtonProps) {
  const baseStyles = 'inline-flex items-center justify-center font-medium rounded-lg transition-colors'
  
  const variantStyles = {
    primary: 'bg-blue-600 text-white hover:bg-blue-700',
    secondary: 'bg-gray-100 text-gray-900 hover:bg-gray-200',
    outline: 'border border-gray-300 text-gray-700 hover:bg-gray-50',
    ghost: 'text-gray-700 hover:bg-gray-100'
  }
  
  // ... component implementation
}
```

### 3.2 Custom Hooks

```typescript
// ✅ DO: Create custom hooks for reusable logic
/**
 * Custom hook for managing candidate profile data
 * Handles fetching, updating, and caching profile data
 * 
 * @returns Profile data, loading state, update function, and error state
 */
export function useCandidateProfile(candidateId: string) {
  const [profile, setProfile] = useState<CandidateProfile | null>(null)
  const [isLoading, setIsLoading] = useState(true)
  const [error, setError] = useState<Error | null>(null)
  
  const queryClient = useQueryClient()
  
  const { data, isLoading: queryLoading } = useQuery({
    queryKey: ['candidate', candidateId],
    queryFn: () => fetchCandidateProfile(candidateId),
    enabled: !!candidateId
  })
  
  useEffect(() => {
    if (data) {
      setProfile(data)
    }
    setIsLoading(queryLoading)
  }, [data, queryLoading])
  
  const updateProfile = useMutation({
    mutationFn: (updates: Partial<CandidateProfile>) => 
      updateCandidateProfile(candidateId, updates),
    onSuccess: (updatedProfile) => {
      setProfile(updatedProfile)
      queryClient.invalidateQueries({ queryKey: ['candidate', candidateId] })
    }
  })
  
  return {
    profile,
    isLoading,
    error,
    updateProfile: updateProfile.mutate,
    isUpdating: updateProfile.isPending
  }
}
```

### 3.3 Component Organization

```typescript
// ✅ DO: Order component code consistently
// 1. Imports
import { useState, useCallback } from 'react'
import { useQuery, useMutation } from '@tanstack/react-query'
import { Button } from '@/components/ui/Button'
import { Input } from '@/components/ui/Input'

// 2. Types
interface ProfileEditorProps {
  candidateId: string
  initialData: CandidateProfile
  onSave: (data: Partial<CandidateProfile>) => Promise<void>
}

// 3. Component
export function ProfileEditor({ candidateId, initialData, onSave }: ProfileEditorProps) {
  // 4. State
  const [formData, setFormData] = useState(initialData)
  const [isDirty, setIsDirty] = useState(false)
  
  // 5. Computed
  const validationErrors = validateProfile(formData)
  const canSave = isDirty && Object.keys(validationErrors).length === 0
  
  // 6. Callbacks
  const handleFieldChange = useCallback((field: keyof CandidateProfile, value: string) => {
    setFormData(prev => ({ ...prev, [field]: value }))
    setIsDirty(true)
  }, [])
  
  const handleSubmit = useCallback(async () => {
    try {
      await onSave(formData)
      setIsDirty(false)
    } catch (error) {
      console.error('Failed to save profile:', error)
    }
  }, [formData, onSave])
  
  // 7. Effects
  useEffect(() => {
    setFormData(initialData)
  }, [initialData])
  
  // 8. Render
  return (
    <form onSubmit={handleSubmit}>
      {/* form fields */}
    </form>
  )
}
```

---

## 4. State Management

### 4.1 React Query

```typescript
// ✅ DO: Use consistent query key patterns
const queryKeys = {
  // Candidates
  candidates: {
    all: ['candidates'] as const,
    lists: () => [...queryKeys.candidates.all, 'list'] as const,
    list: (filters: CandidateFilters) => [...queryKeys.candidates.lists(), filters] as const,
    details: () => [...queryKeys.candidates.all, 'detail'] as const,
    detail: (id: string) => [...queryKeys.candidates.details(), id] as const,
    profile: (id: string) => [...queryKeys.candidates.detail(id), 'profile'] as const,
    evaluations: (id: string) => [...queryKeys.candidates.detail(id), 'evaluations'] as const
  },
  // Jobs
  jobs: {
    all: ['jobs'] as const,
    lists: () => [...queryKeys.jobs.all, 'list'] as const,
    list: (filters: JobFilters) => [...queryKeys.jobs.lists(), filters] as const,
    detail: (id: string) => [...queryKeys.jobs.all, 'detail', id] as const,
    matches: (id: string) => [...queryKeys.jobs.detail(id), 'matches'] as const
  }
}

// ✅ DO: Use proper query configuration
function useCandidateProfile(candidateId: string) {
  return useQuery({
    queryKey: queryKeys.candidates.profile(candidateId),
    queryFn: () => fetchCandidateProfile(candidateId),
    // Fetch on mount
    enabled: !!candidateId,
    // Cache for 5 minutes
    staleTime: 5 * 60 * 1000,
    // Retry 3 times with exponential backoff
    retry: 3,
    retryDelay: (attemptIndex) => Math.min(1000 * 2 ** attemptIndex, 30000)
  })
}
```

### 4.2 Zustand Store

```typescript
// ✅ DO: Create well-structured stores
interface MapState {
  center: { lat: number; lng: number }
  zoom: number
  selectedMarker: string | null
  visibleJobs: JobListing[]
  
  // Actions
  setCenter: (center: { lat: number; lng: number }) => void
  setZoom: (zoom: number) => void
  selectMarker: (jobId: string | null) => void
  setVisibleJobs: (jobs: JobListing[]) => void
}

export const useMapStore = create<MapState>((set) => ({
  center: { lat: 40.7128, lng: -74.0060 },
  zoom: 12,
  selectedMarker: null,
  visibleJobs: [],
  
  setCenter: (center) => set({ center }),
  setZoom: (zoom) => set({ zoom }),
  selectMarker: (jobId) => set({ selectedMarker: jobId }),
  setVisibleJobs: (jobs) => set({ visibleJobs: jobs })
}))
```

---

## 5. Database & API

### 5.1 InsForge Queries

```typescript
// ✅ DO: Use proper query patterns with type safety
interface CandidateWithProfile {
  id: string
  email: string
  profile: {
    full_name: string
    bio: string | null
    skills: Skill[]
  }
  evaluations: SkillEvaluation[]
}

/**
 * Fetch candidate with profile and recent evaluations
 * @param candidateId - The candidate's unique identifier
 */
async function getCandidateWithProfile(candidateId: string): Promise<CandidateWithProfile | null> {
  const { data, error } = await insforge
    .from('profiles')
    .select(`
      id,
      email,
      profile:profiles!inner(
        full_name,
        bio,
        skills:profile_skills(
          skill:skills(name),
          level
        )
      ),
      evaluations:skill_evaluations(
        id,
        score,
        feedback,
        evaluation_type,
        created_at
      )
    `)
    .eq('id', candidateId)
    .single()
  
  if (error) {
    console.error('Failed to fetch candidate:', error)
    throw error
  }
  
  return data
}

// ✅ DO: Use RPC for complex queries
async function findMatchingJobs(candidateId: string, limit = 20) {
  const { data, error } = await insforge
    .rpc('find_matching_jobs', {
      p_candidate_id: candidateId,
      p_limit: limit
    })
  
  if (error) throw error
  return data
}
```

### 5.2 API Routes

```typescript
// ✅ DO: Create well-structured API routes
// app/api/candidates/[id]/route.ts

import { NextRequest, NextResponse } from 'next/server'
import { createClient } from '@insforge/sdk'
import { z } from 'zod'

// Validation schema
const updateSchema = z.object({
  full_name: z.string().min(2).max(100).optional(),
  bio: z.string().max(1000).optional(),
  skills: z.array(z.object({
    skill_id: z.string().uuid(),
    level: z.enum(['beginner', 'intermediate', 'advanced', 'expert'])
  })).max(50).optional(),
  is_public: z.boolean().optional()
})

type Params = { params: Promise<{ id: string }> }

export async function GET(request: NextRequest, { params }: Params) {
  try {
    const { id } = await params
    
    const supabase = createClient(
      process.env.NEXT_PUBLIC_SUPABASE_URL!,
      process.env.SUPABASE_SERVICE_ROLE_KEY!,
      { auth: { persistSession: false } }
    )
    
    const { data: { user } } = await supabase.auth.getUser()
    
    if (!user || user.id !== id) {
      return NextResponse.json({ error: 'Forbidden' }, { status: 403 })
    }
    
    const candidate = await getCandidateWithProfile(id)
    
    return NextResponse.json({ data: candidate })
    
  } catch (error) {
    console.error('API Error:', error)
    return NextResponse.json(
      { error: 'Internal server error' },
      { status: 500 }
    )
  }
}

export async function PATCH(request: NextRequest, { params }: Params) {
  try {
    const { id } = await params
    const body = await request.json()
    
    // Validate input
    const validation = updateSchema.safeParse(body)
    if (!validation.success) {
      return NextResponse.json(
        { error: 'Validation failed', details: validation.error.issues },
        { status: 400 }
      )
    }
    
    // Update candidate
    const supabase = createClient(
      process.env.NEXT_PUBLIC_SUPABASE_URL!,
      process.env.SUPABASE_SERVICE_ROLE_KEY!,
      { auth: { persistSession: false } }
    )
    
    const { data: { user } } = await supabase.auth.getUser()
    
    if (!user || user.id !== id) {
      return NextResponse.json({ error: 'Forbidden' }, { status: 403 })
    }
    
    const { data, error } = await supabase
      .from('profiles')
      .update(validation.data)
      .eq('id', id)
      .select()
      .single()
    
    if (error) throw error
    
    return NextResponse.json({ data })
    
  } catch (error) {
    console.error('API Error:', error)
    return NextResponse.json(
      { error: 'Internal server error' },
      { status: 500 }
    )
  }
}
```

---

## 6. Error Handling

### 6.1 Error Types

```typescript
// ✅ DO: Create custom error classes
class AppError extends Error {
  constructor(
    message: string,
    public code: string,
    public statusCode: number = 500,
    public details?: unknown
  ) {
    super(message)
    this.name = 'AppError'
  }
}

class ValidationError extends AppError {
  constructor(message: string, details?: unknown) {
    super(message, 'VALIDATION_ERROR', 400, details)
    this.name = 'ValidationError'
  }
}

class NotFoundError extends AppError {
  constructor(resource: string, id?: string) {
    const message = id 
      ? `${resource} with ID ${id} not found`
      : `${resource} not found`
    super(message, 'NOT_FOUND', 404)
    this.name = 'NotFoundError'
  }
}

class UnauthorizedError extends AppError {
  constructor(message = 'Authentication required') {
    super(message, 'UNAUTHORIZED', 401)
    this.name = 'UnauthorizedError'
  }
}

class ForbiddenError extends AppError {
  constructor(message = 'Access denied') {
    super(message, 'FORBIDDEN', 403)
    this.name = 'ForbiddenError'
  }
}
```

### 6.2 Error Boundaries

```typescript
// ✅ DO: Use error boundaries in React
'use client'

import { Component, ReactNode } from 'react'

interface ErrorBoundaryProps {
  children: ReactNode
  fallback: ReactNode
}

interface ErrorBoundaryState {
  hasError: boolean
  error: Error | null
}

export class ErrorBoundary extends Component<ErrorBoundaryProps, ErrorBoundaryState> {
  constructor(props: ErrorBoundaryProps) {
    super(props)
    this.state = { hasError: false, error: null }
  }
  
  static getDerivedStateFromError(error: Error): ErrorBoundaryState {
    return { hasError: true, error }
  }
  
  componentDidCatch(error: Error, errorInfo: React.ErrorInfo) {
    console.error('Error caught by boundary:', error, errorInfo)
    // Optionally report to error tracking service
  }
  
  render() {
    if (this.state.hasError) {
      return this.props.fallback
    }
    
    return this.props.children
  }
}
```

---

## 7. Testing Conventions

### 7.1 Unit Tests

```typescript
// ✅ DO: Write descriptive test names
describe('calculateMatchScore', () => {
  it('should return high score when candidate skills match job requirements exactly', () => {
    const candidate = {
      skills: [
        { name: 'React', level: 'expert' as const },
        { name: 'TypeScript', level: 'advanced' as const }
      ]
    }
    
    const job = {
      requirements: [
        { skill: 'React', requiredLevel: 'expert' as const },
        { skill: 'TypeScript', requiredLevel: 'advanced' as const }
      ]
    }
    
    const score = calculateMatchScore(candidate, job)
    
    expect(score).toBeGreaterThanOrEqual(80)
  })
  
  it('should return low score when candidate lacks required skills', () => {
    const candidate = {
      skills: [{ name: 'Python', level: 'beginner' as const }]
    }
    
    const job = {
      requirements: [
        { skill: 'React', requiredLevel: 'expert' as const },
        { skill: 'TypeScript', requiredLevel: 'advanced' as const }
      ]
    }
    
    const score = calculateMatchScore(candidate, job)
    
    expect(score).toBeLessThan(30)
  })
  
  it('should handle empty skills or requirements gracefully', () => {
    const score1 = calculateMatchScore({ skills: [] }, { requirements: [] })
    const score2 = calculateMatchScore(
      { skills: [{ name: 'React', level: 'expert' as const }] },
      { requirements: [] }
    )
    
    expect(score1).toBe(0)
    expect(score2).toBe(100)
  })
})
```

### 7.2 Integration Tests

```typescript
// ✅ DO: Write meaningful integration tests
describe('Candidate Profile API', () => {
  let testCandidate: TestCandidate
  
  beforeAll(async () => {
    // Create test data
    testCandidate = await createTestCandidate({
      email: 'test@example.com',
      full_name: 'Test User'
    })
  })
  
  afterAll(async () => {
    // Clean up test data
    await cleanupTestCandidate(testCandidate.id)
  })
  
  describe('GET /api/candidates/[id]', () => {
    it('should return candidate profile when authenticated', async () => {
      const response = await apiRequest({
        method: 'GET',
        path: `/api/candidates/${testCandidate.id}`,
        auth: testCandidate.token
      })
      
      expect(response.status).toBe(200)
      expect(response.body.data).toMatchObject({
        id: testCandidate.id,
        email: 'test@example.com'
      })
    })
    
    it('should return 403 when requesting another user profile', async () => {
      const otherCandidate = await createTestCandidate()
      
      const response = await apiRequest({
        method: 'GET',
        path: `/api/candidates/${otherCandidate.id}`,
        auth: testCandidate.token
      })
      
      expect(response.status).toBe(403)
    })
  })
})
```

---

## 8. File Organization

### 8.1 Directory Structure

```
src/
├── app/                    # Next.js App Router pages
│   ├── (auth)/            # Auth-related routes
│   │   ├── login/
│   │   └── register/
│   ├── (dashboard)/      # Protected dashboard routes
│   │   ├── candidates/
│   │   └── clients/
│   ├── api/              # API routes
│   │   └── candidates/
│   ├── layout.tsx
│   └── page.tsx
├── components/           # Reusable React components
│   ├── ui/              # Base UI components
│   │   ├── Button/
│   │   ├── Input/
│   │   └── Card/
│   ├── features/        # Feature-specific components
│   │   ├── candidate/
│   │   └── jobs/
│   └── layouts/         # Layout components
├── lib/                  # Utility functions
│   ├── supabase/       # Supabase client & helpers
│   ├── gemini/         # Google Gemini API helpers
│   └── utils/          # General utilities
├── hooks/               # Custom React hooks
│   ├── useCandidate.ts
│   └── useJobs.ts
├── stores/              # Zustand stores
│   ├── useAuthStore.ts
│   └── useMapStore.ts
├── types/               # TypeScript type definitions
│   ├── candidate.ts
│   └── job.ts
├── schemas/             # Zod validation schemas
│   ├── candidate.ts
│   └── evaluation.ts
└── constants/          # Application constants
    ├── config.ts
    └── messages.ts
```

### 8.2 File Naming

```typescript
// ✅ DO: Use descriptive, consistent file names
// Components: PascalCase
components/
├── Button.tsx
├── CandidateCard.tsx
├── JobMap.tsx
└── ProfileEditor.tsx

// Hooks: camelCase with use prefix
hooks/
├── useAuth.ts
├── useCandidateProfile.ts
└── useJobMatching.ts

// Utils: camelCase
lib/
├── formatDate.ts
├── calculateDistance.ts
└── validateResume.ts

// Types: PascalCase, singular
types/
├── Candidate.ts
├── Job.ts
└── Evaluation.ts

// Constants: PascalCase or SCREAMING_SNAKE_CASE
constants/
├── config.ts           // Configuration constants
├── API_ENDPOINTS.ts   // API-related constants
└── VALIDATION_RULES.ts
```

---

## 9. Comments & Documentation

### 9.1 When to Comment

```typescript
// ✅ DO: Explain WHY, not WHAT
// Using exponential backoff to handle rate limits from external API
const retryDelay = Math.min(1000 * 2 ** attemptIndex, 30000)

// ✅ DO: Document non-obvious behavior
// Note: This function returns 0 for edge cases where both arrays are empty
// to maintain consistency with set theory
function calculateJaccardSimilarity(setA: string[], setB: string[]): number {
  if (setA.length === 0 && setB.length === 0) {
    return 0
  }
  // ... rest of implementation
}

// ✅ DO: Use JSDoc for public APIs
/**
 * Calculates the match score between a candidate and a job listing.
 * 
 * @param candidate - The candidate profile with skills
 * @param job - The job listing with requirements
 * @returns Score from 0-100 indicating match quality
 * 
 * @example
 * const score = calculateMatchScore(candidate, job)
 * if (score >= 70) {
 *   console.log('Strong match!')
 * }
 */
function calculateMatchScore(candidate: CandidateProfile, job: JobListing): number {
  // Implementation
}

// ❌ DON'T: Comment obvious things
// Increment counter
counter++

// ❌ DON'T: Leave commented-out code
// const oldCalculation = value * 2
const newCalculation = value * 3
```

### 9.2 JSDoc Usage

```typescript
/**
 * Submits a skill evaluation for a candidate
 * 
 * @param candidateId - Unique identifier of the candidate
 * @param answers - Array of 20 question answers
 * @param evaluationType - Type of evaluation (technical, soft-skills, mixed)
 * @returns Promise resolving to the evaluation result with score and feedback
 * 
 * @throws {ValidationError} When answers don't meet length requirements
 * @throws {UnauthorizedError} When candidate is not authenticated
 * 
 * @example
 * const result = await submitSkillEvaluation('uuid-here', answers, 'technical')
 * console.log(result.score) // e.g., 8.5
 */
async function submitSkillEvaluation(
  candidateId: string,
  answers: EvaluationAnswer[],
  evaluationType: EvaluationType
): Promise<EvaluationResult> {
  // Implementation
}
```

---

## 10. Git Conventions

### 10.1 Commit Messages

```
# ✅ GOOD commit messages:
feat: add skill evaluation submission flow
fix: resolve map marker clustering issue on mobile
refactor: extract resume parsing logic into separate service
docs: update API response types documentation
test: add unit tests for job matching algorithm
chore: upgrade React Query to v5

# ❌ BAD commit messages:
fixed it
WIP
asdf
update
```

### 10.2 Branch Naming

```
# ✅ GOOD branch names:
feature/candidate-profile-editing
feature/interactive-job-map
fix/resume-upload-size-validation
refactor/supabase-authentication
hotfix/memory-leak-in-map

# ❌ BAD branch names:
 fix
 my-work
 development
 test-branch
```

---

## 11. CSS & Styling

### 11.1 Tailwind CSS

```tsx
// ✅ DO: Use semantic class names with Tailwind
function JobCard({ job }: { job: JobListing }) {
  return (
    <article className="bg-white rounded-xl shadow-sm border border-gray-200 p-6 hover:shadow-md transition-shadow">
      <header className="flex items-start justify-between mb-3">
        <h3 className="text-lg font-semibold text-gray-900">
          {job.title}
        </h3>
        <span className="px-2 py-1 text-xs font-medium bg-green-100 text-green-700 rounded-full">
          {job.status}
        </span>
      </header>
      
      <p className="text-gray-600 mb-4 line-clamp-2">
        {job.description}
      </p>
      
      <footer className="flex items-center gap-4 text-sm text-gray-500">
        <span className="flex items-center gap-1">
          <MapPinIcon className="w-4 h-4" />
          {job.location.city}
        </span>
        <span className="flex items-center gap-1">
          <CurrencyIcon className="w-4 h-4" />
          {formatSalary(job.salary)}
        </span>
      </footer>
    </article>
  )
}

// ❌ DON'T: Use arbitrary values excessively
<div className="mt-[13px] px-[18px]">

// ✅ DO: Define custom values in tailwind.config.ts
// Then use semantic names
<div className="mt-5 px-6">
```

### 11.2 Component Styling

```tsx
// ✅ DO: Extract complex styles into reusable components
function SkillBadge({ skill, level }: SkillBadgeProps) {
  const levelColors = {
    beginner: 'bg-gray-100 text-gray-700',
    intermediate: 'bg-blue-100 text-blue-700',
    advanced: 'bg-purple-100 text-purple-700',
    expert: 'bg-amber-100 text-amber-700'
  }
  
  return (
    <span className={`inline-flex items-center px-3 py-1 rounded-full text-sm font-medium ${levelColors[level]}`}>
      {skill.name}
    </span>
  )
}
```

---

## 12. Performance

### 12.1 React Optimization

```typescript
// ✅ DO: Memoize expensive computations
const matchScore = useMemo(() => {
  return calculateMatchScore(candidate, job)
}, [candidate, job])

// ✅ DO: Use useCallback for function props
const handleJobSelect = useCallback((jobId: string) => {
  router.push(`/jobs/${jobId}`)
}, [router])

// ✅ DO: Lazy load heavy components
import { lazy, Suspense } from 'react'

const JobMap = lazy(() => import('@/components/features/jobs/JobMap'))

function JobsPage() {
  return (
    <Suspense fallback={<MapSkeleton />}>
      <JobMap jobs={jobs} />
    </Suspense>
  )
}

// ✅ DO: Virtualize long lists
import { useVirtualizer } from '@tanstack/react-virtual'

function JobList({ jobs }: { jobs: JobListing[] }) {
  const parentRef = useRef<HTMLDivElement>(null)
  
  const virtualizer = useVirtualizer({
    count: jobs.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 120,
    overscan: 5
  })
  
  return (
    <div ref={parentRef} className="h-[600px] overflow-auto">
      <div style={{ height: virtualizer.getTotalSize() }}>
        {virtualizer.getVirtualItems().map((virtualRow) => (
          <JobCard 
            key={virtualRow.key}
            job={jobs[virtualRow.index]}
            style={{
              transform: `translateY(${virtualRow.start}px)`
            }}
          />
        ))}
      </div>
    </div>
  )
}
```

---

## 13. Accessibility

### 13.1 Semantic HTML

```tsx
// ✅ DO: Use semantic elements and proper ARIA attributes
function JobSearchForm({ onSearch }: { onSearch: (filters: SearchFilters) => void }) {
  return (
    <form 
      onSubmit={handleSubmit}
      aria-label="Search jobs"
      className="space-y-4"
    >
      <div>
        <label htmlFor="job-title" className="block text-sm font-medium text-gray-700 mb-1">
          Job Title
        </label>
        <Input
          id="job-title"
          name="title"
          placeholder="Software Engineer"
          aria-describedby="title-hint"
        />
        <p id="title-hint" className="mt-1 text-sm text-gray-500">
          Enter job title or keywords
        </p>
      </div>
      
      <div>
        <label htmlFor="location" className="block text-sm font-medium text-gray-700 mb-1">
          Location
        </label>
        <Input
          id="location"
          name="location"
          placeholder="City or remote"
        />
      </div>
      
      <Button type="submit" aria-label="Search for jobs">
        Search Jobs
      </Button>
    </form>
  )
}

// ✅ DO: Ensure keyboard navigation
function Modal({ isOpen, onClose, children }: ModalProps) {
  const modalRef = useRef<HTMLDivElement>(null)
  
  useEffect(() => {
    if (isOpen) {
      modalRef.current?.focus()
      // Trap focus within modal
    }
  }, [isOpen])
  
  return (
    <Dialog open={isOpen} onClose={onClose}>
      <Dialog.Panel ref={modalRef} tabIndex={-1}>
        {children}
        <Button onClick={onClose} autoFocus>
          Close
        </Button>
      </Dialog.Panel>
    </Dialog>
  )
}
```

---

## 14. Summary Checklist

Before submitting code, verify:

- [ ] Types are explicit, no `any` without reason
- [ ] Function names describe what they do
- [ ] Complex logic is extracted into named functions
- [ ] Error handling is present and appropriate
- [ ] Comments explain WHY, not WHAT
- [ ] No hardcoded secrets or keys
- [ ] Consistent file and folder naming
- [ ] Tests cover critical logic
- [ ] Components are properly typed
- [ ] Accessibility attributes are present
- [ ] Code is formatted with Prettier
- [ ] No TypeScript/ESLint errors
- [ ] No console.log statements in production code
