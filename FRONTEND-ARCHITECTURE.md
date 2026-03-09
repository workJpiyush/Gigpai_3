# FRONTEND-ARCHITECTURE.md - React Application Structure

**Project:** Gigpai  
**Version:** 1.0  
**Last Updated:** March 2025

---

## 1. Frontend Tech Stack

```
Framework:      React 18.2+
Language:       TypeScript 5.0+
Build Tool:     Vite 4.0+
Styling:        Tailwind CSS 3.0+
Animations:     Framer Motion 10.0+
State Mgmt:     React Query + Zustand
Forms:          React Hook Form + Zod
HTTP Client:    Axios
Testing:        Vitest + React Testing Library
E2E Testing:    Cypress / Playwright
Router:         TanStack Router (Remix)
```

---

## 2. Project Structure

### Root Level

```
packages/web/
├── src/
│   ├── components/        # React components
│   ├── pages/             # Page-level components
│   ├── hooks/             # Custom React hooks
│   ├── stores/            # Zustand state stores
│   ├── services/          # API & external services
│   ├── utils/             # Utility functions
│   ├── types/             # TypeScript types
│   ├── styles/            # Global CSS/Tailwind
│   ├── layouts/           # Layout components
│   ├── lib/               # Third-party integrations
│   ├── middleware/        # Request/response middleware
│   ├── constants/         # App constants
│   └── App.tsx            # Root component
│
├── public/
│   ├── index.html         # HTML entry point
│   ├── favicon.ico
│   └── assets/
│
├── tests/
│   ├── unit/              # Unit tests
│   ├── integration/       # Integration tests
│   └── fixtures/          # Test data
│
├── vite.config.ts
├── tsconfig.json
├── tailwind.config.ts
├── vitest.config.ts
└── package.json
```

---

## 3. Component Architecture

### Component Organization

```
components/
├── common/                    # Shared UI components
│   ├── Button.tsx
│   ├── Input.tsx
│   ├── Card.tsx
│   ├── Modal.tsx
│   ├── Dropdown.tsx
│   ├── Badge.tsx
│   ├── Toast.tsx
│   ├── Loading.tsx
│   └── index.ts
│
├── auth/                      # Authentication pages
│   ├── LoginForm.tsx
│   ├── RegisterForm.tsx
│   ├── OAuthButtons.tsx
│   ├── ProtectedRoute.tsx
│   └── index.ts
│
├── candidate/                 # Candidate-specific
│   ├── CandidateDashboard.tsx
│   ├── ProfileForm.tsx
│   ├── ResumeUploader.tsx
│   ├── SkillsEditor.tsx
│   ├── ExperienceEditor.tsx
│   ├── EducationEditor.tsx
│   ├── JobCard.tsx
│   ├── JobList.tsx
│   ├── JobFilters.tsx
│   ├── MatchesList.tsx
│   ├── MatchCard.tsx
│   ├── EvaluationForm.tsx
│   ├── EvaluationResults.tsx
│   └── PublicProfile.tsx
│
├── client/                    # Client/company-specific
│   ├── ClientDashboard.tsx
│   ├── CompanyForm.tsx
│   ├── JobPostingForm.tsx
│   ├── CandidateCard.tsx
│   ├── CandidateList.tsx
│   ├── CandidateSearch.tsx
│   ├── JobAnalytics.tsx
│   └── MatchedCandidates.tsx
│
├── shared/                    # Shared complex components
│   ├── Map.tsx                # Interactive map
│   ├── MessageThread.tsx      # Chat component
│   ├── NotificationCenter.tsx # Notification UI
│   ├── SearchBar.tsx          # Global search
│   ├── UserMenu.tsx           # User dropdown
│   └── Sidebar.tsx
│
└── layout/
    ├── Header.tsx
    ├── Footer.tsx
    ├── DashboardLayout.tsx
    ├── AuthLayout.tsx
    └── PublicLayout.tsx
```

### Component Structure Pattern

```typescript
// components/CandidateDashboard.tsx
import React, { FC } from 'react';
import { useAuth } from '@/hooks/useAuth';
import { useMatches } from '@/hooks/useMatches';
import { DashboardLayout } from '@/layouts/DashboardLayout';
import { MatchCard } from './MatchCard';
import { JobCard } from './JobCard';

interface Props {
  userId: string;
}

export const CandidateDashboard: FC<Props> = ({ userId }) => {
  const { user } = useAuth();
  const { matches, isLoading } = useMatches(userId);

  if (!user) return <div>Not authenticated</div>;
  if (isLoading) return <Loading />;

  return (
    <DashboardLayout>
      <section className="space-y-6">
        <h1 className="text-3xl font-bold">Welcome, {user.full_name}</h1>
        
        <div className="grid gap-4 md:grid-cols-3">
          {/* Quick Stats */}
        </div>

        <div className="space-y-4">
          <h2 className="text-xl font-semibold">Your Matches</h2>
          <div className="grid gap-4">
            {matches.map(match => (
              <MatchCard key={match.id} match={match} />
            ))}
          </div>
        </div>
      </section>
    </DashboardLayout>
  );
};

export default CandidateDashboard;
```

---

## 4. State Management

### Zustand Stores

```typescript
// stores/authStore.ts
import { create } from 'zustand';
import { persist } from 'zustand/middleware';
import type { User } from '@/types';

interface AuthState {
  user: User | null;
  token: string | null;
  isLoading: boolean;
  setUser: (user: User | null) => void;
  setToken: (token: string | null) => void;
  logout: () => void;
}

export const useAuthStore = create<AuthState>()(
  persist(
    (set) => ({
      user: null,
      token: null,
      isLoading: false,
      setUser: (user) => set({ user }),
      setToken: (token) => set({ token }),
      logout: () => set({ user: null, token: null }),
    }),
    {
      name: 'auth-storage',
      version: 1,
    }
  )
);
```

### React Query Setup

```typescript
// services/queryClient.ts
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { ReactQueryDevtools } from '@tanstack/react-query-devtools';

export const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 5 * 60 * 1000,        // 5 minutes
      cacheTime: 10 * 60 * 1000,       // 10 minutes
      retry: 1,
      refetchOnWindowFocus: false,
    },
    mutations: {
      retry: 1,
    },
  },
});

// Usage in App.tsx
<QueryClientProvider client={queryClient}>
  <App />
  <ReactQueryDevtools initialIsOpen={false} />
</QueryClientProvider>
```

---

## 5. Custom Hooks

### Authentication Hook

```typescript
// hooks/useAuth.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { useAuthStore } from '@/stores/authStore';
import { AuthService } from '@/services/auth.service';

export const useAuth = () => {
  const { user, token, setUser, setToken, logout } = useAuthStore();
  const queryClient = useQueryClient();

  const { data, isLoading } = useQuery({
    queryKey: ['auth', 'me'],
    queryFn: () => AuthService.getCurrentUser(),
    enabled: !!token,
    staleTime: Infinity,
  });

  const loginMutation = useMutation({
    mutationFn: (credentials: { email: string; password: string }) =>
      AuthService.login(credentials),
    onSuccess: (data) => {
      setUser(data.user);
      setToken(data.access_token);
      queryClient.invalidateQueries({ queryKey: ['auth'] });
    },
  });

  return {
    user: data || user,
    token,
    isLoading: isLoading,
    isAuthenticated: !!token,
    login: loginMutation.mutate,
    logout: () => {
      logout();
      queryClient.clear();
    },
  };
};
```

### Matches Hook

```typescript
// hooks/useMatches.ts
import { useQuery } from '@tanstack/react-query';
import { MatchService } from '@/services/match.service';

export const useMatches = (userId: string, options = {}) => {
  const { data, isLoading, error, refetch } = useQuery({
    queryKey: ['matches', userId],
    queryFn: () => MatchService.getMatches(userId),
    ...options,
  });

  return {
    matches: data || [],
    isLoading,
    error,
    refetch,
  };
};
```

---

## 6. API Service Layer

### Axios Configuration

```typescript
// services/api.ts
import axios from 'axios';
import { useAuthStore } from '@/stores/authStore';

const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
  headers: {
    'Content-Type': 'application/json',
  },
});

// Add token to requests
api.interceptors.request.use((config) => {
  const token = useAuthStore.getState().token;
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Handle errors
api.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      useAuthStore.getState().logout();
    }
    return Promise.reject(error);
  }
);

export default api;
```

### Service Classes

```typescript
// services/auth.service.ts
import api from './api';
import type { User, AuthResponse } from '@/types';

export class AuthService {
  static async login(email: string, password: string): Promise<AuthResponse> {
    const { data } = await api.post('/auth/login', { email, password });
    return data;
  }

  static async register(
    email: string,
    password: string,
    full_name: string
  ): Promise<AuthResponse> {
    const { data } = await api.post('/auth/register', {
      email,
      password,
      full_name,
    });
    return data;
  }

  static async getCurrentUser(): Promise<User> {
    const { data } = await api.get('/auth/me');
    return data;
  }
}
```

---

## 7. Type Definitions

### Core Types

```typescript
// types/user.ts
export type UserRole = 'candidate' | 'client' | 'admin';

export interface User {
  id: string;
  email: string;
  full_name: string;
  avatar_url?: string;
  headline?: string;
  bio?: string;
  role: UserRole;
  profile_completeness: number;
  created_at: string;
}

export interface AuthResponse {
  user: User;
  access_token: string;
  refresh_token: string;
  expires_in: number;
}

// types/job.ts
export interface Job {
  id: string;
  title: string;
  description: string;
  company_id: string;
  location: string;
  salary_min?: number;
  salary_max?: number;
  job_type: 'full-time' | 'part-time' | 'intern' | 'contract';
  status: 'draft' | 'published' | 'closed';
  requirements: string[];
  created_at: string;
  published_at?: string;
}

// types/match.ts
export interface Match {
  id: string;
  candidate_id: string;
  job_id: string;
  match_score: number;
  skill_score: number;
  experience_score: number;
  location_score: number;
  culture_fit_score: number;
  matching_skills: string[];
  missing_skills: string[];
  status: 'matched' | 'viewed' | 'applied' | 'accepted';
  created_at: string;
}
```

---

## 8. Pages & Routing

### Page Structure

```typescript
// pages/profile/[username].tsx
import { useRouter } from '@tanstack/react-router';
import { ProfileView } from '@/components/candidate/PublicProfile';
import { NotFound } from '@/pages/404';

export const ProfilePage = () => {
  const { username } = useRouter().useSearch();
  
  const { data: profile, isLoading } = useQuery({
    queryKey: ['profile', username],
    queryFn: () => ProfileService.getPublicProfile(username),
  });

  if (isLoading) return <Loading />;
  if (!profile) return <NotFound />;

  return <ProfileView profile={profile} />;
};
```

### Route Configuration

```typescript
// App.tsx
import { RouterProvider, RootRoute, Route, Router } from '@tanstack/react-router';
import { LoginPage } from '@/pages/auth/login';
import { RegisterPage } from '@/pages/auth/register';
import { CandidateDashboard } from '@/pages/dashboard';

const rootRoute = new RootRoute({
  component: Root,
});

const authLayout = new Route({
  getParentRoute: () => rootRoute,
  path: '/auth',
  component: AuthLayout,
});

const loginRoute = new Route({
  getParentRoute: () => authLayout,
  path: '/login',
  component: LoginPage,
});

const dashboardRoute = new Route({
  getParentRoute: () => rootRoute,
  path: '/dashboard',
  component: ProtectedRoute,
  beforeLoad: ({ context }) => {
    if (!context.auth.isAuthenticated) {
      throw redirect({ to: '/auth/login' });
    }
  },
});

// ... more routes

const routeTree = rootRoute.addChildren([
  authLayout.addChildren([loginRoute, registerRoute]),
  dashboardRoute,
  // ... more routes
]);

const router = new Router({ routeTree });
```

---

## 9. Error Handling & Loading States

### Global Error Boundary

```typescript
// Error Boundary
export const ErrorBoundary = ({ children }: { children: React.ReactNode }) => {
  const [hasError, setHasError] = React.useState(false);

  return hasError ? (
    <div className="p-8 text-center">
      <h1 className="text-2xl font-bold">Oops! Something went wrong</h1>
      <button 
        onClick={() => {
          setHasError(false);
          window.location.reload();
        }}
        className="mt-4 px-4 py-2 bg-indigo-500 text-white rounded"
      >
        Try Again
      </button>
    </div>
  ) : (
    <React.Suspense fallback={<Loading />}>
      {children}
    </React.Suspense>
  );
};
```

### Loading States

```typescript
export const Loading = () => (
  <div className="flex items-center justify-center p-8">
    <Spinner className="w-8 h-8 animate-spin" />
  </div>
);

export const Skeleton = ({ className }: { className?: string }) => (
  <div className={`animate-pulse bg-gray-200 rounded ${className}`} />
);
```

---

## 10. Performance Optimization

### Code Splitting

```typescript
import { lazy, Suspense } from 'react';

const CandidateDashboard = lazy(() =>
  import('@/pages/dashboard').then(m => ({ default: m.CandidateDashboard }))
);

// Usage
<Suspense fallback={<Loading />}>
  <CandidateDashboard />
</Suspense>
```

### Memoization

```typescript
// Memoize expensive components
export const JobCard = React.memo(({ job, onApply }: Props) => (
  // Component code
), (prevProps, nextProps) => {
  return (
    prevProps.job.id === nextProps.job.id &&
    prevProps.onApply === nextProps.onApply
  );
});
```

---

## 11. Assets & Styling

### Tailwind CSS Configuration

```typescript
// tailwind.config.ts
export default {
  content: ['./index.html', './src/**/*.{js,jsx,ts,tsx}'],
  theme: {
    extend: {
      colors: {
        primary: '#6366F1',
        success: '#10B981',
        warning: '#F59E0B',
        danger: '#F43F5E',
      },
      spacing: {
        '128': '32rem',
        '144': '36rem',
      },
    },
  },
  plugins: [],
};
```

---

## Document Control

**Version:** 1.0  
**Last Updated:** March 2025  
**Framework Version:** React 18.2+
