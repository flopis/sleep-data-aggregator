# Sleep Data Aggregator

> **Сводит данные о сне с разных гаджетов в один объективный показатель**

Unified sleep tracking across all your wearable devices - Apple Watch, Oura Ring, Fitbit, Whoop, and more.

---

## 🎯 The Problem

You have multiple sleep trackers, but:
- **Apple Watch** says you slept great (82/100)
- **Oura Ring** says pay attention (67/100)
- **Fitbit** says good sleep (78/100)

**Which one do you trust?** 🤷

---

## ✅ The Solution

**Sleep Data Aggregator** combines data from ALL your devices into:
- ✅ **One unified score** (0-100)
- ✅ **Cross-validation** between devices
- ✅ **Historical trends** across all trackers
- ✅ **Your data, your control** - full export

---

## 🚀 Features

### MVP (v1.0) - First 3 Months

- [x] **Multi-device integration**
  - Apple Health (Apple Watch)
  - Oura Ring API
  - Fitbit API
  - Manual CSV import

- [x] **Unified Sleep Score**
  - Weighted algorithm combining all devices
  - Accounts for: sleep duration, deep/REM%, HRV, awakenings
  - Outlier detection and removal

- [x] **Dashboard**
  - Today's unified score
  - 7-day and 30-day trends
  - Device breakdown comparison

- [x] **Data Ownership**
  - Export to CSV
  - Full data portability

### Post-MVP (v2.0+)

- [ ] Mobile app (iOS/Android)
- [ ] AI-powered insights
- [ ] Correlation analysis (sleep vs exercise/diet)
- [ ] More integrations (Garmin, Whoop, Eight Sleep)
- [ ] Experiment tracking

---

## 🏗️ Tech Stack

**Frontend:**
- Next.js 15 (App Router)
- TypeScript
- Tailwind CSS + shadcn/ui
- Recharts (data visualization)

**Backend:**
- Next.js API Routes (serverless)
- Supabase (PostgreSQL + Auth)
- Device APIs (Oura, Fitbit, Apple HealthKit)

**Hosting:**
- Vercel (edge functions)
- Supabase (database)

**Cost:** $1/mo (MVP), scales to $45/mo at 10k users

---

## 📁 Project Structure

```
aigarage-project/
├── docs/
│   ├── project/          # Project overview, features
│   ├── audience/         # User personas
│   ├── competitors/      # Market analysis
│   ├── tech-stack/       # Technology choices
│   └── architecture/     # System design
├── frontend/             # (TBD - development phase)
└── README.md             # This file
```

---

## 🎯 Target Audience

1. **Multi-Device Power Users** (500k-1M market) - $15-25/mo
2. **Biohackers & Optimizers** (200k-500k market) - $20-50/mo
3. **Health Beginners** (10M+ market) - $0-5/mo

---

## 📊 Market Opportunity

**Revenue Potential** (5% conversion @ $15/mo):
- Year 1: 10k users → **$90k/year**
- Year 2: 50k users → **$450k/year**
- Year 3: 200k users → **$1.8M/year**

---

## 🚀 Development Roadmap

### **Week 1: Documentation** ✅ COMPLETE (9/9)
- [x] GitHub repository
- [x] Project description
- [x] Audience research
- [x] Competitor analysis
- [x] Tech stack
- [x] Architecture
- [x] README.md
- [x] **Submit for review** → [View Results](AI-GARAGE-REPORT-RU.md)

### **Weeks 2-12: Development & Launch**
- Weeks 2-4: MVP Development
- Weeks 5-8: Feature Completion
- Weeks 9-12: Testing & Launch

---

## 📖 Documentation

- [Project Overview](docs/project/01-project-overview.md)
- [Tech Stack](docs/tech-stack/README.md)
- [Architecture](docs/architecture/README.md)
- [Competitor Analysis](docs/competitors/README.md)
- [Target Audience](docs/audience/README.md)

---

## 📊 Current Status

**Week**: 1/12 ✅ COMPLETE
**Progress**: 9/9 quests (100%)
**Deliverable**: [Week 1 Complete Report](WEEK1-COMPLETE.md) | [Russian Report](AI-GARAGE-REPORT-RU.md)
**Next**: Week 2 - Start Development

---

## 🙏 Credits

- **AI Garage** - Course framework
- **Claude (Anthropic)** - Documentation co-author
- **Created by**: flopis (vaidas.vaznys@gmail.com)
- **Date**: 2026-02-10

---

**Built with ❤️ for biohackers who can't decide which sleep tracker to trust**
