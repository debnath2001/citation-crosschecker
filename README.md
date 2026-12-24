# Citation & Reference Cross-Checker + Authenticity Verifier

[![License: MIT](https://img.shields.io/badge/License-MIT-indigo.svg)](LICENSE) [![Zero Build](https://img.shields.io/badge/Setup-Single%20HTML%20File-emerald.svg)](#quick-start)

A lightweight, browser-based academic manuscript auditing tool that cross-checks in-text citations against your reference list, counts citation occurrences, flags typos or missing references, and verifies whether each reference is authentic using the live **Crossref** and **OpenAlex** scholarly APIs.

> **Conceptualized by Debnath Sarkar**

---

## Key Features

* **In-Text Citation & Reference Linking:** Automatically detects parenthetical citations (including multi-citations, `et al.`, `&`/`and`, and `2022a`/`2022b` suffixes) as well as narrative citations (`Author (Year)`), color-coding and linking them to your bibliography.
* **Fuzzy Typo & Missing Reference Detection:** Uses Levenshtein distance matching to catch misspelled author surnames, co-author typos, and year discrepancies, while highlighting completely missing references and uncited bibliography entries.
* **Usage Counts & Occurrence Navigation:** Displays exact usage counts (`3×`, `0 uses — Uncited`) per reference and lets you jump smoothly between every occurrence in the manuscript.
* **Live Authenticity Verification (Crossref & OpenAlex):**
  * Resolves DOIs directly and falls back to bibliographic/title search when DOIs are missing.
  * Detects **404 broken DOIs** and **hijacked DOIs** (DOIs that resolve to a different paper).
  * Classifies each reference as **Verified**, **Mismatch**, or **Suspected Fake** with an expandable field-by-field verification drawer (title similarity, author match, year match, DOI status, and clickable DOI/OpenAlex links).
* **Issues & Authenticity Audit Export:** Generates a consolidated audit view with one-click **CSV** and **TXT** report downloads.
* **100% Client-Side & Privacy-Friendly:** Runs entirely in your browser as a single HTML file—no backend server or installation required.

---

## Interface

A responsive academic workspace pairs two manuscript and bibliography editors with a split-pane citation review, clearly differentiated audit statistics, status badges, and an issue report. The interface retains the original citation matching and verification logic.

The persistent attribution is a visible credit to the project concept. Because this is editable client-side software, the watermark is not a technical restriction on modification.

## Quick Start

1. **Run Locally:** Download `Citation & Reference Cross-Checker.html` and open it in any modern web browser.
2. **Test Immediately:** Click **Load Sample Data**, then click **Analyze & Verify All** to see verified papers, a year mismatch, a suspected fake reference, a typo, and an uncited entry in action.
3. **Configure API Settings (Recommended):** Click **API Settings** in the top bar to add your own API key and email for the best experience (see below).

---

## API Keys & Rate Limits (Recommended for Best Use)

While the app works out of the box without any keys, **users are strongly encouraged to generate and use their own API keys** for faster responses, higher daily limits, and uninterrupted batch verification of large reference lists:

* **OpenAlex API Key (Free):** Without a key, OpenAlex applies a shared daily limit per network. Create a free account on [OpenAlex](https://openalex.org/) to generate your own personal API key, then paste it into **API Settings → OpenAlex API Key**.
* **Crossref & OpenAlex Polite Pool Email:** Enter your email address in **API Settings → Polite Pool Email** (`mailto`) to route your requests through the faster, prioritized polite pools.
* **Privacy:** Your API key and email are stored strictly in your browser's local `localStorage` and are only sent directly to the official Crossref and OpenAlex endpoints.

---

## Deploying to GitHub Pages

1. Rename `Citation & Reference Cross-Checker.html` to `index.html` and upload it to your GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select the `main` branch and `/ (root)` folder, then click **Save**.
4. Your live app will be available at `https://<your-username>.github.io/<repository-name>/`.

---

## Interpreting verification results

A flagged or unverified reference is not definitive proof of fabrication. API coverage, spelling, publication dates, and incomplete metadata can affect matches. Review discrepancies and official publication records before changing a bibliography.

## License

This project is released under the **MIT License**. See the [LICENSE](LICENSE) file for details.

**Conceptualized by Debnath Sarkar**