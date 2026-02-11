# Sleep Data Aggregator - Project Guide (CLAUDE.md)

This file is the "Project DNA" for AI agents. It contains essential context, rules, and commands for the Sleep Data Aggregator project.

## Project Vision

**Sleep Data Aggregator** unifies sleep tracking data from multiple wearable devices (Apple Watch, Oura Ring, Fitbit, Whoop) into a single objective score (0-100).

**Problem**: Users have 3+ sleep trackers with conflicting scores → don't know which to trust.
**Solution**: Multi-device aggregation with cross-validation, weighted scoring, and outlier detection.

**Target Market**: 22.5M users (biohackers, multi-device owners)
**Revenue Potential**: $1.8M/year by Year 3 (5% conversion @ $15/mo)

## Core Tech Stack

- **Frontend**: Next.js 15 (App Router), TypeScript, Tailwind CSS, shadcn/ui, Recharts
- **Backend**: Next.js API Routes (serverless)
- **Database**: Supabase (PostgreSQL + Auth + RLS)
- **Hosting**: Vercel (edge functions) + Supabase
- **Device APIs**:
  - Apple HealthKit (iOS native/export)
  - Oura API v2 (OAuth 2.0)
  - Fitbit Web API (OAuth 2.0)
  - Whoop API (manual CSV fallback)
  - Garmin Connect API (OAuth 1.0)

## Project Structure

```
aigarage-project/
├── docs/
│   ├── project/          # Project overview, problem-solution, features
│   ├── audience/         # User personas (Data Dave, Biohacker Bella, Newbie Nick)
│   ├── competitors/      # Market analysis (AutoSleep, Sleep Cycle, Pillow)
│   ├── tech-stack/       # Technology choices & normalization algorithms
│   └── architecture/     # System design, DB schema, security, performance
├── frontend/             # (TBD - Week 2 development)
│   ├── src/
│   │   ├── app/          # Next.js App Router
│   │   ├── lib/          # Utilities (supabase, device adapters)
│   │   └── components/   # UI components (shadcn/ui)
├── supabase/             # (TBD - DB migrations)
├── README.md             # Project overview (public-facing)
├── CLAUDE.md             # This file (AI agent guide)
├── AI-GARAGE-REPORT-RU.md # Week 1 completion report (Russian)
└── WEEK1-COMPLETE.md     # Week 1 completion report (English)
```

## Database Schema

**Reference**: `docs/architecture/README.md`

### Tables:
```sql
-- Users
users (
  id UUID PRIMARY KEY,
  email TEXT UNIQUE,
  created_at TIMESTAMP,
  settings JSONB
)

-- Connected Devices
devices (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  device_type TEXT, -- 'oura' | 'apple_watch' | 'fitbit' | 'whoop' | 'garmin'
  credentials_encrypted TEXT, -- AES-256 encrypted OAuth tokens
  last_sync TIMESTAMP,
  is_active BOOLEAN
)

-- Raw Sleep Data
sleep_data (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  device_id UUID REFERENCES devices(id),
  date DATE,
  raw_data JSONB, -- Device-specific format
  normalized_score FLOAT, -- 0-100
  created_at TIMESTAMP
)

-- Aggregated Unified Scores
aggregated_scores (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  date DATE,
  unified_score FLOAT, -- 0-100 (final score)
  device_scores JSONB, -- Individual device scores
  algorithm_version TEXT, -- e.g., 'v1.0'
  created_at TIMESTAMP,
  UNIQUE(user_id, date)
)
```

### Row-Level Security (RLS):
- Users can only access their own data
- Policy: `user_id = auth.uid()`

## Normalization Algorithm

**Reference**: `docs/tech-stack/README.md` & `docs/architecture/README.md`

### Step 1: Normalize Device Data (0-100)
```typescript
interface RawSleepData {
  totalSleep: number;    // minutes
  deepSleep: number;     // minutes
  remSleep: number;      // minutes
  awakenings: number;
  hrv?: number;          // ms
  restingHR?: number;    // bpm
}

function calculateDeviceScore(data: RawSleepData): number {
  const weights = {
    totalSleep: 0.30,   // 6-9h ideal
    deepSleep: 0.25,    // 15-25% of total
    remSleep: 0.20,     // 20-30% of total
    awakenings: 0.15,   // fewer = better
    hrv: 0.10,          // 30-80ms ideal
  };

  const scores = {
    totalSleep: normalize(data.totalSleep, 360, 540),
    deepSleep: normalize(data.deepSleep / data.totalSleep, 0.15, 0.25),
    remSleep: normalize(data.remSleep / data.totalSleep, 0.20, 0.30),
    awakenings: normalize(data.awakenings, 5, 0, true), // inverted
    hrv: data.hrv ? normalize(data.hrv, 30, 80) : 50,
  };

  return weightedAverage(scores, weights);
}
```

### Step 2: Aggregate Multiple Devices
```typescript
function calculateUnifiedScore(deviceScores: DeviceScore[]): number {
  const deviceWeights = {
    oura: 1.2,         // Generally most accurate
    applewatch: 1.0,
    fitbit: 0.9,
    whoop: 1.1,
    garmin: 0.95,
  };

  // Remove outliers (> 2 std deviations)
  const filtered = removeOutliers(deviceScores);

  // Weighted average
  return weightedAverage(filtered, deviceWeights);
}
```

## Device Integration Pattern

**Use Adapter Pattern** for each device type:

```typescript
// lib/adapters/base.ts
interface DeviceAdapter {
  authenticate(credentials: Credentials): Promise<void>;
  fetchSleepData(date: Date): Promise<RawSleepData>;
  normalizeData(raw: any): RawSleepData;
}

// lib/adapters/oura.ts
class OuraAdapter implements DeviceAdapter {
  async authenticate(credentials) { /* OAuth 2.0 */ }
  async fetchSleepData(date) { /* GET /v2/usercollection/sleep */ }
  normalizeData(raw) { /* Convert Oura format to RawSleepData */ }
}

// Similar for Fitbit, Apple Watch, Whoop, Garmin
```

## Security Standards

**Reference**: `docs/architecture/README.md`

### Encryption:
- Device credentials: **AES-256** encryption at rest
- API keys: Stored in **Vercel environment variables**
- HTTPS only (enforced)

### Authentication:
- Supabase Auth (JWT tokens)
- Row-Level Security (RLS) policies
- No API calls without valid `auth.uid()`

### Rate Limiting:
- Device API sync: Max 1/hour per device
- Dashboard refresh: Max 10/min per user
- Data export: Max 1/day per user

### SSRF Protection:
- Validate device API endpoints
- Whitelist: `api.ouraring.com`, `api.fitbit.com`, `developer.apple.com`
- Block: localhost, private IPs, metadata endpoints

## Development Workflow

### Week 1: ✅ Documentation (COMPLETE)
- GitHub repo created: `https://github.com/flopis/aigarage-project`
- 4,200+ lines of documentation
- Architecture designed
- Database schema ready

### Week 2-4: MVP Development (NEXT)
1. **Setup**:
   ```bash
   cd /Users/vaidasvaznys/Projects/aigarage-project
   npx create-next-app@latest frontend --typescript --tailwind --app
   cd frontend
   npm install @supabase/supabase-js @supabase/auth-helpers-nextjs zod recharts
   ```

2. **Supabase**:
   - Create project at supabase.com
   - Run SQL from `docs/architecture/README.md`
   - Configure RLS policies

3. **Auth**:
   - Implement Supabase Auth (email/password)
   - Protected routes with middleware

4. **Device Integration**:
   - Start with Oura API (easiest OAuth)
   - Build adapter pattern
   - Test with mock data

5. **Dashboard**:
   - Today's unified score
   - 7-day trend chart (Recharts)
   - Device comparison

### Week 5-8: Feature Completion
- Fitbit API integration
- Apple Health CSV import
- Data export (CSV)
- Settings page

### Week 9-12: Testing & Launch
- Unit tests (Vitest)
- E2E tests (Playwright)
- Performance optimization
- Deploy to Vercel

## Common Commands

```bash
# Development
npm run dev              # Start Next.js dev server (localhost:3000)
npm run build            # Build production bundle
npm run lint             # ESLint check

# Supabase
supabase init            # Initialize Supabase locally
supabase db reset        # Reset local database
supabase migration new   # Create new migration

# Testing (future)
npm test                 # Run Vitest unit tests
npm run e2e              # Run Playwright E2E tests

# Git
git add .
git commit -m "description"
git push origin main
```

## Coding Standards

### Language:
- **Code**: English (variables, functions, comments)
- **Comments**: **Lithuanian** (lietuviškai) - for developer notes
- **User-facing text**: English (UI labels, error messages)

### TypeScript:
- Strict mode enabled
- No `any` types (use `unknown` if necessary)
- Explicit return types for functions

### Components:
- Functional components (React hooks)
- Server Components by default (Next.js 15)
- Client Components only when needed (`'use client'`)

### Styling:
- Tailwind CSS utility classes
- shadcn/ui components (consistent design)
- Dark mode support (future)

### File Naming:
- Components: `PascalCase.tsx`
- Utilities: `camelCase.ts`
- API routes: `route.ts` (Next.js App Router)

## Key Documentation Files

**Must read before making changes:**

1. **Architecture**: `docs/architecture/README.md`
   - Complete system design
   - Database schema (copy-paste ready)
   - Normalization algorithms
   - Security model

2. **Tech Stack**: `docs/tech-stack/README.md`
   - Technology choices & rationale
   - NPM packages list
   - Device API endpoints
   - Cost estimates

3. **Target Audience**: `docs/audience/README.md`
   - User personas (know who you're building for)
   - Pain points
   - Feature priorities

4. **Competitors**: `docs/competitors/README.md`
   - Market gaps
   - Competitive advantages
   - Pricing strategy

## Performance Goals

- **Page load**: <2s (LCP)
- **Time to interactive**: <3s (TTI)
- **API response**: <500ms (p95)
- **Data sync**: <10s (all devices)
- **Score calculation**: <5s (aggregation)

## Cost Targets

- **MVP**: $1/mo (Vercel Hobby + Supabase Free)
- **10k users**: $45/mo (Vercel Pro $20 + Supabase Pro $25)
- **Revenue @ 10k users**: $7,500/mo (500 paid @ $15/mo)

## Git Repository

- **GitHub**: `https://github.com/flopis/aigarage-project` (private)
- **Branch**: `main`
- **Email**: vaidas.vaznys@gmail.com
- **Username**: flopis

## Current Status

**Week**: 1/12 ✅ COMPLETE
**Progress**: 9/9 quests (100%)
**Next**: Week 2 - Start Development
**Confidence**: 🟢 HIGH - Ready to build!

## AI Agent Instructions

When working on this project:

1. **Always read** this file first to understand context
2. **Reference** `docs/architecture/README.md` for technical decisions
3. **Follow** the Adapter Pattern for device integrations
4. **Use** TypeScript strict mode (no `any`)
5. **Implement** RLS policies for all database tables
6. **Encrypt** device credentials with AES-256
7. **Test** with mock data before hitting real device APIs
8. **Document** new features in relevant `/docs` files
9. **Commit** incrementally with clear messages
10. **Ask** if unsure about architectural decisions

## Quick Reference

- **Main language**: TypeScript (strict)
- **Framework**: Next.js 15 (App Router)
- **Database**: Supabase (PostgreSQL)
- **Auth**: Supabase Auth (JWT)
- **Styling**: Tailwind CSS + shadcn/ui
- **Charts**: Recharts
- **Validation**: Zod
- **Deployment**: Vercel
- **Unified Score**: 0-100 (weighted average, outlier detection)
- **Device weights**: Oura 1.2, Whoop 1.1, Apple 1.0, Fitbit 0.9

---

**Last Updated**: 2026-02-11
**Created by**: flopis (vaidas.vaznys@gmail.com)
**AI Garage Course**: Week 1 Complete
