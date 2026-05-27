# 🏠 Real Estate Lead Conversion Modeling — Moreno Valley, CA

> *Users who save listings are nearly 3x more likely to contact an agent, but most platforms treat every session the same. Here's how behavioral signals can change that.*

---

## 📍 Project Context
Real estate platforms generate large volumes of anonymous session data, but rarely use it to differentiate high-intent users from casual browsers. This project simulates and analyzes user behavior on a Zillow-style platform in the Moreno Valley, CA metro area to predict which users are most likely to contact an agent, thus enabling smarter lead prioritization and product decisions.

- **Goal:** Predict agent contact likelihood from engagement behavior
- **Data:** Simulated dataset of ~26,000 browsing interactions, ~2,100 unique user sessions
- **Business application:** Lead scoring, agent outreach prioritization, product feature development

---

## 🔍 The Business Problem
Real estate agents have limited bandwidth. Without a lead scoring model, follow-up effort is distributed equally across all users including the majority who will never convert. Identifying high-intent users before they leave the platform reduces wasted agent time and increases the probability of capturing motivated buyers at their peak engagement moment.

---

## 🧪 Modeling Approach

**Preprocessing**
- Grouped cookies under user IDs to simulate cross-device behavior
- Engineered session-level features: listings saved, shared, scheduled, session length, distinct cities viewed
- Applied SMOTE to address class imbalance in contact outcomes

**Models Evaluated**

| Model | Recall | Precision | F1 Score |
|-------|--------|-----------|----------|
| Logistic Regression | 0.85 | 0.23 | 0.36 |
| Gradient Boosting | 0.80 | 0.25 | 0.38 |
| Random Forest | 0.49 | 0.39 | 0.43 |

**Why Logistic Regression was selected**

Random Forest has the highest F1 score but the lowest recall (0.49), meaning it misses half of all high-intent users. In real estate 
lead conversion, a missed high-intent lead (false negative) is far more costly than flagging a low-intent user for follow-up (false positive). An agent reaching out to a casual browser wastes a few minutes. Missing a buyer ready to make an offer loses a commission.

Logistic Regression's 0.85 recall was the deciding factor as it correctly identifies 85% of users who will contact an agent, minimizing the higher-cost error. Its interpretability through odds ratios also enables product and marketing teams to act directly on the model's findings without requiring data-science translation.

---

## 📈 Key Findings

**Saving listings is the strongest conversion signal**
Users who save listings are nearly **3x more likely** to contact an agent. This is the single highest-leverage behavioral signal in the dataset and a direct input for UI product decisions.

**Sharing and scheduling compound the signal**
Users who share listings or schedule showings show significantly higher contact rates. These actions represent escalating purchase intent and should trigger immediate agent outreach or retargeting.

**More listings viewed = lower conversion**
Viewing a high number of distinct listings is negatively associated with contacting an agent, which suggests listing fatigue or poor relevance matching. Users who can't find what they're looking for browse more and convert less. This directly motivates improving listing recommendation algorithms to surface relevant properties earlier in the session.

**Geographic signals inform local strategy**
Users viewing Moreno Valley and Perris listings show marginally higher contact rates, suggesting localized agent allocation or city-specific campaigns could improve conversion efficiency.

---

## 💼 Business Recommendations

1. **Implement save-based lead scoring** — flag users who save listings as high-priority leads and trigger same-session agent outreach or retargeting; the 3x conversion lift makes this the highest ROI product change available

2. **Add progressive engagement nudges** — UI prompts encouraging saves and shares convert casual browsers into trackable high-intent signals; A/B test placement and timing

3. **Improve listing relevance** — the negative relationship between listings viewed and conversion rate indicates relevance failure; optimizing recommendation algorithms to reduce session browsing depth should increase overall conversion rate

4. **Deploy model for agent prioritization** — use model scores to rank the follow-up queue daily, concentrating agent bandwidth on the 15% of sessions most likely to convert rather than distributing effort equally across all users

---

## 📁 File Structure
📦zillow-lead-conversion/
├── data/
│   ├── moval-zillow-data.csv
│   └── zillow-dataset-simulation.ipynb
├── notebook/
│   └── moval-zillow-lead-conversion.ipynb
├── executive-summary-zillow.pdf
└── README.md
