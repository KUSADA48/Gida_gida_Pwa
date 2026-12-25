# Gida-Gida AI Safety & Civic Literacy Initiative (GAISCLI) — PWA

An offline-first, bilingual (**Hausa | English**) Progressive Web App designed to help secondary school students, teachers, and rural community members in **Kusada Local Government Area, Katsina State, Nigeria** verify suspicious messages, spot AI-generated media and scams, follow data-privacy safety steps, and test their understanding offline.

**Live App:** https://kusada48.github.io/Gida_gida_Pwa/  
**Current Version:** `v3.6.2`

---

## Key Features (`v3.6.2`)

* **Bilingual Switcher (`🌐 Hausa | 🌐 English`):** Instant language switching across the interface, persisted locally via `localStorage`.
* **Offline-First Service Worker (`sw.js`):** Caches core files so users can verify messages, browse examples, and take the quiz in low-connectivity or zero-data environments.
* **Offline Paste & Link Scanner (`Bincike / Verify`):** Normalizes capitalized `Https://` / `Http://` URLs (preserving query tokens) and scans pasted messages, SMS alerts, or flyers offline for `chat.whatsapp.com` invites, shortened redirects and free funnels (`b2h.to`, `bit.ly`, `tinyurl.com`, `rb.gy`, `cutt.ly`, `shorturl.at`, `ow.ly`, `is.gd`, `systeme.io`, `blogspot`, `t.me`, `sites.google.com`), unsolicited cash/bonus/promo lures (`exclusive offer`, `claim it now`, `NGN` / `₦` bait), unrealistic pay, urgency tags, and OTP/BVN/NIN or fee requests.
* **One-Tap Verdict Sharing (`Bincike / Verify`):** Generates shareable bilingual summaries with direct WhatsApp export (`📲 Share Verdict / Tura`), clipboard copy, and form reset.
* **Step-by-Step Verification Wizard & Smart Online Fact-Check (`Bincike / Verify`):** Evaluates messages across **Source (`Madogara`)**, **Evidence (`Shaida`)**, and **Urgency (`Dakata`)**, with one-tap result copying (`Kwafi Sakamako / Copy Result`), form reset, and an online fact-check search that automatically strips URLs and punctuation into focused keywords when connected.
* **Offline Case & Proof Library (`Dalilai / Reasons`):** Searchable and filterable examples covering health rumors, AI-generated images, AI voice cloning, `.xyz`, `bit.ly`, and `b2h.to` phishing/fake bank alerts, NIN/BVN/grant scams, WhatsApp OTP hijack attempts, fake `$100/week` remote job funnels (`systeme.io` + WhatsApp invites), and verified official notices (such as WAEC).
* **Data Privacy, Emergency Steps & 5-Question Student Quiz (`Tsaro / Safety`):** Practical personal data rules, step-by-step actions if a suspicious link is clicked or sensitive details/OTPs are shared, and an offline 5-question bilingual self-check quiz with instant scoring and reset.

---

## School Pilot Scope (Kusada LGA, Katsina State)

Designed to support classroom workshops and student digital-literacy outreach across local secondary schools:

* **Government Secondary School (GSS) Kusada**
* **Government Day Secondary School (GDSS) Dangamau**

---

## Core Leadership Team

* **Ahmad Sani Kusada** — Project Lead & Lead Developer (Medical Laboratory Scientist, BMLS; Public Health practitioner)
* **Dr. Gaddafi Sani** — Co-Lead & Research Advisor (Ph.D., Lecturer I, Federal University Dutsin-Ma — FUDMA)
* **Abdulrahman Nasir Sada** — ICT Specialist & Software Systems (PhD Candidate in Computer Science, FUDMA)
* **Uzairu Hussaini Bako** — Field & School Coordination Lead (Kusada LGA)

---

## Maintenance & `sw.js` Cache Bump Note

Because the PWA relies on a Service Worker (`sw.js`) for offline access, browsers may continue serving previously cached files after code changes unless the cache version is incremented:

1. Update `index.html` (and other assets as needed) in the repository.
2. Bump the cache version string in `sw.js` (currently `gida-gida-v3.6.2`) to a new unique version name before or alongside deployment.
3. Open the live URL once with network access and reload so devices download and activate the updated cache, then verify offline mode.

---

## Release Notes

* **`v3.6.2`:** Expanded offline scanner rules to detect additional URL shorteners (`b2h.to`, `rb.gy`, `cutt.ly`, `shorturl.at`, `ow.ly`, `is.gd`) and unsolicited cash/bonus/promo lures (`exclusive offer`, `claim it now`, `NGN`/`₦` bonus bait); upgraded Online Fact-Check search to strip URLs and punctuation into clean keywords so Google searches return relevant results; bumped the service worker cache target to `gida-gida-v3.6.2`.
* **`v3.6.1`:** Removed the static `(v3.6.0)` version label from the main header for a cleaner mobile title and bumped `sw.js` cache to `gida-gida-v3.6.1`.
* **`v3.6.0`:** Added the offline Paste Message & Link Scanner with URL normalization (`Https://` → `https://`), one-tap WhatsApp verdict sharing for both the scanner and verification wizard, a sample remote-job scam loader, and Case #10 in `Dalilai / Reasons` covering fake `$100/week` remote job funnels (`systeme.io` + WhatsApp invites).
* **`v3.5.0`:** Added the offline 5-question bilingual Student Self-Check Quiz (`Gwajin Fahimta Na Dalibai`) with instant grading and reset inside `Tsaro / Safety`, and bumped the service worker cache to `gida-gida-v3.5.0`.
* **`v3.4.1`:** Refined the Hausa phishing/suspicious message alert banner (`⚠️ GARGADI: ANA ZARGIN SAƘON DA YAUDARA NE (PHISHING / SAƘON ƘARYA)`).
* **`v3.4.0`:** Added `Hausa | English` toggle, corrected `Dalilai / Reasons` labeling, expanded bilingual scam/proof cards (including fake bank credit alerts with `bit.ly` links), and added emergency response guidance under `Tsaro / Safety`.
