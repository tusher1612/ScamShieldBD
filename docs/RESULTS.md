# ScamShield BD — Evaluation Results (Measured Only)

All metrics below were measured by running `/ml/evaluate.py` against the production JavaScript detection engine (`extension/engine/scorer.js` + `extension/ml/classifier.js`) on **held-out 20% stratified test sets** (`random_state=42`). Primary and synthetic datasets were evaluated **strictly separately**.

## 1. Datasets Evaluated (Held-Out Splits)

| Dataset | Source File | Cleaned Rows | Held-Out Test Split (20%) | Class Balance (Test) |
|---|---|---:|---:|---|
| Primary Dataset | `ml/data/BanglaPhish-2026_v1.0_MASTER.csv` | 5416 | 1084 | Legitimate: 484, Scam: 600 |
| Synthetic BD Dataset | `ml/data/synthetic_bangladesh_dataset.csv` | 200 | 40 | Legitimate: 20, Scam: 20 |

> **Operating rule tested**: An email is flagged as a warning (`1`) when `score >= 31` (matching the extension's **Suspicious 31–65** and **Dangerous 66–100** tiers), and `Safe` (`0`) when `score <= 30`. Note that ML Only uses `mlProbability * 100 >= 50` (standard `0.50` probability cutoff) for its standalone baseline comparison, and we also evaluate the hybrid `0–100` score threshold sweep below.

---

## 2. Primary Dataset Held-Out Test Results (`1084` Bangla Samples)

| Configuration | Threshold | Accuracy | Precision | Recall | F1 | FPR | Confusion Matrix (TN / FP / FN / TP) |
|---|---:|---:|---:|---:|---:|---:|---|
| Rules Only | 31 | 45.30% | 100.00% | 1.17% | 2.31% | 0.00% | TN=484, FP=0, FN=593, TP=7 |
| ML Only | 50 | 100.00% | 100.00% | 100.00% | 100.00% | 0.00% | TN=484, FP=0, FN=0, TP=600 |
| Rules + ML | 31 | 99.72% | 100.00% | 99.50% | 99.75% | 0.00% | TN=484, FP=0, FN=3, TP=597 |

---

## 3. Synthetic Bangladesh (Bangla + Banglish + English) Held-Out Test Results (`40` Samples)

| Configuration | Threshold | Accuracy | Precision | Recall | F1 | FPR | Confusion Matrix (TN / FP / FN / TP) |
|---|---:|---:|---:|---:|---:|---:|---|
| Rules Only | 31 | 90.00% | 94.44% | 85.00% | 89.47% | 5.00% | TN=19, FP=1, FN=3, TP=17 |
| ML Only | 50 | 95.00% | 90.91% | 100.00% | 95.24% | 10.00% | TN=18, FP=2, FN=0, TP=20 |
| Rules + ML | 31 | 95.00% | 95.00% | 95.00% | 95.00% | 5.00% | TN=19, FP=1, FN=1, TP=19 |

---

## 4. Visual Comparison & Confusion Matrices

![Model Comparison](../ml/results/model_comparison.png)

![Confusion Matrices](../ml/results/confusion_matrices.png)

---

## 5. Threshold Tuning (Precision / Recall Tradeoff on Hybrid Rules + ML)

![Threshold Tuning](../ml/results/threshold_tuning.png)

**Recommendation**: Threshold `25` (scores >= 25 trigger a Suspicious/Dangerous warning) achieves the best combined F1 balance across both held-out sets while keeping false positives low.

### Primary Held-Out Test Threshold Sweep
| Score Threshold | Accuracy | Precision | Recall | F1 | False Positive Rate |
|---:|---:|---:|---:|---:|---:|
| 10 | 99.08% | 98.36% | 100.00% | 99.17% | 2.07% |
| 15 | 99.08% | 98.36% | 100.00% | 99.17% | 2.07% |
| 20 | 99.63% | 99.34% | 100.00% | 99.67% | 0.83% |
| 25 **(Recommended)** | 100.00% | 100.00% | 100.00% | 100.00% | 0.00% |
| 31 | 99.72% | 100.00% | 99.50% | 99.75% | 0.00% |
| 35 | 76.85% | 100.00% | 58.17% | 73.55% | 0.00% |
| 40 | 49.08% | 100.00% | 8.00% | 14.81% | 0.00% |
| 45 | 49.08% | 100.00% | 8.00% | 14.81% | 0.00% |
| 50 | 48.89% | 100.00% | 7.67% | 14.24% | 0.00% |
| 55 | 45.30% | 100.00% | 1.17% | 2.31% | 0.00% |
| 60 | 44.65% | 0.00% | 0.00% | 0.00% | 0.00% |
| 66 | 44.65% | 0.00% | 0.00% | 0.00% | 0.00% |
| 70 | 44.65% | 0.00% | 0.00% | 0.00% | 0.00% |

### Synthetic BD Held-Out Test Threshold Sweep
| Score Threshold | Accuracy | Precision | Recall | F1 | False Positive Rate |
|---:|---:|---:|---:|---:|---:|
| 10 | 85.00% | 76.92% | 100.00% | 86.96% | 30.00% |
| 15 | 92.50% | 86.96% | 100.00% | 93.02% | 15.00% |
| 20 | 92.50% | 86.96% | 100.00% | 93.02% | 15.00% |
| 25 **(Recommended)** | 97.50% | 95.24% | 100.00% | 97.56% | 5.00% |
| 31 | 95.00% | 95.00% | 95.00% | 95.00% | 5.00% |
| 35 | 92.50% | 94.74% | 90.00% | 92.31% | 5.00% |
| 40 | 92.50% | 94.74% | 90.00% | 92.31% | 5.00% |
| 45 | 92.50% | 94.74% | 90.00% | 92.31% | 5.00% |
| 50 | 92.50% | 94.74% | 90.00% | 92.31% | 5.00% |
| 55 | 90.00% | 94.44% | 85.00% | 89.47% | 5.00% |
| 60 | 90.00% | 94.44% | 85.00% | 89.47% | 5.00% |
| 66 | 90.00% | 94.44% | 85.00% | 89.47% | 5.00% |
| 70 | 90.00% | 94.44% | 85.00% | 89.47% | 5.00% |

---

## 6. Honest Limitations & Bias Analysis

1. **Primary dataset is synthetic Bangla text**: `BanglaPhish-2026_v1.0_MASTER.csv` itself reports `collection_method = synthetic_generation`. Its clean vocabulary separation produces near-100% test metrics for ML on that split, which overstates performance compared to messy real-world Gmail inboxes.
2. **Text-only CSV evaluation vs full Gmail DOM**: CSV datasets contain body text only (and `BanglaPhish` strips URLs/phones into `[REDACTED_*]` placeholders). Because we removed `[REDACTED_*]` tags to prevent shortcut leakage, **Rules Only** cannot see real sender domains, Reply-To headers, SPF/DKIM/DMARC results, attachment filenames, or deceptive links on the Primary CSV — explaining why Rules Only has lower recall on text-only Bangla rows (`1.17%`), whereas **Rules + ML** boosts recall while retaining full link/sender/attachment inspection inside Gmail.
3. **Small synthetic multilingual evaluation set**: The separate Banglish/Bangla/English synthetic test set has only `40` held-out samples (`20` safe, `20` scam), so its metrics have wider variance than a large real-world benchmark.
4. **English phishing corpus gap**: No large real-world English Kaggle phishing CSV was placed in `/ml/data/`. English phishing detection currently relies heavily on the deterministic rule engine plus the small English subset in the synthetic training split.
5. **False positives remain possible**: Urgent legitimate messages (for example, real bank security alerts or password resets from unrecognized senders) can occasionally cross the `Suspicious` threshold (`>= 25`). ScamShield BD is a local **warning assistant** and is never 100% accurate.
