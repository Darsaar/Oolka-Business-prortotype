# Dhruva for business: prototype

A working MVP of a Business mode for Oolka's Dhruva agent, built for an Oolka take-home assignment on MSME owners.

**Concept prototype, not an Oolka product.** It is styled after Oolka's app. No real accounts, lenders or portals are connected, and every business, name and figure is sample data.

## What it shows

- Onboarding a business: type, lookup by GSTIN, Udyam number or PAN, goals, consent, scan.
- Five sample businesses based on owner interviews: a marble art maker, a kirana, a petrol pump with a polyhouse, an online clothing brand and an electrical wholesaler.
- **Get money:** problems Dhruva spots in the owner's data (a rejected loan, money stuck with buyers, GST credit held back, government credit locked without Udyam), each run as a case with steps marked Dhruva, You review or Only you.
- **Credit health:** the signals lenders read, each flagged one linked to the case that fixes it, plus a money plan and a funding planner.

## Run it

It is one static file. Open `index.html` in a browser, or deploy the repository as a static site (Vercel: Framework Preset "Other", no build command).

The chat uses a live Claude model only when the page is opened inside claude.ai. Anywhere else it answers with built-in scripted replies.
