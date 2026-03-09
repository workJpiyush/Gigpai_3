# 11. Environment & DevOps Configuration

**Project:** Gigpai  
**Version:** 1.0  
**Last Updated:** March 2025

---

## 1. Environment Levels

### Development
- **URL:** http://localhost:3000
- **Database:** Supabase Dev Instance
- **API:** http://localhost:3001
- **Data:** Non-prod sample data
- **Secrets:** Local .env file

### Staging
- **URL:** https://staging.gigpai.com
- **Database:** Supabase Staging (separate instance)
- **API:** https://api-staging.gigpai.com
- **Data:** Production-like test data
- **Secrets:** AWS Secrets Manager

### Production
- **URL:** https://gigpai.com
- **Database:** Supabase Production (high-availability)
- **API:** https://api.gigpai.com
- **Data:** Real production data
- **Secrets:** AWS Secrets Manager + HSM (future)

---

## 2. Environment Variables

### Frontend (.env.local)

```bash
# Supabase
VITE_SUPABASE_URL=https://[project-id].supabase.co
VITE_SUPABASE_ANON_KEY=eyJhbGc...

# App Configuration
VITE_APP_URL=http://localhost:3000
VITE_API_URL=http://localhost:3001

# External Services
VITE_MAPBOX_ACCESS_TOKEN=pk_test_...

# Analytics (optional)
VITE_POSTHOG_API_KEY=phc_...
VITE_SENTRY_DSN=https://...

# Feature Flags
VITE_ENABLE_MAP_VIEW=true
VITE_ENABLE_MESSAGING=true
```

### Backend (.env)

```bash
# Supabase
SUPABASE_URL=https://[project-id].supabase.co
SUPABASE_ANON_KEY=eyJhbGc...
SUPABASE_SERVICE_ROLE_KEY=eyJhbGc...
SUPABASE_JWT_SECRET=super-secret-jwt-key

# Google Gemini
GEMINI_API_KEY=AIzaSyAchNNFU3-QjVlxqs4JQLPaYaz5HGXQszA
GEMINI_MODEL=gemini-2.0-flash

# Email Service
SENDGRID_API_KEY=SG.xxxx...
SENDGRID_FROM_EMAIL=noreply@gigpai.com
SENDGRID_FROM_NAME=Gigpai

# AWS (for S3 alternative)
AWS_ACCESS_KEY_ID=AKIA...
AWS_SECRET_ACCESS_KEY=...
AWS_REGION=us-east-1

# Redis
REDIS_URL=redis://localhost:6379

# JWT
JWT_SECRET=your-secret-key
JWT_EXPIRY=3600

# App Config
NODE_ENV=development
PORT=3001
API_URL=http://localhost:3001

# Logging
LOG_LEVEL=debug
SENTRY_DSN=https://...

# Feature Flags
ENABLE_EVALUATION_SYSTEM=true
ENABLE_MATCHING=true
MATCHING_BATCH_SIZE=100
```

---

## 3. Deployment Infrastructure

### Architecture Diagram

```
┌─────────────────────────────────────────────────┐
│           Vercel (Frontend + API)               │
└────────────┬────────────────────────────────────┘
             │
   ┌─────────┴──────────────────┐
   │                            │
┌──▼─────────┐          ┌───────▼──┐
│Frontend    │          │API Routes│
│(React)     │          │(Next.js) │
│Deployment  │          │Functions │
└────────────┘          └───────┬──┘
                               │
   ┌───────────────────────────┴──────────────────┐
   │                                               │
┌──▼──────────┐      ┌──────────────┐      ┌─────▼────┐
│Supabase     │      │SendGrid      │      │Google Gemini    │
│PostgreSQL   │      │Email API     │      │API       │
│Realtime     │      │              │      │GPT-4     │
│Storage      │      │              │      │          │
│Auth         │      │              │      │          │
└─────────────┘      └──────────────┘      └──────────┘

CDN: Vercel Edge Network (Images, CSS, JS)
```

---

## 4. Deployment Pipeline

### GitHub Actions Workflow

```yaml
name: Deploy to Production

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: pnpm/action-setup@v2
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'pnpm'
      
      - name: Install dependencies
        run: pnpm install
      
      - name: Run linting
        run: pnpm run lint
      
      - name: Run type checking
        run: pnpm run type-check
      
      - name: Run tests
        run: pnpm run test
      
      - name: Run E2E tests
        run: pnpm run test:e2e
  
  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: pnpm/action-setup@v2
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'pnpm'
      
      - name: Build
        run: pnpm run build
      
  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v3
      
      - name: Deploy to Vercel
        uses: vercel/action@master
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
          production: true
      
      - name: Run smoke tests
        run: |
          curl -f https://gigpai.com/api/health || exit 1
          curl -f https://gigpai.com/ || exit 1
      
      - name: Notify Slack
        if: always()
        uses: slackapi/slack-github-action@v1
        with:
          webhook-url: ${{ secrets.SLACK_WEBHOOK }}
```

---

## 5. Database Configuration

### Supabase Setup

```bash
# Install Supabase CLI
npm install -g supabase

# Login
supabase login

# Create new project
supabase projects create --name gigpai-prod

# Run migrations
supabase db push

# Seed database
supabase db seed

# Backup
supabase db pull > backup.sql
```

### RLS Policies Checklist

- [x] profiles table: Candidates see own + public profiles
- [x] jobs table: Anyone sees published jobs, creators edit own
- [x] evaluations table: Users see own only
- [x] matches table: Candidates/jobs see relevant matches
- [x] messages table: Users see conversations they participate in

### Backup & Recovery

**Backup Strategy:**
- Automatic daily backups via Supabase
- Point-in-time recovery: 30 days
- Manual backups before major releases

**Recovery Procedure:**
```bash
# Download backup
supabase db pull > backup-$(date +%Y%m%d).sql

# Restore from backup
psql -h [db-host] -d [db-name] -U [user] < backup.sql
```

---

## 6. Monitoring & Logging

### Application Performance Monitoring (APM)

**Tool:** Vercel Analytics + Sentry

```javascript
// Sentry Configuration (frontend & backend)
import * as Sentry from "@sentry/nextjs";

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
  tracesSampleRate: process.env.NODE_ENV === 'production' ? 0.1 : 1.0,
  integrations: [
    new Sentry.Integrations.Http({ traceHttpRequests: true }),
    new Sentry.Integrations.OnUncaughtException(),
  ],
});
```

### Key Metrics to Monitor

- **Frontend:**
  - Page load time (target: <2s)
  - First Contentful Paint (target: <1.5s)
  - Largest Contentful Paint (target: <2.5s)
  - JavaScript bundle size (target: <250KB)
  - Error rate (target: <0.1%)

- **Backend:**
  - API response time (target: <500ms)
  - Database query time (target: <200ms)
  - Error rate (target: <0.5%)
  - Request throughput (target: 1000+ RPS)
  - Memory usage (target: <500MB)

- **Database:**
  - Connection pool usage
  - Query execution time distribution
  - Slow query log
  - Disk usage
  - Replication lag

- **Infrastructure:**
  - Uptime (target: >99.5%)
  - Response time distribution
  - Error rates by endpoint
  - CDN cache hit ratio

### Dashboards

```
Vercel Dashboard:
- Deployment history
- Edge network performance
- Function execution times

Supabase Dashboard:
- Database size
- API usage
- Auth metrics
- Real-time connections

Sentry Dashboard:
- Error trends
- Performance metrics
- Release tracking
```

---

## 7. Alerting Strategy

### Alert Configuration

```
Critical (P0) - Immediate notification:
- Error rate > 5%
- Response time > 5s
- Database down
- API rate limit exceeded

High (P1) - Within 15 minutes:
- Error rate > 2%
- Response time > 2s
- High memory usage (>80%)

Medium (P2) - Within 1 hour:
- Error rate > 0.5%
- Response time > 1s
- Disk usage > 80%

Notification channels:
- PagerDuty (P0-P1)
- Slack #alerts (All)
- Email digest (P2)
```

---

## 8. Security Hardening

### SSL/TLS
- Certificate: Let's Encrypt (auto-renewed via Vercel)
- Protocol: TLS 1.3
- HSTS: Enabled (1 year)

### Security Headers
```
Strict-Transport-Security: max-age=63072000; includeSubDomains
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 1; mode=block
Content-Security-Policy: default-src 'self'
```

### Rate Limiting
```typescript
// 100 requests per minute per user
const rateLimit = require('express-rate-limit');

const limiter = rateLimit({
  windowMs: 1 * 60 * 1000,
  max: 100,
  skip: (req) => req.user?.role === 'admin'
});

app.use('/api/', limiter);
```

### CORS Policy
```typescript
const cors = require('cors');

app.use(cors({
  origin: ['https://gigpai.com', 'https://staging.gigpai.com'],
  credentials: true,
  methods: ['GET', 'POST', 'PUT', 'DELETE'],
  allowedHeaders: ['Content-Type', 'Authorization']
}));
```

---

## 9. Disaster Recovery

### RTO & RPO Targets
- RTO (Recovery Time Objective): < 1 hour
- RPO (Recovery Point Objective): < 15 minutes

### Disaster Recovery Plan

**Level 1: Service Degradation**
- Failover to standby region (automatic)
- Return to normal within 15 minutes

**Level 2: Data Center Failure**
- Restore from backup (point-in-time)
- Recovery time: 30-60 minutes

**Level 3: Regional Failure**
- Activate disaster recovery site
- Manual data sync & verification
- Recovery time: 2-4 hours

---

## 10. Secrets Management

### AWS Secrets Manager

```bash
# Store secret
aws secretsmanager create-secret \
  --name gigpai/prod/database \
  --secret-string '{"host":"...","user":"...","password":"..."}'

# Retrieve secret
aws secretsmanager get-secret-value \
  --secret-id gigpai/prod/database
```

### Secret Rotation
- Database password: Every 90 days
- API keys: Every 180 days
- Service tokens: Every 30 days

---

## Document Control

**Version:** 1.0  
**Last Updated:** March 2025  
**Review Cycle:** Quarterly
