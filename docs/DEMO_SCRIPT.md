# ScamShield BD — 90-Second Live Demo Script & Committee Q&A

> **Tip before presenting:** Have either Gmail (`mail.google.com`) open with your test emails **OR** open **Offline Demo Mode** (`chrome-extension://<id>/popup/demo.html` via toolbar icon → **Open Demo Mode (14 Samples)**). Demo Mode requires zero internet and zero Gmail login, making it a completely reliable backup.

---

## 90-Second Demo Script

### 0:00 – 0:15 | Introduction & Normal Email (`Safe`)
- **Action:** Show the **Commonwealth Scholarship Interview Invitation** (or a normal email in Gmail).
- **Say:** *"Millions of people in Bangladesh now use digital banking and email, yet most phishing detectors don't understand Bangla, Banglish, or local bKash and NID scams. ScamShield BD is a privacy-first warning assistant that runs 100% inside the user's browser — no email text ever leaves the device. On this normal scholarship email, it scores **Safe** with zero false alarms."*

### 0:15 – 0:40 | English Phishing (`Dangerous`)
- **Action:** Click **PayPal Lookalike Domain Phishing** (or **Fake BRAC Bank / DBBL KYC Alert**).
- **Say:** *"Now look at a classic phishing email. Within milliseconds, ScamShield BD flags it **Dangerous** and highlights why in plain language: the link pretends to be `paypal.com` but actually goes to `paypa1.com`, sender authentication failed, and it pressures the user for their password. We also highlight the dangerous link in red without ever opening it."*

### 0:40 – 0:70 | Bangla bKash Scam + Educational Panel + Bilingual Toggle
- **Action:** Click **Bangla bKash Account Suspension Scam**, click **Why was this flagged?**, and toggle **বাংলা / English**.
- **Say:** *"Here is what global filters usually miss: a Bangla bKash scam saying 'আপনার বিকাশ একাউন্ট বন্ধ হয়ে যাবে' and asking for a PIN and OTP. Both our Bangladesh rules and our on-device machine learning model catch it (**Rules + ML**). Clicking **Why was this flagged?** gives a one-line lesson so elderly or non-technical users learn to spot the trick themselves — and with one click, everything switches into **Bangla**."*

### 0:70 – 0:90 | Measured Results & Privacy Wrap-Up
- **Action:** Briefly show **Settings** (Local Stats Dashboard + Optional Online Checks **OFF by default**) or mention the evaluation chart.
- **Say:** *"Every check runs locally in vanilla JavaScript using a 219 KB TF-IDF + Logistic Regression model trained offline. On held-out tests, combining Rules + ML achieved 99.75% F1 on Bangla data and 95.00% F1 on our multilingual Banglish/Bangla/English test set while cutting ML false positives in half. It's a practical, transparent warning assistant built to protect everyday citizens safely."*

---

## Likely Committee Questions & Short Honest Answers

1. **"Is ScamShield BD 100% accurate? What if it misses a scam or flags a real email?"**
   - *Answer:* No detector is 100% accurate, and we state clearly in every banner that ScamShield BD is a **warning assistant**, not a guarantee. Urgent real emails (like legitimate bank alerts) can occasionally trigger a `Suspicious` score, which is why we provide plain-language reasons, a Safe-Sender Allowlist, and encourage users to verify directly via official hotlines.

2. **"Why didn't you use ChatGPT / a cloud LLM to inspect emails?"**
   - *Answer:* Sending private emails to external cloud APIs creates serious privacy, cost, and connectivity barriers—especially in developing regions. By exporting a 219.5 KB TF-IDF + Logistic Regression model to run locally in JavaScript, ScamShield BD works offline in milliseconds, costs zero per email, and keeps 100% of user email content on their own device.

3. **"Are your evaluation numbers from real user inboxes?"**
   - *Answer:* We report our sources transparently in `docs/RESULTS.md`: our primary 6,000-row Bangla dataset (`BanglaPhish-2026`) is itself a synthetic research corpus with redacted URLs/phones, and our 200-row Banglish/Bangla/English benchmark is also synthetic, evaluated strictly separately. Collecting consented real-world Bengali phishing emails with partner banks/CERT teams is a key next step.

4. **"What happens if Google changes Gmail's layout?"**
   - *Answer:* All Gmail HTML selectors are isolated in a single file (`content/selectors.js`) with fallback selectors, so updating for a Gmail UI change takes minutes without touching the detection engine or UI.

5. **"How do you protect non-technical or elderly users from clicking a bad link anyway?"**
   - *Answer:* We outline risky links in red inside the email body, show a static **Link Safety Preview** comparing visible text vs real destination, provide a **Large Text & High-Contrast Mode**, offer full Bangla translations, and include a one-click **Report-a-Scam** copy helper with Bangladesh reporting contacts.
