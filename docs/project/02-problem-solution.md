# Problema ir Sprendimas

## 🔴 Problema

### Core Problem Statement

**"Turiu 3 miego tracking gadgetus, bet nežinau kuriam tikėti."**

### Detaliau

#### 1. **Fragmentacija**
- Žmonės naudoja kelis gadgetus vienu metu
- Kiekvienas rodo skirtingus skaičius
- Nėra būdo suvienyti duomenų

**Pavyzdys**:
```
Vakar naktį:
- Apple Watch: Sleep Score 78/100 (Good)
- Oura Ring: Readiness 64/100 (Pay Attention)
- Fitbit: Sleep Rating 82/100 (Very Good)

Klausimas: Ar gerai miegojau ar ne? 🤷
```

#### 2. **Skirtingi Algoritmai**
- Kiekvienas gamintojas naudoja savo formulę
- Nėra standarto
- Rezultatai nesutampa net kai matuoja tą patį

#### 3. **Data Silos** (Duomenų Salės)
- Duomenys užrakinti app'uose
- Sunku eksportuoti
- Neįmanoma palyginti istoriškai
- Nėra unified view

#### 4. **Pasitikėjimo Trūkumas**
- Nežinai, kuris gadgetas tikslesnis
- Nėra benchmarko
- Negalai validuoti matavimų

#### 5. **Decision Paralysis** (Sprendimų Paralyžius)
- Per daug informacijos
- Prieštaraujantys duomenys
- Nežinai, ko klausyti
- Neveiksminga

---

## ✅ Sprendimas

### Mūsų Approach

**"One unified sleep score, powered by all your devices."**

### Kaip Veikia

```
[Apple Watch] ─┐
[Oura Ring]   ─┼──> [Sleep Aggregator] ──> [Unified Score: 74/100]
[Fitbit]      ─┘         ↓
                    [Insights & Trends]
```

#### 1. **Data Collection** (Duomenų Rinkimas)
- Prisijungiame prie visų šaltinių per API
- Auto-sync kas naktį
- Suvedame į vieną duomenų bazę

#### 2. **Normalization** (Normalizavimas)
- Konvertuojame skirtingus formatus į bendrą
- Weighted average pagal gadgeto tikslumą
- Outlier detection (pašalinam anomalijas)

#### 3. **Aggregation** (Agregavimas)
- Išskaičiuojame vieningą rodiklį (0-100)
- Atsižvelgiame į:
  - Miego trukmę
  - Deep sleep %
  - REM sleep %
  - Pabudimus
  - HRV (Heart Rate Variability)
  - Respiration rate

#### 4. **Insights** (Įžvalgos)
- Ne tik skaičius, bet ir **kodėl**
- Trendai (gerėja/blogėja)
- Koreliacija su veiksniais (kava, alkoholis, sport)
- Actionable recommendations

---

## 🎯 Unique Value Proposition

### Konkurentų vs Mūsų

| Aspektas | Konkurentai | Sleep Aggregator |
|----------|-------------|------------------|
| **Duomenų šaltiniai** | 1 gadgetas | Visi tavo gadgetai |
| **Metrika** | Propr. formulė | Unified objektyvus rodiklis |
| **Insights** | Paviršutiniški | Deep analytics |
| **Palyginimai** | Nėra | Cross-device validation |
| **Istorija** | Per 1 app | Visi duomenys vienoje vietoje |

### Kodėl Tai Svarbu?

1. **Objektyvumas**
   - Vienas gadgetas gali klysti
   - Keletas kartu = tiksliau

2. **Aiškumas**
   - Vietoj 3 skirtingų skaičių → 1 aiškus atsakymas
   - Mažiau streso, daugiau action

3. **Pasitikėjimas**
   - Matai validation tarp gadgetų
   - Supranti, kuris tikslesnis

4. **Longitudinal Data** (Ilgalaikiai Duomenys)
   - Visi duomenys išlieka, net jei keiti gadgetą
   - Nebeprarandi istorijos

---

## 💪 Kodėl Tai Veiks?

### Market Signals

1. **Gadgetų Proliferacija**
   - 25%+ health-conscious žmonių turi >1 tracker
   - Skaičius auga

2. **Data Ownership Trend**
   - Žmonės nori savo duomenų kontrolės
   - Privacy-first judėjimas
   - Norint išvengti vendor lock-in

3. **AI/ML Brandumas**
   - Technologija jau pakankamai gera
   - APIs accessible
   - Cost efektyvus

4. **Pain Point Validuotas**
   - Reddit r/sleep: 100+ posts apie tai
   - "Which tracker is best?" - top klausimas
   - Žmonės ieško sprendimo

---

## 🚀 Why Now?

### Timing Factors

1. **Tech Enablers**:
   - ✅ Wearables everywhere (Apple Watch Series 10, Oura Gen 4)
   - ✅ Open APIs (Apple Health, Google Fit, Oura API)
   - ✅ Cloud infra pigus (Supabase, Vercel)

2. **Market Readiness**:
   - ✅ Sleep awareness ↑↑↑ (post-pandemic)
   - ✅ Biohacking mainstream
   - ✅ Data literacy ↑

3. **Gap in Market**:
   - ❌ Nėra gero sprendimo dabar
   - ❌ Esami tools per siauri
   - ❌ B2B focus, ne consumer

---

**Status**: Draft v1.0
**Reviewed**: TBD
