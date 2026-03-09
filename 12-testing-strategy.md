# 12. Testing Strategy

**Project:** Gigpai  
**Version:** 1.0  
**Last Updated:** March 2025

---

## 1. Testing Pyramid

```
                    ▲
                   /|\
                  / | \
                 /  |  \      E2E Tests (10%)
                /   |   \     • User workflows
               /    |    \    • Cross-browser
              /     |     \
             /      |      \
            /       |       \
           /_______|________\
          /         |         \
         /          |          \
        /    Integration (20%)   \
       /     • API endpoints     \
      /      • Component combos  \
     /       • Service integration\
    /_________________________\
   /                           \
  /        Unit Tests (70%)     \
 /   • Components • Functions   \
/    • Utilities • Services    \
/____________________________\
```

---

## 2. Unit Testing Strategy

### Frontend Unit Tests (Vitest + React Testing Library)

**Coverage Target:** >80%

#### Component Testing

```typescript
// src/components/auth/__tests__/LoginForm.test.tsx
import { render, screen, fireEvent } from '@testing-library/react';
import { LoginForm } from '../LoginForm';

describe('LoginForm', () => {
  it('should render login form with email and password fields', () => {
    render(<LoginForm />);
    
    expect(screen.getByLabelText(/email/i)).toBeInTheDocument();
    expect(screen.getByLabelText(/password/i)).toBeInTheDocument();
    expect(screen.getByRole('button', { name: /login/i })).toBeInTheDocument();
  });

  it('should validate email format', async () => {
    render(<LoginForm />);
    
    const emailInput = screen.getByLabelText(/email/i);
    fireEvent.change(emailInput, { target: { value: 'invalid-email' } });
    fireEvent.blur(emailInput);
    
    expect(await screen.findByText(/invalid email/i)).toBeInTheDocument();
  });

  it('should submit form with valid credentials', async () => {
    const mockSubmit = vi.fn();
    render(<LoginForm onSubmit={mockSubmit} />);
    
    fireEvent.change(screen.getByLabelText(/email/i), {
      target: { value: 'user@example.com' }
    });
    fireEvent.change(screen.getByLabelText(/password/i), {
      target: { value: 'SecurePass123!' }
    });
    fireEvent.click(screen.getByRole('button', { name: /login/i }));
    
    await waitFor(() => {
      expect(mockSubmit).toHaveBeenCalledWith({
        email: 'user@example.com',
        password: 'SecurePass123!'
      });
    });
  });
});
```

#### Hook Testing

```typescript
// src/hooks/__tests__/useAuth.test.ts
import { renderHook, act } from '@testing-library/react';
import { useAuth } from '../useAuth';

describe('useAuth', () => {
  it('should initialize with no user', () => {
    const { result } = renderHook(() => useAuth());
    
    expect(result.current.user).toBeNull();
    expect(result.current.isLoading).toBe(false);
  });

  it('should login user successfully', async () => {
    const { result } = renderHook(() => useAuth());
    
    await act(async () => {
      await result.current.login('user@example.com', 'SecurePass123!');
    });
    
    expect(result.current.user).toBeDefined();
    expect(result.current.user?.email).toBe('user@example.com');
  });
});
```

#### Utility Testing

```typescript
// src/utils/__tests__/formatters.test.ts
import { formatDate, formatCurrency } from '../formatters';

describe('formatters', () => {
  it('should format date correctly', () => {
    const date = new Date('2025-03-01');
    expect(formatDate(date)).toBe('Mar 1, 2025');
  });

  it('should format currency with correct symbol', () => {
    expect(formatCurrency(1000, 'USD')).toBe('$1,000.00');
    expect(formatCurrency(1000, 'EUR')).toBe('€1,000.00');
  });
});
```

### Backend Unit Tests (Jest)

**Coverage Target:** >75%

#### Service Testing

```typescript
// packages/api/__tests__/services/auth.service.test.ts
import { AuthService } from '../../services/auth.service';
import { createClient } from '@supabase/supabase-js';

vi.mock('@supabase/supabase-js');

describe('AuthService', () => {
  let authService: AuthService;
  let mockSupabase: any;

  beforeEach(() => {
    mockSupabase = createClient();
    authService = new AuthService(mockSupabase);
  });

  it('should register user successfully', async () => {
    mockSupabase.auth.signUp.mockResolvedValue({
      data: { user: { id: 'uuid', email: 'user@example.com' } },
      error: null
    });

    const result = await authService.register(
      'user@example.com',
      'SecurePass123!'
    );

    expect(result).toHaveProperty('user');
    expect(result.user.email).toBe('user@example.com');
  });

  it('should throw error on duplicate email', async () => {
    mockSupabase.auth.signUp.mockResolvedValue({
      data: null,
      error: { message: 'User already exists' }
    });

    expect(async () => {
      await authService.register(
        'existing@example.com',
        'SecurePass123!'
      );
    }).rejects.toThrow('User already exists');
  });
});
```

#### API Route Testing

```typescript
// packages/api/__tests__/api/auth/register.test.ts
import { createMocks } from 'node-mocks-http';
import handler from '../../../pages/api/auth/register';

describe('/api/auth/register', () => {
  it('should register user with valid email and password', async () => {
    const { req, res } = createMocks({
      method: 'POST',
      body: {
        email: 'user@example.com',
        password: 'SecurePass123!',
        full_name: 'John Doe'
      }
    });

    await handler(req, res);

    expect(res._getStatusCode()).toBe(201);
    const data = JSON.parse(res._getData());
    expect(data).toHaveProperty('user');
  });

  it('should validate email format', async () => {
    const { req, res } = createMocks({
      method: 'POST',
      body: {
        email: 'invalid-email',
        password: 'SecurePass123!'
      }
    });

    await handler(req, res);

    expect(res._getStatusCode()).toBe(400);
    const data = JSON.parse(res._getData());
    expect(data.error).toBe('invalid_email');
  });
});
```

---

## 3. Integration Testing

### API Integration Tests

```typescript
// packages/api/__tests__/integration/auth-flow.test.ts
import request from 'supertest';
import { createClient } from '@supabase/supabase-js';

const supabase = createClient(
  process.env.SUPABASE_URL!,
  process.env.SUPABASE_SERVICE_ROLE_KEY!
);

describe('Auth Flow Integration', () => {
  const testEmail = `test-${Date.now()}@example.com`;
  const testPassword = 'SecurePass123!';

  after(async () => {
    // Cleanup test user
    await supabase.auth.admin.deleteUser(testUserId);
  });

  it('should complete full registration and login flow', async () => {
    // Register
    const registerRes = await request(app)
      .post('/api/v1/auth/register')
      .send({
        email: testEmail,
        password: testPassword,
        full_name: 'Test User'
      });

    expect(registerRes.status).toBe(201);
    const { access_token } = registerRes.body;

    // Verify email
    const verifyRes = await request(app)
      .post('/api/v1/auth/verify')
      .send({ token: access_token });

    expect(verifyRes.status).toBe(200);

    // Login
    const loginRes = await request(app)
      .post('/api/v1/auth/login')
      .send({
        email: testEmail,
        password: testPassword
      });

    expect(loginRes.status).toBe(200);
    expect(loginRes.body).toHaveProperty('access_token');
  });
});
```

### UI Integration Tests (Cypress)

```typescript
// tests/integration/auth-flow.cy.ts
describe('Authentication Flow', () => {
  beforeEach(() => {
    cy.visit('/');
  });

  it('should complete signup flow', () => {
    cy.contains('Sign Up').click();
    
    cy.get('input[name="email"]').type('newuser@example.com');
    cy.get('input[name="password"]').type('SecurePass123!');
    cy.get('input[name="full_name"]').type('John Doe');
    cy.get('input[name="role"]').select('candidate');
    
    cy.contains('button', 'Create Account').click();
    
    cy.contains('Verify your email').should('be.visible');
  });

  it('should login with valid credentials', () => {
    cy.login('testuser@example.com', 'SecurePass123!');
    
    cy.url().should('include', '/dashboard');
    cy.contains('Welcome, Test User').should('be.visible');
  });

  it('should show error on invalid credentials', () => {
    cy.contains('Login').click();
    
    cy.get('input[name="email"]').type('testuser@example.com');
    cy.get('input[name="password"]').type('WrongPassword');
    
    cy.contains('button', 'Login').click();
    
    cy.contains('Invalid email or password').should('be.visible');
  });
});
```

---

## 4. End-to-End (E2E) Testing

### Critical User Journeys

```
1. Candidate Onboarding
   ├─ Register / Login
   ├─ Upload Resume
   ├─ AI Parse Profile
   ├─ Edit Profile
   ├─ Browse Jobs
   └─ Apply / Save Job

2. Client Job Posting
   ├─ Register / Login
   ├─ Create Company
   ├─ Post Job
   ├─ View Matches
   └─ Message Candidate

3. Skill Evaluation
   ├─ Navigate to Evaluations
   ├─ Select Skill
   ├─ Answer 20 Questions
   ├─ Submit Answers
   └─ View Results

4. Full Matching Flow
   ├─ Candidate Updates Profile
   ├─ System Calculates Matches
   ├─ Candidate Receives Notifications
   ├─ Client Views Matched Candidates
   └─ Both Users Can Message
```

### E2E Test Example

```typescript
// tests/e2e/candidate-journey.cy.ts
describe('Candidate Journey E2E', () => {
  it('should complete full candidate journey', () => {
    // 1. Register
    cy.visit('/register');
    cy.get('input[name="email"]').type('candidate@example.com');
    cy.get('input[name="password"]').type('SecurePass123!');
    cy.get('input[name="full_name"]').type('John Doe');
    cy.get('select[name="role"]').select('candidate');
    cy.contains('button', 'Create Account').click();
    
    cy.url().should('include', '/upload-resume');

    // 2. Upload Resume
    cy.get('input[type="file"]').selectFile('cypress/fixtures/resume.pdf');
    cy.contains('Processing Resume...').should('be.visible');
    cy.contains('Resume parsed successfully', { timeout: 10000 })
      .should('be.visible');

    // 3. Edit Profile
    cy.contains('Edit Profile').click();
    cy.get('input[name="headline"]')
      .clear()
      .type('Full Stack Engineer');
    cy.contains('button', 'Save').click();
    cy.contains('Profile updated').should('be.visible');

    // 4. Browse Jobs
    cy.contains('Explore Jobs').click();
    cy.contains('Search jobs...')
      .type('React Developer')
      .type('{enter}');
    cy.get('[data-testid="job-card"]').should('have.length.greaterThan', 0);

    // 5. Apply to Job
    cy.get('[data-testid="job-card"]').first().click();
    cy.contains('button', 'Apply Now').click();
    cy.contains('Application submitted').should('be.visible');

    // 6. View Matches
    cy.contains('My Matches').click();
    cy.get('[data-testid="match-card"]').should('have.length.greaterThan', 0);

    // 7. Start Evaluation
    cy.contains('Skill Evaluations').click();
    cy.contains('React').click();
    cy.contains('Start Evaluation').click();
    
    cy.get('[data-testid="question"]').should('have.length', 20);
    
    // Answer all questions
    cy.get('textarea[name="answer"]').each((el, index) => {
      cy.wrap(el).type(`Sample answer ${index + 1}`);
    });
    
    cy.contains('button', 'Submit').click();
    cy.contains('Evaluation submitted', { timeout: 30000 })
      .should('be.visible');
  });
});
```

---

## 5. Performance Testing

### Load Testing

```bash
# Using Apache Bench
ab -n 10000 -c 100 https://gigpai.com/

# Using k6
k6 run --vus 100 --duration 30s tests/load-test.js
```

### Load Test Script (k6)

```javascript
// tests/load-test.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  vus: 100,
  duration: '30s',
  thresholds: {
    'http_req_duration': ['p(95)<500', 'p(99)<1000'],
    'http_req_failed': ['rate<0.1'],
  },
};

export default function () {
  // Homepage
  let res = http.get('https://gigpai.com');
  check(res, {
    'homepage status is 200': (r) => r.status === 200,
    'homepage load time < 2s': (r) => r.timings.duration < 2000,
  });

  sleep(1);

  // Job list
  res = http.get('https://gigpai.com/jobs?page=1&limit=20');
  check(res, {
    'jobs list status is 200': (r) => r.status === 200,
    'jobs response time < 500ms': (r) => r.timings.duration < 500,
  });

  sleep(1);
}
```

### Performance Benchmarks

```
Target Metrics:
- Page Load Time: < 2s (90th percentile)
- API Response Time: < 500ms (95th percentile)
- Database Query: < 200ms (99th percentile)
- Concurrent Users: Support 5000+
- Throughput: 1000+ requests/second
```

---

## 6. Security Testing

### OWASP Top 10 Testing

```
1. SQL Injection
   ✓ Parameterized queries review
   ✓ Input validation testing

2. Broken Authentication
   ✓ JWT validation
   ✓ Session management

3. Sensitive Data Exposure
   ✓ HTTPS/TLS verification
   ✓ Encryption at rest verification

4. XML External Entities (XXE)
   ✓ XML parser configuration review

5. Broken Access Control
   ✓ RLS policy testing
   ✓ Authorization verification

6. Security Misconfiguration
   ✓ Security header verification
   ✓ Default credentials check

7. Cross-Site Scripting (XSS)
   ✓ Input/output encoding review
   ✓ DOM-based XSS testing

8. Insecure Deserialization
   ✓ Dependency scanning

9. Using Components with Known Vulnerabilities
   ✓ npm audit / snyk

10. Insufficient Logging & Monitoring
    ✓ Log review
```

### Security Test Example

```bash
# Run security scan with npm
npm audit

# Run with Snyk
snyk test

# OWASP Dependency Check
dependency-check --project "Gigpai" --scan .

# Penetration Testing (manual)
# - SQL injection attempts
# - XSS payloads
# - CSRF tokens
# - Authentication bypass
```

---

## 7. Test Coverage Goals

```
Frontend:
- Components:     >80%
- Hooks:          >85%
- Utilities:      >90%
- Overall:        >80%

Backend:
- Services:       >85%
- API Routes:     >80%
- Middleware:     >90%
- Overall:        >75%

Integration:
- Critical flows: 100%
- Happy paths:    >90%
```

---

## 8. Test Execution Schedule

### Before Each Commit
```bash
pnpm run lint
pnpm run type-check
pnpm run test:unit
```

### Before Each Pull Request
```bash
pnpm run test
pnpm run test:integration
pnpm run build
```

### Before Deployment
```bash
pnpm run test:e2e
npm audit
snyk test
pnpm run test:performance
```

---

## 9. Testing Tools Stack

```
Frontend:
- Testing Framework: Vitest
- React Testing: React Testing Library
- E2E: Cypress / Playwright
- Component Testing: Storybook

Backend:
- Testing Framework: Jest
- Mocking: vi (Vitest) / jest.mock()
- API Testing: Supertest
- Database: Test containers

Performance:
- Load Testing: k6
- Performance: Lighthouse CI
- Profiling: Node.js profiler

Security:
- Dependency Scanning: npm audit, Snyk
- SAST: SonarQube
- DAST: OWASP ZAP
```

---

## 10. Test Reporting

### CI/CD Report

```bash
# Generate coverage report
pnpm run test:coverage

# Output to reports/
├── coverage/
│   ├── frontend-coverage.html
│   ├── backend-coverage.html
│   └── overall-coverage.json
│
└── test-results/
    ├── unit-tests.xml
    ├── integration-tests.xml
    └── e2e-results.json
```

### Acceptance Criteria for Merge

- ✅ All unit tests pass
- ✅ All integration tests pass
- ✅ Code coverage > threshold
- ✅ No ESLint warnings
- ✅ TypeScript type-check passes
- ✅ 1+ code reviews approved

---

## Document Control

**Version:** 1.0  
**Last Updated:** March 2025  
**Test Framework Versions:** Latest stable
