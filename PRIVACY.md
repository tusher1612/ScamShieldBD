# ScamShield BD — Privacy Policy (Plain-Language)

**Short version: ScamShield BD reads your open Gmail email only inside your own browser, on your own device. By default, nothing ever leaves your computer.**

---

## 1. 100% Local Processing by Default
- All rules, text checks, Bangla/Banglish pattern matching, static link inspection, and machine learning inference (`extension/ml/model.json`) run **locally inside Chrome** on your device.
- **Zero external servers** are contacted when ScamShield BD operates with its default settings.
- **Zero API keys or secrets** are stored in the extension code.

## 2. What Data We NEVER Store or Transmit
ScamShield BD **never** saves or sends:
- Your email body text
- Your email subject lines
- Your personal contacts or email addresses from messages
- Your attachments or files
- Your Gmail browsing history

When you switch emails in Gmail, the previous email's in-memory scan result is immediately discarded.

## 3. What Minimal Data Is Stored Locally (`chrome.storage.local`)
Only your preferences and anonymous summary counters are stored locally in Chrome on your device:
- **Language & Accessibility Preferences**: English (`en`) or Bangla (`bn`), and Large-Text/High-Contrast mode toggle.
- **Anonymous Scan Counters**: Total counts of emails scanned, Safe/Suspicious/Dangerous totals, and counts per scam category (e.g., `"Suspicious Link": 2`). No text or sender names are attached to these counts.
- **Your Safe-Sender Allowlist**: Only the trusted email addresses or domains you explicitly choose to add.
- **Optional User-Supplied Key**: If you choose to enter your own Google Safe Browsing API key, it stays only in your browser's `chrome.storage.local`.

You can erase all locally stored preferences, statistics, allowlist entries, and optional keys anytime with **one click** using the **Clear All Local Data** button in Settings (`options/options.html`).

## 4. Static Link Safety Inspection (Never Opens Links)
ScamShield BD **never visits, fetches, or clicks** suspicious links from your browser. Link checks inspect only the URL string statically (checking for mismatched link text, lookalike spellings, suspicious TLDs, IP addresses, or punycode).

## 5. Optional Opt-In Online Link Checks (OFF by Default)
In Settings, advanced users may optionally enable:
- **URL Reputation Lookup** (URLhaus or Google Safe Browsing with your own API key)
- **RDAP Domain-Age Check** (`rdap.org`)

These features are **disabled by default** and protected by Chrome `optional_host_permissions` (Chrome asks your permission before allowing any connection). Even if enabled:
- **ONLY** the extracted link URL or bare domain name is checked.
- Email body, subject, sender, and attachments are **never** sent.

## 6. Warning Assistant Disclaimer
ScamShield BD is a **warning assistant**, not a guarantee. It cannot promise 100% accuracy. Always verify urgent money, PIN, OTP, or identity requests directly through official bank or government channels.
