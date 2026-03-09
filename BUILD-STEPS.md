# Build Steps - Gigpai Project

## Project Overview

**Gigpai** is a gig economy platform with AI-powered job matching, resume parsing, and candidate evaluation using Google Gemini API.

---

## Prerequisites Checklist

Before starting, ensure you have:

- [ ] Node.js 20.x LTS installed
- [ ] pnpm (or npm/yarn) installed
- [ ] Git installed and configured
- [ ] InsForge account created at insforge.dev
- [ ] Google Gemini API key obtained
- [ ] VS Code or preferred code editor

---

## Phase 1: Project Foundation

### Step 1: Initialize Monorepo Structure

```bash
# Create project directory
mkdir gigpai
cd gigpai

# Initialize with pnpm
pnpm init

# Install Turborepo
pnpm add -D turbo

# Create workspace config
echo '{"packages": ["packages/*", "apps/*"]}' > pnpm-workspace.yaml
```

### Step 2: Create Directory Structure

```bash
# Create monorepo folders
mkdir -p packages/web/src
mkdir -p packages/api/src
mkdir -p packages/shared/src
mkdir -p packages/design-system/src
mkdir -p packages/database
mkdir -p .github/workflows
```

### Step 3: Set Up Root package.json

```json
{
  "name": "gigpai",
  "private": true,
  "scripts": {
    "dev": "turbo run dev",
    "build": "turbo run build",
    "lint": "turbo run lint",
    "test": "turbo run test"
  },
  "devDependencies": {
    "turbo": "^2.0.0",
    "eslint": "^8.56.0",
    "prettier": "^3.2.5"
  }
}
```

---

## Phase 2: Database Setup (InsForge)

### Step 4: Link to InsForge Project

1. Install InsForge CLI: `npm install -g @insforge/cli`
2. Login: `insforge login`
3. Link to project: `insforge link`
4. Note the `INSFORGE_DB_URL` from project settings

### Step 5: Run Database Migrations

```bash
# Install InsForge CLI
pnpm add -D @insforge/cli

# Login to InsForge
insforge login

# Link to project
insforge link

# Query database directly
insforge db query "SELECT 1"
```

### Step 6: Configure Row Level Security (RLS)

- Enable RLS on all tables
- Create policies for authenticated users
- Test policies in InsForge dashboard

---

## Phase 3: Backend Setup

### Step 7: Create API Package

```bash
# Create packages/api/package.json
cat > packages/api/package.json <<EOF
{
  "name": "@gigpai/api",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  },
  "dependencies": {
    "next": "^14.1.0",
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "@insforge/sdk": "^1.0.0",
    "@google/generative-ai": "^0.2.0",
    "zod": "^3.22.4"
  }
}
EOF
```

### Step 8: Configure Environment Variables

Create `packages/api/.env.local`:

```bash
# InsForge
INSFORGE_PROJECT_ID=c42f7537-cc8e-4ce6-97b8-35e20b4e898a
INSFORGE_DB_URL=postgresql://...

# Google Gemini
GEMINI_API_KEY=AIzaSyAchNNFU3-QjVlxqs4JQLPaYaz5HGXQszA
GEMINI_MODEL=gemini-2.0-flash
```

### Step 9: Implement API Routes

Create essential endpoints:
- `/api/auth/*` - Authentication routes
- `/api/users/*` - User profile routes
- `/api/jobs/*` - Job postings
- `/api/ai/resume-parse` - Gemini resume parsing
- `/api/ai/generate-questions` - Evaluation questions
- `/api/ai/match` - Job-candidate matching

---

## Phase 4: Frontend Setup

### Step 10: Create Web Package

```bash
# Create packages/web/package.json
cat > packages/web/package.json <<EOF
{
  "name": "@gigpai/web",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-router-dom": "^6.22.0",
    "zustand": "^4.5.0",
    "@tanstack/react-query": "^5.24.0",
    "react-hook-form": "^7.51.0",
    "@hookform/resolvers": "^3.3.4",
    "zod": "^3.22.4",
    "tailwindcss": "^3.4.1",
    "framer-motion": "^11.0.8",
    "@insforge/sdk": "^1.0.0"
  }
}
EOF
```

### Step 11: Configure Frontend Environment

Create `packages/web/.env.local`:

```bash
VITE_INSFORGE_URL=https://[project-id].insforge.com
VITE_INSFORGE_ANON_KEY=your_insforge_anon_key
VITE_API_URL=http://localhost:3000
```

### Step 12: Set Up Vite Config

```javascript
// packages/web/vite.config.js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  server: {
    port: 3001,
    proxy: {
      '/api': 'http://localhost:3000'
    }
  }
})
```

### Step 13: Set Up Tailwind CSS

```bash
# Initialize Tailwind
pnpm add -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

Configure `tailwind.config.js`:

```javascript
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}"
  ],
  theme: {
    extend: {
      colors: {
        primary: '#4F46E5',
        secondary: '#10B981'
      }
    }
  },
  plugins: []
}
```

Add to `index.css`:

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

---

## Phase 5: Core Features Implementation

### Step 14: Implement Authentication

1. Set up InsForge Auth provider
2. Create login/signup pages
3. Implement JWT token handling
4. Add protected routes

### Step 15: Build User Profile System

1. Create profile forms
2. Implement resume upload (InsForge Storage)
3. Build profile viewing pages

### Step 16: Integrate Google Gemini AI

```javascript
// packages/api/src/lib/gemini.ts
import { GoogleGenerativeAI } from '@google/generative-ai'

const genAI = new GoogleGenerativeAI(process.env.GEMINI_API_KEY)

export async function parseResume(resumeText: string) {
  const model = genAI.getGenerativeModel({ model: 'gemini-2.0-flash' })
  
  const prompt = `Parse this resume and extract: name, email, skills, experience. 
  Resume: ${resumeText}`
  
  const result = await model.generateContent(prompt)
  return result.response.text()
}
```

### Step 17: Build Job Board

1. Create job listing page
2. Implement job search/filter
3. Build job detail view
4. Add apply functionality

### Step 18: Implement Matching Algorithm

1. Create job-candidate matching endpoint
2. Score resumes against job requirements
3. Build match results UI

---

## Phase 6: Testing & Quality Assurance

### Step 19: Set Up Testing

```bash
# Install testing dependencies
pnpm add -D vitest @testing-library/react @testing-library/jest-dom
```

Configure `vitest.config.js`:

```javascript
import { defineConfig } from 'vitest/config'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
    setupFiles: './src/test/setup.ts'
  }
})
```

### Step 20: Run Tests

```bash
# Run all tests
pnpm test

# Run with coverage
pnpm test --coverage
```

---

## Phase 7: Deployment

### Step 21: Build for Production

```bash
# Build all packages
pnpm build
```

### Step 22: Deploy to Vercel (Frontend + API)

1. Push code to GitHub
2. Connect to Vercel
3. Configure environment variables
4. Deploy

### Step 23: Set Up CI/CD

Create `.github/workflows/ci.yml`:

```yaml
name: CI
on: [push, pull_request]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v2
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'pnpm'
      - run: pnpm install
      - run: pnpm build
      - run: pnpm test
```

---

## Quick Start Commands

```bash
# Clone and setup
git clone https://github.com/your-org/gigpai.git
cd gigpai
pnpm install

# Development
pnpm dev

# Build
pnpm build

# Test
pnpm test
```

---

## Environment Summary

| Variable | Development | Production |
|----------|-------------|------------|
| `INSFORGE_URL` | Dev instance | Prod instance |
| `API_URL` | localhost:3000 | api.gigpai.com |
| `GEMINI_API_KEY` | Test key | Production key |

---

## Next Steps After Build

1. Configure custom domain
2. Set up monitoring (Sentry)
3. Add analytics (PostHog)
4. Enable SSL/HTTPS
5. Set up backup strategy
