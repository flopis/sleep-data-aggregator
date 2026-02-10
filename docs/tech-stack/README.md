# Tech Stack - Sleep Data Aggregator

**Date**: 2026-02-10
**Quest**: 6/9 - Выбор инструментов

---

## 🎯 Architecture Overview

```
┌─────────────┐
│   User      │
└──────┬──────┘
       │
┌──────▼──────────────────────────────────────┐
│         Frontend (Next.js)                   │
│  - Web App (responsive)                      │
│  - Dashboard, Charts, Settings               │
└──────┬──────────────────────────────────────┘
       │
┌──────▼──────────────────────────────────────┐
│         Backend API (Next.js API Routes)     │
│  - Authentication                            │
│  - Data aggregation                          │
│  - Normalization algorithms                  │
└──────┬──────────────────────────────────────┘
       │
       ├────────┬────────┬────────┬────────┐
       │        │        │        │        │
   ┌───▼──┐ ┌──▼───┐ ┌──▼───┐ ┌──▼───┐ ┌──▼─────┐
   │Apple │ │Oura  │ │Fitbit│ │Whoop │ │ Others │
   │Health│ │ API  │ │ API  │ │ API  │ │  APIs  │
   └──────┘ └──────┘ └──────┘ └──────┘ └────────┘
```

---

## 🏗️ Tech Stack Decision

### **Frontend**

#### ✅ **Next.js 15** (App Router)
**Why:**
- ✅ React framework with SSR/SSG
- ✅ API routes built-in (no separate backend)
- ✅ Fast development
- ✅ Great SEO
- ✅ Vercel deployment (easy)

**Alternatives Considered:**
- ❌ React SPA: No SSR, worse SEO
- ❌ Vue/Nuxt: Smaller ecosystem
- ❌ Svelte: Less mature for complex apps

#### ✅ **TypeScript**
**Why:**
- ✅ Type safety (critical for health data)
- ✅ Better DX (developer experience)
- ✅ Catches bugs early

#### ✅ **Tailwind CSS**
**Why:**
- ✅ Rapid development
- ✅ Consistent design system
- ✅ Small bundle size
- ✅ Dark mode support

**UI Components:**
- **shadcn/ui** - Beautiful, accessible components
- **Recharts** - Data visualization
- **React Hook Form** - Forms
- **Zod** - Validation

---

### **Backend**

#### ✅ **Next.js API Routes**
**Why:**
- ✅ Same codebase as frontend
- ✅ No CORS issues
- ✅ Easy deployment
- ✅ Serverless-friendly

**Alternatives Considered:**
- ❌ Express.js: Separate deployment
- ❌ NestJS: Overkill for MVP
- ❌ Fastify: Learning curve

---

### **Database**

#### ✅ **Supabase** (PostgreSQL)
**Why:**
- ✅ Postgres (reliable, powerful)
- ✅ Built-in auth
- ✅ Real-time subscriptions
- ✅ Row-level security (RLS)
- ✅ Free tier generous
- ✅ Easy scaling

**Schema:**
```sql
users (id, email, created_at)
devices (id, user_id, type, credentials_encrypted)
sleep_data (id, user_id, device_id, date, raw_data_json, normalized_score)
aggregated_scores (id, user_id, date, unified_score, algorithm_version)
```

**Alternatives Considered:**
- ❌ MongoDB: Not ideal for structured health data
- ❌ Firebase: Vendor lock-in, expensive at scale
- ❌ MySQL: Less features than Postgres

---

### **Authentication**

#### ✅ **Supabase Auth**
**Why:**
- ✅ Built-in with Supabase
- ✅ Email/password + OAuth
- ✅ JWT tokens
- ✅ Row-level security

**Providers:**
- Email/Password (MVP)
- Google OAuth (future)
- Apple Sign In (future)

---

### **Device Integrations**

#### ✅ **Apple HealthKit** (iOS)
**SDK:** `react-native-health` or web export
**Data:** Sleep stages, HRV, heart rate
**Authentication:** HealthKit permissions

#### ✅ **Oura API v2**
**Endpoint:** `https://api.ouraring.com/v2/`
**Authentication:** Personal Access Token + OAuth
**Data:** Sleep, readiness, activity

#### ✅ **Fitbit Web API**
**Endpoint:** `https://api.fitbit.com/`
**Authentication:** OAuth 2.0
**Data:** Sleep stages, heart rate, SpO2

#### ✅ **Whoop API** (if available)
**Status:** API in beta (limited access)
**Fallback:** Manual CSV import

#### ✅ **Garmin Connect API**
**Authentication:** OAuth 1.0
**Data:** Sleep, stress, body battery

---

### **Data Processing**

#### ✅ **Normalization Algorithm**

**Step 1: Collect Raw Data**
```typescript
interface RawSleepData {
  deviceId: string;
  date: string;
  totalSleep: number; // minutes
  deepSleep: number;
  remSleep: number;
  lightSleep: number;
  awakenings: number;
  hrv: number | null;
  restingHR: number | null;
}
```

**Step 2: Normalize to 0-100 Scale**
```typescript
function calculateDeviceScore(data: RawSleepData): number {
  const weights = {
    totalSleep: 0.3,
    deepSleep: 0.25,
    remSleep: 0.20,
    awakenings: 0.15,
    hrv: 0.10,
  };

  // Normalize each metric
  const scores = {
    totalSleep: normalize(data.totalSleep, 360, 540), // 6-9h ideal
    deepSleep: normalize(data.deepSleep / data.totalSleep, 0.15, 0.25),
    remSleep: normalize(data.remSleep / data.totalSleep, 0.20, 0.30),
    awakenings: normalize(data.awakenings, 5, 0, true), // Fewer = better
    hrv: data.hrv ? normalize(data.hrv, 30, 80) : 50, // Default if missing
  };

  // Weighted average
  return Object.entries(weights).reduce((sum, [key, weight]) => {
    return sum + (scores[key] * weight);
  }, 0);
}
```

**Step 3: Aggregate Multiple Devices**
```typescript
function unifiedScore(deviceScores: number[]): number {
  // Weighted average based on device confidence
  const deviceWeights = {
    oura: 1.2,      // Generally most accurate
    appleWatch: 1.0,
    fitbit: 0.9,
    whoop: 1.1,
  };

  // Remove outliers (> 2 std dev)
  const filtered = removeOutliers(deviceScores);

  // Weighted average
  return weightedAverage(filtered, deviceWeights);
}
```

---

### **Hosting & Deployment**

#### ✅ **Vercel**
**Why:**
- ✅ Next.js optimized
- ✅ Automatic deployments (Git push)
- ✅ Edge functions
- ✅ Free tier generous
- ✅ Great DX

**Alternatives:**
- ❌ AWS: Too complex for MVP
- ❌ Railway: Less mature
- ❌ Netlify: Not ideal for Next.js

---

### **Analytics & Monitoring**

#### ✅ **Vercel Analytics**
**Why:**
- ✅ Built-in, no setup
- ✅ Web vitals
- ✅ Free tier

#### ✅ **Sentry** (Error Tracking)
**Why:**
- ✅ Best error tracking
- ✅ Source maps support
- ✅ Free tier: 5k errors/month

#### ✅ **Mixpanel** (Product Analytics)
**Why:**
- ✅ User behavior tracking
- ✅ Cohort analysis
- ✅ Free tier: 100k events/month

---

### **AI/ML (Future)**

#### 🔮 **OpenAI API** (Insights Generation)
**Use Cases:**
- Generate personalized sleep recommendations
- Explain score changes
- Answer user questions about sleep data

#### 🔮 **TensorFlow.js** (Client-side ML)
**Use Cases:**
- Anomaly detection
- Pattern recognition
- Sleep quality predictions

---

## 📦 NPM Packages

### **Core Dependencies:**
```json
{
  "dependencies": {
    "next": "^15.0.0",
    "react": "^19.0.0",
    "typescript": "^5.3.0",
    "@supabase/supabase-js": "^2.38.0",
    "@supabase/auth-helpers-nextjs": "^0.8.0",
    "zod": "^3.22.0",
    "recharts": "^2.10.0",
    "date-fns": "^3.0.0",
    "tailwindcss": "^3.4.0",
    "shadcn-ui": "latest"
  },
  "devDependencies": {
    "@types/node": "^20.0.0",
    "@types/react": "^19.0.0",
    "prettier": "^3.1.0",
    "eslint": "^8.56.0"
  }
}
```

### **Device Integration SDKs:**
```json
{
  "dependencies": {
    "axios": "^1.6.0",        // HTTP requests
    "qs": "^6.11.0",          // Query string handling
    "oauth": "^0.10.0",       // OAuth 1.0 (Garmin)
    "simple-oauth2": "^5.0.0" // OAuth 2.0 (Fitbit, Oura)
  }
}
```

---

## 🔒 Security

### **Environment Variables**
```bash
# Supabase
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=

# Device APIs
OURA_CLIENT_ID=
OURA_CLIENT_SECRET=
FITBIT_CLIENT_ID=
FITBIT_CLIENT_SECRET=

# Encryption
ENCRYPTION_KEY= # For device credentials

# Analytics
SENTRY_DSN=
MIXPANEL_TOKEN=
```

### **Data Encryption**
- ✅ Device credentials encrypted at rest
- ✅ HTTPS everywhere
- ✅ JWT tokens for auth
- ✅ Row-level security in Supabase

---

## 🚀 Development Workflow

### **Local Development:**
```bash
git clone https://github.com/flopis/aigarage-project.git
cd aigarage-project
npm install
cp .env.example .env.local
# Fill in environment variables
npm run dev
# Open http://localhost:3000
```

### **Deployment:**
```bash
git push origin main
# Vercel auto-deploys
# Check: https://sleep-aggregator.vercel.app
```

### **Database Migrations:**
```bash
# Supabase CLI
supabase migration new create_tables
supabase db push
```

---

## 📊 Performance Goals

### **Targets:**
- ⚡ Page load: <2s (LCP)
- ⚡ Time to interactive: <3s (TTI)
- ⚡ API response: <500ms (p95)
- ⚡ Data sync: <10s (all devices)

### **Optimization Strategies:**
- ✅ Server-side rendering (Next.js)
- ✅ Image optimization (next/image)
- ✅ Code splitting (dynamic imports)
- ✅ Edge caching (Vercel Edge)
- ✅ Database indexing (Postgres)

---

## 💰 Cost Estimate (MVP)

| Service | Plan | Cost/Month |
|---------|------|------------|
| Vercel | Hobby | $0 |
| Supabase | Free | $0 |
| Sentry | Free | $0 |
| Mixpanel | Free | $0 |
| Domain | .com | $1 |
| **Total** | | **$1/mo** |

**Scaling Costs** (at 10k users):
- Vercel Pro: $20/mo
- Supabase Pro: $25/mo
- Total: ~$45/mo

**Revenue** (at 10k users, 5% paid):
- 500 paid × $15 = **$7,500/mo**
- **Profit**: $7,455/mo 💰

---

## ✅ Conclusion

### **Tech Stack Summary:**

**Frontend:** Next.js 15 + TypeScript + Tailwind
**Backend:** Next.js API Routes + Supabase
**Database:** PostgreSQL (Supabase)
**Auth:** Supabase Auth
**Hosting:** Vercel
**Monitoring:** Sentry + Mixpanel

### **Why This Stack:**
1. ✅ Fast development (Next.js ecosystem)
2. ✅ Low cost ($1/mo MVP)
3. ✅ Scales easily (Vercel + Supabase)
4. ✅ Great DX (TypeScript, hot reload)
5. ✅ Modern & maintainable

---

**Next Steps**: Quest 7 - Архитектура (Architecture Design)

**Status**: ✅ Quest 6 Complete
