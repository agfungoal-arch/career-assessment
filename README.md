# Career Pathways Assessment (proof of concept)

> **Proof of concept. Not for clinical or commercial use.** An unvalidated, unnormed guidance tool. It is not a standardised psychometric test, not a diagnosis and not an IQ test. Use it only with professional interpretation. Parent or guardian consent is required for under-18s.

A browser-based career-guidance questionnaire for ages 14 to 19: three sittings of about 40 minutes covering reasoning puzzles, interests, values, work style and a short art-versus-other-choices exercise. The page shows each student an illustrated report after all three sittings; the practice that issued the invite receives the full counsellor report at the same moment.

**Try it without taking the test:** `?demo=1` runs a mock server in your browser (nothing is sent anywhere; invite code `DEMO-INVITE`, resume code `demo`). `?demo=1&sample=1` shows a finished sample report in a student view and a counsellor view.

## What is in this repository

| File | Purpose |
|---|---|
| `index.html` | The whole student page (one file). Contains no answer keys, scoring keys or personal data. |
| `config.js` | The address of the owner's web app (a single setting). |
| `robots.txt` | Asks search engines not to index the page. |

All items, keys, scoring and respondent data stay on the owner's Google Apps Script and Google Drive, never in this repository.

## How it works

1. A student registers (invite code needed; parent or guardian details and consent for under-18s) and receives a personal resume code.
2. The page asks the server for each sitting, shows the items, and saves answers as they go. Timed sections are timed by the server. A sitting locks when submitted.
3. After sitting 3 the server scores everything, releases the student report, and emails the owner (and the parent if the owner chooses).
4. If the connection fails at the end, the page can save an encrypted result file (key derived from the resume code) that the owner opens offline.

## Licences and attribution

* **Interests** use the O\*NET® Interest Profiler Short Form from the O\*NET Career Exploration Tools by the U.S. Department of Labor, Employment and Training Administration (USDOL/ETA), used under the [Creative Commons Attribution-NoDerivatives 4.0 licence (CC BY-ND 4.0)](https://creativecommons.org/licenses/by-nd/4.0/). O\*NET® is a trademark of USDOL/ETA. USDOL/ETA has not approved or endorsed this test. CC BY-ND permits commercial use with attribution provided the material is not modified (items, wording and answer scale are kept as published); **the owner should confirm the current terms on the O\*NET Center website before any commercial use.** The mapping of RIASEC scores to career families is the project's own analysis and is not an O\*NET product.
* **Personality and work-style items** come from the International Personality Item Pool (IPIP), which is in the public domain.
* **All other items** (reasoning puzzles, numbers, words, cubes, art choices, values, care, maths feelings) are original to this project, and the owner may use them.
* No items are copied from proprietary instruments.

## Data protection (short version)

Respondent data is stored in the owner's Google account (a Google Sheet and private Drive folders). Parent or guardian consent is collected for minors. The owner decides retention and can delete a respondent on request. Laws differ by country (for example the UAE Personal Data Protection Law and India's Digital Personal Data Protection Act 2023): **seek local legal advice** before using this with real clients.

## For the owner

See `SETUP_GUIDE.md` (private package) to set up the backend, and `COUNSELLOR_GUIDE.md` for running the service.
