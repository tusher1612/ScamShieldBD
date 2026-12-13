# ScamShield BD — Architecture Guide (For Non-Technical Readers)

ScamShield BD is built in clean, modular vanilla JavaScript (with no build tools or external web frameworks) plus offline Python scripts used only to train and measure the language model.

---

## Folder Structure

- `/extension` — The complete Chrome extension (loads directly via `chrome://extensions` → **Load unpacked**)
- `/ml` — Offline Python scripts for dataset preparation, model training, and evaluation
- `/docs` — Evaluation results, presentation slides outline, and 90-second demo script
- `/tests` — Automated unit, parity, lifecycle, and documentation checks

---

## How Each Extension Module Works (`/extension`)

| File / Folder | Plain-Language Role |
|---|---|
| `manifest.json` | The extension's blueprint for Chrome (Manifest V3). Restricts access strictly to `mail.google.com` and marks optional external APIs as opt-in only. |
| `assets/` | Generated 16×16, 48×48, and 128×128 shield icons. |
| `content/selectors.js` | **One single place** holding all Gmail HTML selectors. If Google changes Gmail's layout, only this file needs updating. |
| `content/extractor.js` | Reads the currently open email's sender, subject, body text, links (visible text vs actual destination), attachments, and Gmail authentication status (`SPF/DKIM/DMARC`). |
| `content/banner.js` & `banner.css` | Injects the clean, non-blocking warning card directly above the email body using Shadow DOM (so Gmail's styles never break our card). Also highlights risky links in red inside the email body without opening them. |
| `content/content.js` | Watches Gmail as you click between emails (using a debounced `MutationObserver`), prevents duplicate banners on rapid clicks, and clears old warnings when you return to the inbox. |
| `engine/config.js` | **One single configuration file** storing all rule point weights, score thresholds (`Safe 0–30`, `Suspicious 31–65`, `Dangerous 66–100`), protected Bangladesh/global brand domains, and the `65% Rules / 35% ML` blend ratio. |
| `engine/utils.js` | Shared helpers: Bangla Unicode normalization (including stripping invisible zero-width characters), typo distance (Levenshtein), character-substitution matching (`paypa1` → `paypal`), and safe URL parsing. |
| `engine/rules/*.js` | Independent security checks—one file per threat category (`urgency.js`, `money-bait.js`, `credentials.js`, `links.js`, `sender.js`, `auth.js`, `attachments.js`, `bangladesh.js`, `combinations.js`). Every check returns plain-language reasons and a one-line lesson. |
| `ml/classifier.js` & `model.json` | Runs our compact (`219.5 KB`) TF-IDF + Logistic Regression classifier locally in JavaScript using the exact same Bangla + English tokenizer as Python. |
| `engine/scorer.js` | Combines the Safe-Sender Allowlist check, deterministic Rules, ML confidence, and any optional opt-in link findings into a 0–100 score and flags whether detection came from **Rules**, **ML**, or **Both**. |
| `engine/manual-scanner.js` | Lets users paste any SMS, text, or URL into the toolbar popup and scan it with the same local engine. |
| `engine/optional-reputation.js` | Opt-in, OFF-by-default helper for URLhaus, user-key Google Safe Browsing, and RDAP domain-age checks (sends only URLs/domains). |
| `engine/storage-manager.js` | Saves language, accessibility mode, safe-sender allowlist, and anonymous scan counts locally in `chrome.storage.local`—and powers the **Clear All Local Data** button. |
| `engine/report-helper.js` | Builds a pre-filled incident summary for one-click copying plus general Bangladesh reporting contacts (BTRC, bKash, Nagad, DBBL, Police). |
| `locales/i18n.js` & `ui-strings.js` | Holds complete English and Bangla translations for UI text, risk badges, scam categories, explanations, and educational lessons. |
| `background/service-worker.js` | Keeps per-tab toolbar badge scores in memory only and runs optional opt-in URL checks when enabled. |
| `popup/popup.*` & `popup/demo.*` | The toolbar popup (live scan + Manual Scan box) and the standalone **14-sample Offline Demo Mode** for live presentations without internet or Gmail. |
| `options/options.*` | The Settings & Privacy Dashboard (language, accessibility, anonymous stats, allowlist, optional checks, and Report-a-Scam helper). |

---

## How the Offline ML Pipeline Works (`/ml`)

1. **`ml/dataset_utils.py`**: Automatically finds the user's CSV dataset in `/ml/data/`, detects text and label columns, strips dataset redaction placeholders (`[REDACTED_*]`) to prevent artificial shortcuts, removes duplicates, and shares the exact Bangla/ASCII tokenizer used in JavaScript.
2. **`ml/generate_synthetic.py`**: Generates a separate balanced `200`-row synthetic Bangladesh dataset (Bangla, Banglish, and Bangladeshi English) saved to `ml/data/synthetic_bangladesh_dataset.csv`.
3. **`ml/train.py`**: Splits Primary and Synthetic datasets separately (`80/20` stratified, `random_state=42`), trains TF-IDF + Logistic Regression, and exports vocabulary + weights + bias (`3,000` features) to `extension/ml/model.json`.
4. **`ml/eval_js_batch.js` & `ml/evaluate.py`**: Runs the actual JavaScript production engine across held-out test sets for **Rules Only**, **ML Only**, and **Rules + ML**, tunes score thresholds, saves CSV metrics and PNG charts into `/ml/results/`, and generates `/docs/RESULTS.md`.
