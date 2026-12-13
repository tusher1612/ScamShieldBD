# ScamShield BD — 5-Slide Presentation Outline (Commonwealth Scholarship)

## Slide 1: The Problem — Phishing Blind Spots in Bangladesh
- Rapid growth of digital payments (bKash, Nagad, Rocket, Upay), online banking, and government portals (NID, BTRC, NBR/TIN, e-Passport) has brought millions of first-time internet users online.
- Standard global spam filters catch English bulk mail, but **frequently miss Bangladesh-specific social engineering**:
  - Account-suspension threats in **Bangla Unicode** (`"আপনার একাউন্ট বন্ধ হয়ে যাবে"`) and **Banglish** (`"taka jitechen"`, `"PIN den"`, `"verify korun"`).
  - Impersonation of MFS wallets, local banks (DBBL, BRAC Bank), fake NID/BTRC notices, and work-from-home job fee scams.
- Elderly and non-technical users often cannot tell a lookalike link (`bkash-verify.xyz` vs `bkash.com`) apart before losing money or credentials.

---

## Slide 2: The Solution — ScamShield BD
- A **free, privacy-first Chrome extension (Manifest V3)** for Gmail (`mail.google.com`) that acts as an always-on **warning assistant** (never claiming 100% accuracy).
- **Zero-click automatic scanning** inside Gmail in under 1 second, plus a **14-sample Offline Demo Mode** and **Manual Scan** box in the toolbar popup.
- **100% On-Device Privacy**: No email body, subject, sender, or attachment is ever stored on disk or transmitted to any server by default.
- **Built for Inclusivity**: Full **English / বাংলা** toggle, **"Why was this flagged?"** one-line lessons, static link safety previews, and a **Large-Text High-Contrast Accessible Mode** for elderly users.

---

## Slide 3: How It Works — Hybrid Local Engine (Rules + On-Device ML)
- **Step 1 — Static DOM Extraction**: Debounced observer extracts sender, Reply-To, subject, body, links (visible text vs actual href), attachments, and Gmail SPF/DKIM/DMARC status — **never opening or fetching suspicious links**.
- **Step 2 — Hybrid Scoring (`65% Rules + 35% ML`)**:
  - **9 Modular Rule Checks**: Urgency, prize bait, credential harvesting, static link checks (Levenshtein + character substitution like `paypa1`, punycode, raw IPs, risky TLDs, shorteners), sender spoofing, auth failures, risky/double-extension attachments, Bangladesh/Bangla/Banglish rules, and combination bonuses.
  - **On-Device ML (`219.5 KB`)**: TF-IDF + Logistic Regression with a custom Unicode-aware Bangla + English/Banglish tokenizer (`3,000` features), mathematically verified to match Python `scikit-learn` within `10^-9`.
- **Step 3 — Actionable Transparency**: Shows `Safe (0–30)`, `Suspicious (31–65)`, or `Dangerous (66–100)`, highlights risky links in red inside Gmail, and lets users inspect lessons, trust senders, or copy a pre-filled scam report.

---

## Slide 4: Measured Results & Honest Limitations
- Evaluated strictly separately on held-out 20% stratified test sets (`ml/evaluate.py`, threshold `score >= 31`):
  - **Primary Dataset (`1,084` Bangla held-out rows from `BanglaPhish-2026`)**:
    - Rules Only F1: **`2.31%`** *(text-only CSV lacks URLs/headers)* → ML Only F1: **`100.00%`** → **Hybrid Rules + ML F1: `99.75%`** (`99.72%` accuracy, `0.00%` false-positive rate).
  - **Synthetic Bangladesh Dataset (`40` Bangla/Banglish/English held-out rows)**:
    - Rules Only F1: **`89.47%`** (`5.00%` FPR) | ML Only F1: **`95.24%`** (`10.00%` FPR) → **Hybrid Rules + ML F1: `95.00%`** (`95.00%` accuracy, cutting ML-only FPR in half to **`5.00%`**).
- **Honest Limitations**: Primary Bangla corpus is itself synthetic (`BanglaPhish-2026`), URLs/phones are redacted in CSV rows, no large real-world English phishing CSV was trained yet, and false positives remain possible on urgent legitimate alerts.

---

## Slide 5: Social Impact & Future Roadmap
- **Social Impact**: Protects vulnerable first-time digital finance users and elderly citizens in Bangladesh while teaching digital literacy through every warning (`"Why was this flagged?"`) — without sacrificing personal email privacy.
- **Future Plans**:
  1. **Bank, MFS & Government Partnerships**: Collaborate with bKash, Nagad, commercial banks, and BTRC to maintain verified official domain/helpline registries.
  2. **SMS & Messaging App Support**: Extend the same lightweight Bangla/Banglish engine to Android SMS (where most MFS scams begin in Bangladesh).
  3. **Bangla Voice Alerts**: Optional spoken Bangla warnings (`Web Speech API` / offline TTS) for low-literacy and visually impaired users.
  4. **Community-Reported Scam Database**: Privacy-preserving hash/domain sharing (opt-in, stripped of all personal PII) so newly spotted scam domains protect everyone quickly.
  5. **Sandboxed AI Link Inspection (Future Work & Privacy Tradeoffs)**: Optional cloud-sandboxed headless page inspection for zero-day phishing pages — explicitly offered only as an opt-in feature because inspecting unknown destinations externally introduces latency and URL-visibility tradeoffs compared to 100% local static analysis.
