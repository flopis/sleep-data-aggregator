# System Architecture - Sleep Data Aggregator

**Date**: 2026-02-10
**Quest**: 7/9 - Описание архитектуры

---

## 🏗️ High-Level Architecture

```
┌────────────────────────────────────────────────────────────┐
│                        CLIENT                               │
│  ┌──────────────────────────────────────────────────────┐  │
│  │         Next.js Frontend (React)                     │  │
│  │  - Pages: Dashboard, Settings, History              │  │
│  │  - Components: Charts, DeviceCard, ScoreDisplay     │  │
│  │  - State: React Query + Zustand                     │  │
│  └────────────┬─────────────────────────────────────────┘  │
└───────────────┼────────────────────────────────────────────┘
                │ HTTPS/WSS
┌───────────────▼────────────────────────────────────────────┐
│                    VERCEL EDGE                              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │      Next.js API Routes (Serverless Functions)       │  │
│  │  /api/auth/* - Authentication                        │  │
│  │  /api/devices/* - Device management                  │  │
│  │  /api/sleep/* - Sleep data CRUD                      │  │
│  │  /api/aggregate/* - Score calculation                │  │
│  └─────┬──────┬──────┬─────────┬──────────┬─────────────┘  │
└────────┼──────┼──────┼─────────┼──────────┼────────────────┘
         │      │      │         │          │
    ┌────▼──┐ ┌─▼──┐ ┌▼───┐   ┌─▼──────┐ ┌▼────────┐
    │Supabase│ │Oura│ │Fitbit│  │Apple   │ │ Whoop   │
    │  DB    │ │API │ │ API │  │ Health │ │  API    │
    └────────┘ └────┘ └─────┘  └────────┘ └─────────┘
```

---

## 📊 Data Flow

### **1. Device Connection Flow**

```
User clicks "Connect Oura Ring"
       │
       ▼
Frontend: Redirect to Oura OAuth
       │
       ▼
Oura: User authorizes
       │
       ▼
Oura: Redirects back with auth code
       │
       ▼
Backend: /api/devices/oura/callback
       │
       ├─ Exchange code for access token
       ├─ Encrypt token with AES-256
       ├─ Store in Supabase: devices table
       └─ Start initial sync
              │
              ▼
Backend: /api/sync/oura
       │
       ├─ Fetch last 90 days of sleep data
       ├─ Transform to normalized format
       ├─ Store in sleep_data table
       └─ Trigger aggregation
```

### **2. Daily Sync Flow**

```
Cron job (midnight UTC)
       │
       ▼
/api/cron/sync-all
       │
       ├─ Get all active devices
       ├─ For each device:
       │    │
       │    ├─ Fetch yesterday's data
       │    ├─ Normalize format
       │    └─ Store in DB
       │
       └─ Trigger aggregation for affected dates
              │
              ▼
/api/aggregate/calculate
       │
       ├─ Get all device scores for date
       ├─ Apply normalization algorithm
       ├─ Calculate unified score
       └─ Store in aggregated_scores table
```

### **3. User Views Dashboard**

```
User opens dashboard
       │
       ▼
Frontend: GET /api/sleep/recent
       │
       ▼
Backend:
       ├─ Auth check (Supabase JWT)
       ├─ Query aggregated_scores (last 30 days)
       ├─ Query sleep_data (for breakdown)
       └─ Return JSON
              │
              ▼
Frontend:
       ├─ Display unified score chart
       ├─ Show device breakdown
       └─ Render insights
```

---

## 🗄️ Database Schema

### **users**
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  email TEXT UNIQUE NOT NULL,
  created_at TIMESTAMP DEFAULT NOW(),
  subscription_tier TEXT DEFAULT 'free', -- 'free' | 'premium'
  timezone TEXT DEFAULT 'UTC'
);
```

### **devices**
```sql
CREATE TABLE devices (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  device_type TEXT NOT NULL, -- 'oura' | 'applewatch' | 'fitbit' | 'whoop'
  device_name TEXT,
  credentials_encrypted BYTEA NOT NULL, -- AES-256 encrypted tokens
  last_sync_at TIMESTAMP,
  sync_enabled BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT NOW(),

  UNIQUE(user_id, device_type) -- One device of each type per user
);
```

### **sleep_data**
```sql
CREATE TABLE sleep_data (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  device_id UUID REFERENCES devices(id) ON DELETE CASCADE,
  date DATE NOT NULL,

  -- Raw data from device (JSON)
  raw_data JSONB NOT NULL,

  -- Normalized metrics
  total_sleep_minutes INTEGER,
  deep_sleep_minutes INTEGER,
  rem_sleep_minutes INTEGER,
  light_sleep_minutes INTEGER,
  awakenings_count INTEGER,
  sleep_efficiency DECIMAL(5,2), -- Percentage

  -- Physiological metrics
  avg_hr INTEGER,
  avg_hrv INTEGER,
  avg_respiratory_rate DECIMAL(4,1),
  avg_spo2 INTEGER,

  -- Device-specific score
  device_score DECIMAL(5,2), -- 0-100

  created_at TIMESTAMP DEFAULT NOW(),

  UNIQUE(user_id, device_id, date),
  INDEX idx_user_date (user_id, date),
  INDEX idx_device_date (device_id, date)
);
```

### **aggregated_scores**
```sql
CREATE TABLE aggregated_scores (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  date DATE NOT NULL,

  -- Unified score (0-100)
  unified_score DECIMAL(5,2) NOT NULL,

  -- Breakdown
  device_scores JSONB, -- { "oura": 85, "applewatch": 78, ... }
  num_devices INTEGER,

  -- Algorithm metadata
  algorithm_version TEXT DEFAULT 'v1.0',
  confidence_level DECIMAL(3,2), -- 0-1, based on device agreement

  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),

  UNIQUE(user_id, date),
  INDEX idx_user_date (user_id, date DESC)
);
```

### **experiments** (Future feature)
```sql
CREATE TABLE experiments (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  start_date DATE NOT NULL,
  end_date DATE,
  intervention TEXT, -- "magnesium 400mg before bed"
  notes TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);
```

---

## 🔐 Authentication & Authorization

### **Authentication Flow (Supabase Auth)**

```
1. Sign Up/Login
   User → Frontend → Supabase Auth

2. Get JWT Token
   Supabase → Returns JWT (valid 1 hour)

3. Store in httpOnly Cookie
   Frontend → Set cookie (secure, sameSite)

4. API Requests
   Frontend → Include cookie
   Backend → Verify JWT (Supabase SDK)
   Backend → Check RLS policies
```

### **Row-Level Security (RLS)**

```sql
-- Users can only see their own data
ALTER TABLE sleep_data ENABLE ROW LEVEL SECURITY;

CREATE POLICY select_own_sleep_data ON sleep_data
  FOR SELECT
  USING (auth.uid() = user_id);

CREATE POLICY insert_own_sleep_data ON sleep_data
  FOR INSERT
  WITH CHECK (auth.uid() = user_id);

-- Similar policies for other tables
```

---

## 🔄 Device Integration Architecture

### **Abstract Device Interface**

```typescript
interface DeviceAdapter {
  // OAuth flow
  getAuthUrl(): string;
  exchangeCodeForToken(code: string): Promise<DeviceCredentials>;

  // Data fetching
  fetchSleepData(credentials: DeviceCredentials, startDate: Date, endDate: Date): Promise<RawSleepData[]>;

  // Transformation
  transformToNormalized(raw: any): NormalizedSleepData;
}
```

### **Oura Adapter Example**

```typescript
class OuraAdapter implements DeviceAdapter {
  async fetchSleepData(credentials, startDate, endDate) {
    const response = await fetch(
      `https://api.ouraring.com/v2/usercollection/sleep?start_date=${startDate}`,
      { headers: { Authorization: `Bearer ${credentials.accessToken}` } }
    );

    const data = await response.json();
    return data.data.map(this.transformToNormalized);
  }

  transformToNormalized(raw: OuraSleepData): NormalizedSleepData {
    return {
      date: raw.day,
      totalSleep: raw.total_sleep_duration / 60, // seconds → minutes
      deepSleep: raw.deep_sleep_duration / 60,
      remSleep: raw.rem_sleep_duration / 60,
      lightSleep: raw.light_sleep_duration / 60,
      awakenings: raw.awake_time / 60,
      avgHR: raw.average_heart_rate,
      avgHRV: raw.average_hrv,
      // Device-specific scoring
      deviceScore: this.calculateOuraScore(raw),
    };
  }
}
```

---

## 🧮 Score Aggregation Algorithm

### **Normalization Function**

```typescript
function normalizeMetric(
  value: number,
  min: number,
  max: number,
  inverted: boolean = false
): number {
  // Clamp value
  const clamped = Math.max(min, Math.min(max, value));

  // Normalize to 0-1
  const normalized = (clamped - min) / (max - min);

  // Invert if needed (e.g., awakenings: fewer = better)
  return inverted ? 1 - normalized : normalized;
}
```

### **Device Score Calculation**

```typescript
function calculateDeviceScore(data: NormalizedSleepData): number {
  const weights = {
    totalSleep: 0.30,
    deepSleep: 0.25,
    remSleep: 0.20,
    efficiency: 0.15,
    hrv: 0.10,
  };

  const scores = {
    totalSleep: normalizeMetric(data.totalSleep, 360, 540), // 6-9h
    deepSleep: normalizeMetric(data.deepSleep / data.totalSleep * 100, 15, 25), // 15-25%
    remSleep: normalizeMetric(data.remSleep / data.totalSleep * 100, 20, 30), // 20-30%
    efficiency: normalizeMetric(data.efficiency, 80, 95), // 80-95%
    hrv: data.avgHRV ? normalizeMetric(data.avgHRV, 30, 80) : 0.5, // Default if missing
  };

  // Weighted sum
  const score = Object.entries(weights).reduce((sum, [metric, weight]) => {
    return sum + (scores[metric] * weight * 100);
  }, 0);

  return Math.round(score);
}
```

### **Unified Score Aggregation**

```typescript
function calculateUnifiedScore(deviceScores: DeviceScore[]): number {
  if (deviceScores.length === 0) return 0;
  if (deviceScores.length === 1) return deviceScores[0].score;

  // Device reliability weights (based on research)
  const deviceWeights = {
    oura: 1.2,
    applewatch: 1.0,
    fitbit: 0.9,
    whoop: 1.1,
    garmin: 0.9,
  };

  // Remove outliers (>2 std deviations)
  const scores = deviceScores.map(d => d.score);
  const mean = scores.reduce((a, b) => a + b) / scores.length;
  const stdDev = Math.sqrt(
    scores.reduce((sum, score) => sum + Math.pow(score - mean, 2), 0) / scores.length
  );

  const filtered = deviceScores.filter(d => {
    return Math.abs(d.score - mean) <= 2 * stdDev;
  });

  // Weighted average
  const weightedSum = filtered.reduce((sum, d) => {
    const weight = deviceWeights[d.deviceType] || 1.0;
    return sum + (d.score * weight);
  }, 0);

  const totalWeight = filtered.reduce((sum, d) => {
    return sum + (deviceWeights[d.deviceType] || 1.0);
  }, 0);

  const unifiedScore = Math.round(weightedSum / totalWeight);

  // Calculate confidence (agreement between devices)
  const variance = filtered.reduce((sum, d) => {
    return sum + Math.pow(d.score - unifiedScore, 2);
  }, 0) / filtered.length;

  const confidence = Math.max(0, 1 - (variance / 1000)); // 0-1

  return { score: unifiedScore, confidence };
}
```

---

## ⚡ Performance Optimizations

### **Caching Strategy**

```typescript
// 1. Server-side caching (Redis/Vercel KV)
const cacheKey = `sleep:${userId}:${date}`;
const cached = await kv.get(cacheKey);
if (cached) return cached;

const data = await fetchFromDB();
await kv.set(cacheKey, data, { ex: 3600 }); // 1 hour TTL

// 2. Client-side caching (React Query)
const { data } = useQuery({
  queryKey: ['sleep', userId, dateRange],
  queryFn: fetchSleepData,
  staleTime: 5 * 60 * 1000, // 5 minutes
  cacheTime: 30 * 60 * 1000, // 30 minutes
});
```

### **Database Indexing**

```sql
-- Optimize common queries
CREATE INDEX idx_sleep_user_date ON sleep_data(user_id, date DESC);
CREATE INDEX idx_aggregated_user_date ON aggregated_scores(user_id, date DESC);

-- Partial index for recent data (hot path)
CREATE INDEX idx_recent_sleep ON sleep_data(user_id, date DESC)
  WHERE date > CURRENT_DATE - INTERVAL '90 days';
```

### **API Rate Limiting**

```typescript
// Upstash Rate Limit
import { Ratelimit } from '@upstash/ratelimit';

const ratelimit = new Ratelimit({
  redis: kv,
  limiter: Ratelimit.slidingWindow(100, '1 h'), // 100 requests per hour
});

export async function middleware(req: NextRequest) {
  const ip = req.ip ?? '127.0.0.1';
  const { success } = await ratelimit.limit(ip);

  if (!success) {
    return new Response('Rate limit exceeded', { status: 429 });
  }
}
```

---

## 🔒 Security Architecture

### **Data Encryption**

```typescript
// Encrypt device credentials before storing
import crypto from 'crypto';

const algorithm = 'aes-256-gcm';
const key = Buffer.from(process.env.ENCRYPTION_KEY!, 'hex');

function encrypt(text: string): EncryptedData {
  const iv = crypto.randomBytes(16);
  const cipher = crypto.createCipheriv(algorithm, key, iv);

  let encrypted = cipher.update(text, 'utf8', 'hex');
  encrypted += cipher.final('hex');

  const authTag = cipher.getAuthTag();

  return {
    encrypted,
    iv: iv.toString('hex'),
    authTag: authTag.toString('hex'),
  };
}

function decrypt(data: EncryptedData): string {
  const decipher = crypto.createDecipheriv(
    algorithm,
    key,
    Buffer.from(data.iv, 'hex')
  );

  decipher.setAuthTag(Buffer.from(data.authTag, 'hex'));

  let decrypted = decipher.update(data.encrypted, 'hex', 'utf8');
  decrypted += decipher.final('utf8');

  return decrypted;
}
```

### **Input Validation**

```typescript
import { z } from 'zod';

const addDeviceSchema = z.object({
  deviceType: z.enum(['oura', 'applewatch', 'fitbit', 'whoop']),
  authCode: z.string().min(10),
});

export async function POST(req: Request) {
  const body = await req.json();

  // Validate input
  const result = addDeviceSchema.safeParse(body);
  if (!result.success) {
    return NextResponse.json(
      { error: 'Invalid input', details: result.error },
      { status: 400 }
    );
  }

  // Process...
}
```

---

## 🚀 Deployment Architecture

### **Environments**

```
┌─────────────┬──────────────┬────────────┐
│  Local Dev  │   Preview    │ Production │
├─────────────┼──────────────┼────────────┤
│ localhost   │ Vercel PR    │ Main       │
│ .env.local  │ preview.app  │ app.com    │
│ Local DB    │ Staging DB   │ Prod DB    │
└─────────────┴──────────────┴────────────┘
```

### **CI/CD Pipeline**

```yaml
# .github/workflows/main.yml
name: CI/CD

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
      - run: npm install
      - run: npm run lint
      - run: npm run type-check
      - run: npm test

  deploy:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: amondnet/vercel-action@v20
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.ORG_ID }}
          vercel-project-id: ${{ secrets.PROJECT_ID }}
          vercel-args: '--prod'
```

---

## ✅ Conclusion

### **Architecture Highlights:**

1. ✅ **Scalable**: Serverless + edge functions
2. ✅ **Secure**: Encryption, RLS, rate limiting
3. ✅ **Fast**: Caching, indexes, optimized queries
4. ✅ **Maintainable**: TypeScript, modular design
5. ✅ **Cost-effective**: Pay-per-use serverless

### **Key Design Decisions:**

- **Monorepo**: Frontend + backend in same codebase
- **Serverless-first**: No servers to manage
- **Device abstraction**: Easy to add new devices
- **RLS over custom auth**: Security at DB level
- **Caching layers**: Edge → Server → Database

---

**Next Steps**: Quest 8 - README.md

**Status**: ✅ Quest 7 Complete
