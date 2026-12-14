# 🏠 Real Estate Lead Conversion Modeling: Moreno Valley, CA

> *Users who save a listing have about 22x the odds of contacting an agent, but most platforms treat every session the same. Here's how behavioral signals can change that.*

---

# 📍 Project Context

This project simulates and analyzes user behavior on a Zillow-style platform in the Moreno Valley, CA metro area to predict which listing views end in a contact with an agent, enabling smarter lead prioritization.

Goal: Predict agent contact from engagement behavior
Data: Simulated dataset of 26,468 listing views from 500 users (739 cookies) across 2,198 sessions
Note: Saves, shares, and scheduled viewings were simulated as conditional probabilities given contact, so the project validates the modeling workflow and is not evidence about real users.

# 🔍 The Business Problem
Real estate agents have limited bandwidth. Without a lead scoring model, follow-up effort is spread equally across all users, including the majority who will never contact an agent.

# 🧪 Modeling Approach
Preprocessing
- Unit of analysis is the listing view; train/test split by user so no user appears in both
- Features: saved, shared, session length, distinct listings viewed (city tested separately)
- Left out "scheduled" since it happens after the contact (data leakage)
- SMOTE for class imbalance (5% contacts), applied inside each cross-validation fold only
- 10-fold user-grouped cross-validation

Models Evaluated (test set, unseen users)
| Model | Recall | Precision | F1 Score | Test AUC |
|---|---|---|---|---|
| Logistic Regression | 0.76 | 0.23 | 0.35 | 0.83 |
| Gradient Boosting | 0.75 | 0.24 | 0.36 | 0.83 |
| Random Forest | 0.58 | 0.25 | 0.35 | 0.77 |
| Baseline rule (saved or shared) | 0.76 | 0.23 | 0.35 | n/a |

Why Logistic Regression was selected
It matches the best recall and AUC, it generalizes (train AUC 0.85 vs test 0.83, while Random Forest drops from 0.88 to 0.77), and its odds ratios are easy to explain to product and marketing teams. It does not beat the simple "saved or shared" rule on recall or precision. What it adds is a probability for each listing view.

# 📈 Key Findings
- Saving is the strongest signal: adjusted odds ratio 21.7 (95% CI 18.7 to 25.1)
- Sharing is also predictive: odds ratio 8.0 (95% CI 6.7 to 9.5)
- Predicted contact probability: about 1% with no save or share, 22% with a save, 9% with a share, 69% with both
- No evidence that session length, listings viewed, city, price, square footage, or time of day matter (all confidence intervals include 1)
- Random Forest overfit, especially after adding the noise features (train AUC 0.93 vs test 0.77)

# 💼 Recommendations
- Use saves and shares to prioritize agent follow-up, ranked by predicted probability
- A/B test save and share prompts before investing in them, since the data shows an association and not a cause
- With real data, use event timestamps to confirm saves and shares happen before the contact

# ⚠️ Limitations
Simulated data, relationships built in by design; test set is only about 100 users (about 285 contacts), so metrics carry real uncertainty.
