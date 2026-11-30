# Waypoint — AI travel planner MVP

A small, deployable website for Waypoint. The frontend is static HTML/CSS/JS. The AI endpoint is a Cloudflare Pages Function, so the Gemini API key stays server-side and is never exposed to visitors.

## What works

- Responsive landing page and trip request form
- Form validation and loading/error states
- `/api/plan` server endpoint
- Calls Google's Gemini API using a server-side secret
- Displays a generated Markdown itinerary safely (no raw model HTML)
- Copy itinerary and print/save as PDF
- No database, accounts, paid hosting, or payment processor required for this first version

## Deploy free with Cloudflare Pages

1. Create a free account at https://dash.cloudflare.com/.
2. Create a GitHub account at https://github.com/ if you don't have one.
3. Create a new GitHub repository named `waypoint` and upload the contents of this folder (the `index.html`, `functions/` folder and this README; not the outer folder itself).
4. In Cloudflare, go to **Workers & Pages → Create → Pages → Connect to Git** and select the `waypoint` repository.
5. Use these build settings:
   - Framework preset: **None**
   - Build command: leave blank
   - Build output directory: `/` (or `.` if the dashboard requires a relative path)
6. Deploy. Cloudflare Pages will serve `index.html` and route `/api/plan` to `functions/api/plan.js`.
7. Get a Gemini API key from https://aistudio.google.com/app/apikey. Review Google's current free-tier availability, quotas, regional eligibility and terms before relying on it.
8. In your Cloudflare Pages project, open **Settings → Variables and Secrets** (or **Environment variables**) and add:
   - Name: `GEMINI_API_KEY`
   - Value: your Gemini API key
   - Mark it as a secret / encrypted variable.
9. Save and trigger a new deployment. Open your `*.pages.dev` site and submit a test trip.

## Important security / launch notes

- Never put the Gemini key in `index.html`, GitHub, or any `VITE_` / public frontend variable. The Pages Function reads it from the server environment.
- This starter has no persistent customer storage, login, payment collection, rate limiting, or abuse protection. It is suitable for testing with a small audience, not an unrestricted public launch. Before sharing widely, add rate limiting/Turnstile and usage monitoring to protect the free AI quota.
- AI plans are drafts. Users must verify prices, schedules, entry requirements, safety, and availability with official providers.
- Google AI Studio's free tier and Cloudflare's free plan can change. Check current terms and quotas. A custom domain is optional and usually costs money; the provided `pages.dev` address is free.

## Local preview

You can open `index.html` directly to preview the design, but the AI form requires the Cloudflare Pages Function. To test the full flow locally, install the Cloudflare Wrangler CLI and run `npx wrangler pages dev .` from this folder after setting `GEMINI_API_KEY` in your local environment.
