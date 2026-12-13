# ScamShield BD

**Privacy-first scam and phishing warning assistant for Gmail, built for Bangladesh.**

ScamShield BD is a Manifest V3 Chrome extension designed as a Commonwealth Scholarship project to help everyday users—including elderly and non-technical users—spot email scams, fake mobile-banking alerts, and phishing links directly inside Gmail (`mail.google.com`) with **100% on-device processing**.

> **Warning Assistant Notice:** ScamShield BD is a local warning assistant, never presented as 100% accurate. Always verify urgent financial or identity requests directly through official hotlines or websites.

---

## Project Details PDF (Downloadable)

For scholarship reviewers and non-technical readers, a complete formatted summary (overview, live screenshots, architecture, measured evaluation tables, charts, and roadmap) is available as a downloadable PDF:

- **[View Project Details PDF on GitHub](docs/ScamShield_BD_Project_Details.pdf)**
- **[Direct Download: ScamShield_BD_Project_Details.pdf](https://raw.githubusercontent.com/tusher1612/ScamShieldBD/main/docs/ScamShield_BD_Project_Details.pdf)**

---

## The Problem

Phishing and social-engineering scams hit developing digital economies particularly hard. While standard email filters catch many generic English spam campaigns, they frequently miss **Bangladesh-targeted fraud**:
- Fake **bKash, Nagad, Rocket, and Upay** account-block threats and cashback scams
- Fake **DBBL, BRAC Bank, Islami Bank, City Bank, and Sonali Bank** KYC alerts
- Fake **NID, BTRC, NBR/TIN, and Passport** government notices
- Fake work-from-home **job offers** demanding upfront registration fees
- Scams written in **Bangla Unicode** (including zero-width obfuscation) and **Banglish** (Bengali written in English letters, e.g., `"taka jitechen"`, `"PIN den"`, `"verify korun"`)

### Live Extension Screenshots

#### 1. Automatic Bangla bKash Scam Detection Inside Gmail (`100/100 Dangerous • Rules + ML`)
![Live Gmail Bangla Scam Detection](docs/screenshots/gmail-bangla-scam-alert.png)

#### 2. Settings, Accessibility & Local Statistics Dashboard (`chrome.storage.local` Only)
![Settings and Local Statistics Dashboard](docs/screenshots/settings-dashboard.jpg)

#### 3. Optional Online Link Checks (OFF by Default) & Report-a-Scam Helper
![Optional Link Checks and Report Helper](docs/screenshots/settings-report-optin.jpg)

---

## Architecture Overview

![ScamShield BD Architecture Flowchart](docs/architecture.png)

<details>
<summary>Interactive Mermaid Flowchart (GitHub View)</summary>

```mermaid
flowchart TD
  A["Gmail Web (mail.google.com)"] -->|MutationObserver| B["Static DOM Extractor"]
  B -->|Static email data| C["Hybrid Local Engine"]
  C -->|65% weight| D["Modular Rules Engine"]
  C -->|35% weight| E["On-Device ML Model"]
  F["Safe-Sender Allowlist"] -->|Trusted check| C
  G["Optional Opt-In Link Checks"] -.->|URL or domain only| C
  C --> H["Gmail Banner and Red Link Highlights"]
  C --> I["Popup and 14-Sample Offline Demo"]
  C -->|Anonymous counts| J["Options Dashboard and Report Helper"]
```

</details>

---

## Key Features

- **Zero-Click Automatic Gmail Detection**: Debounced `MutationObserver` scans emails within ~1 second, tracks `messageId` to avoid duplicate work, handles rapid SPA navigation, and adapts to Gmail light and dark themes.
- **Modular Hybrid Engine (Rules + On-Device ML)**:
  - **Rules**: Urgency/fear language, prize/lottery bait, PIN/OTP/NID harvesting, static link inspection (mismatched display vs real href, Levenshtein + character-substitution lookalikes like `paypa1`, punycode, raw IPs, suspicious TLDs, shorteners, deep subdomains, non-HTTPS), sender impersonation, SPF/DKIM/DMARC failures, risky/double-extension attachments, Bangladesh-specific rules, and combination bonuses.
  - **Machine Learning**: Offline-trained TF-IDF + Logistic Regression (`extension/ml/model.json`, 219.5 KB, 3,000 n-gram features) running locally in vanilla JavaScript with verified `1e-9` mathematical parity against Python `scikit-learn`.
- **"Why was this flagged?" Educational Panel**: Explains every warning in plain language with a one-line lesson on how to spot the trick yourself.
- **Full Bilingual UI (English / বাংলা)**: Instant toggle across Gmail banners, Popup, Demo Mode, and Settings.
- **Static Link Safety Preview & Red Highlights**: Shows visible text vs real destination in the banner and outlines dangerous links in red inside Gmail without opening them.
- **Offline Demo Mode (14 Samples)**: Built-in presentation sandbox (`popup/demo.html`) working with zero Gmail and zero internet.
- **Safe-Sender Allowlist & Local Stats Dashboard**: Manage trusted domains/emails (protected against SPF/DKIM spoofing) and view anonymous local counts with one-click **Clear All Local Data**.
- **Report-a-Scam Helper**: One-click copyable summary + general Bangladesh reporting contacts (BTRC, bKash, Nagad, DBBL/Rocket, Police Cyber Support).
- **Accessibility**: Large-text & high-contrast mode, color-blind-safe icons (`✓`, `!`, `✕`) with text labels, and keyboard focus indicators.
- **Optional Opt-In Online Checks (OFF by Default)**: Optional URLhaus, user-key Google Safe Browsing, and RDAP domain-age checks sending **only** the URL or bare domain if explicitly enabled by the user.

---

## Installation (Load Unpacked in Chrome)

No build step or external dependencies are required for the extension:

1. Download or clone this repository.
2. Open Chrome and navigate to `chrome://extensions`.
3. Enable **Developer mode** (top-right toggle).
4. Click **Load unpacked** and select the `/extension` folder (`ScamShieldBD/extension`).
5. Open `https://mail.google.com` (refresh if already open) or click the **ScamShield BD** toolbar icon → **Open Demo Mode (14 Samples)**.

---

## Measured Evaluation Results

Evaluated in [ml/evaluate.py](ml/evaluate.py) using the production JavaScript engine on strictly separate 20% held-out stratified splits (`random_state=42`, warning threshold `score >= 31`):

| Dataset (Held-Out Test) | Rules Only F1 | ML Only F1 | Rules + ML F1 | Rules + ML Accuracy | Rules + ML FPR |
|---|---:|---:|---:|---:|---:|
| **Primary Dataset** (`1,084` Bangla rows from `BanglaPhish-2026_v1.0_MASTER.csv`) | `2.31%` | `100.00%` | `99.75%` | `99.72%` | `0.00%` |
| **Synthetic BD Dataset** (`40` Bangla/Banglish/English rows) | `89.47%` | `95.24%` | `95.00%` | `95.00%` | `5.00%` |

Full confusion matrices, precision/recall tradeoffs, charts, and honest bias/limitations are documented in [docs/RESULTS.md](docs/RESULTS.md).

---

## Retraining, Evaluation & Running Tests

```bash
# Run all Node.js unit, parity, lifecycle & doc tests (zero npm dependencies)
node --test tests/*.test.js

# Retrain TF-IDF + Logistic Regression model & export extension/ml/model.json
.venv/bin/python ml/train.py

# Re-run evaluation, threshold tuning, charts & docs/RESULTS.md
.venv/bin/python ml/evaluate.py
```

---

## Privacy Statement & Limitations

- **100% Local by Default**: Email text, subjects, senders, and attachments never leave your browser and are never stored on disk. Read [PRIVACY.md](PRIVACY.md) for full details.
- **Honest Limitations**: The primary Bangla dataset (`BanglaPhish-2026`) is synthetic and redacts URLs/phones; no large real-world English Kaggle phishing CSV was included in `/ml/data/`; and false positives can still occur on urgent legitimate messages.

## Future Work

- Partnerships with Bangladeshi banks/MFS providers and BTRC for verified sender registries
- SMS and messaging-app scam protection (since many Bangladeshi frauds originate via SMS)
- Bangla voice alerts for low-literacy and visually impaired users
- Privacy-preserving community-reported scam pattern database
- Optional sandboxed AI link inspection (with explicit privacy tradeoffs)
