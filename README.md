# ChatMate — Free GitHub-Hosted Chat App & Admin Dashboard

A complete, static, deployable chatting web app (`index.html`) plus a separate Admin Dashboard (`admin.html`), powered **100% by GitHub Pages + JSON files** (no MongoDB, Firebase, or external database required).

## Features Included

### Main App (`index.html`)
- Sleek dark theme with purple/pink/blue gradient accents + dark/light theme toggle.
- Top navigation bar: customizable brand wordmark, Browse, Match, Chat Rooms, Random Chat, Talk to Strangers, Friends, Profile, Blog, notifications bell, poke/views eye icon with badge, messages envelope, and user avatar menu.
- Mood selector pill, user filter modal (age range, country, gender, online-only), live username search sidebar.
- Category tabs: **Online Now** (live count), **New Members**, **Recommended**, **Verified**, and **Most Active**.
- Responsive user card grid with green online dot, verified/VIP badges, silhouette placeholders, and toggleable advertisement slots.
- Interactive views:
  - **Browse** directory with profile/chat modal & live bottom-right DM drawer.
  - **Match** swipe card interface (Pass / Superlike / Like).
  - **Chat Rooms** multi-room live group chat.
  - **Random Chat / Talk to Strangers** instant pairing simulation + live chat.
  - **Friends** list, pokes, and quick chat buttons.
  - **Profile** editor (username, age, country, gender, mood, avatar URL, bio).
  - **Blog** reader backed by `data/blog.json`.

### Separate Admin Dashboard (`admin.html`)
- Passcode gate (default: `admin123` — change immediately before public use).
- Overview stats: Total Users, Online Now, Messages, Open Reports, Blog Posts, Chat Rooms.
- User management: search, add, edit, verify/unverify, VIP toggle, ban/unban, delete.
- Chat room & message moderation: create/remove rooms, inspect/delete messages, clear logs, resolve reports.
- Blog & announcement banner manager.
- Ad slot & site settings manager (toggle ads, edit ad copy, site name, maintenance mode).
- GitHub Sync manager: repo config, manual pull/commit all JSONs, rate-limit indicator, JSON export/import backup, reset demo seed.

## Project Structure

```text
├── index.html          # Main chatting web app
├── admin.html          # Separate Admin Dashboard
├── .nojekyll           # Prevents Jekyll from ignoring files on GitHub Pages
├── README.md           # Setup & security guide
├── css/
│   ├── styles.css      # Main dark/light theme styles
│   └── admin.css       # Admin Dashboard styles
├── js/
│   ├── config.js       # Editable default config (repo, branch, passcode)
│   ├── seed-data.js    # Embedded fallback seed data
│   ├── github-db.js    # GitHub REST Contents API + BroadcastChannel adapter
│   ├── app.js          # Main app interactivity
│   └── admin.js        # Admin Dashboard interactivity
└── data/
    ├── users.json
    ├── messages.json
    ├── rooms.json
    ├── blog.json
    ├── reports.json
    ├── settings.json
    └── guests.json
```


## Entry Screen, Accounts & Guest Random Chat

- **Log In / Sign Up Gate:** Visitors land on a dark purple/pink entry screen before accessing Browse, Match, Rooms, Friends, Profile, and Journal. Registered accounts are saved into `data/users.json` (plus `localStorage` cache) with active sessions persisted in `localStorage`.
- **Guest Random Chat (No Login):** Visitors can enter just a display username and jump straight into Random Chat. Live guest presence is broadcast instantaneously across tabs via `BroadcastChannel` + `localStorage` heartbeat (and optionally synced to `data/guests.json` in GitHub Sync mode), and guests can click **Create Free Account** anytime to unlock the full app.
- **Security Caveat (Client-side SHA-256):** Because this is a pure static GitHub-hosted app with no backend auth server, Sign Up hashes passwords in the browser using the Web Crypto API (`SHA-256`) rather than storing plain text. Unsalted client-side hashing is **only suitable for demos or casual low-stakes communities** — never encourage users to reuse sensitive real-world passwords without adding a real backend auth service.

## Quick Start — Deploy to GitHub Pages

1. Create a new GitHub repository (e.g. `chatmate`).
2. Upload all files and folders from this package to the root of your repository (keeping `index.html`, `admin.html`, `.nojekyll`, `css/`, `js/`, and `data/` intact).
3. In your GitHub repo, go to **Settings → Pages → Build and deployment**.
4. Set **Source** to **Deploy from a branch**, pick `main` and `/ (root)`, and click **Save**.
5. Wait ~60 seconds. Your live site will be at:
   - Main app: `https://<your-username>.github.io/<repo>/`
   - Admin dashboard: `https://<your-username>.github.io/<repo>/admin.html`

## Storage Modes

### 1. Local / Demo Mode (Default — Zero Setup)
- Uses `localStorage` + `BroadcastChannel` for **instantaneous real-time messaging across open browser tabs/windows**.
- Great for testing or personal previews with no API token needed.

### 2. GitHub Sync Mode (Repository JSON Persistence)
1. Create a **Fine-Grained Personal Access Token** in GitHub (**Settings → Developer settings → Personal access tokens → Fine-grained tokens**).
   - Scope it **only** to your chat repository.
   - Grant **Contents: Read and write** permission.
2. Open `admin.html` → unlock with your passcode (default `admin123`) → go to **GitHub Sync & Data**.
3. Switch mode to **GitHub Sync Mode**, enter your GitHub owner, repo name, branch, and paste your PAT.
4. Click **Save Connection**, then use **Commit All JSONs to GitHub** or **Pull Latest from GitHub**.

`js/github-db.js` automatically handles:
- UTF-8 safe base64 encoding/decoding.
- SHA tracking and automatic **409 conflict retry** (up to 3 attempts).
- Rate-limit header inspection (`X-RateLimit-Remaining`, `X-RateLimit-Reset`).
- Graceful local fallback if GitHub is unreachable or rate-limited.

## Important Security & Rate-Limit Caveats

- **Never commit a live Personal Access Token (PAT) into a public repository!** Leave `token: ""` in `js/config.js` and enter your token only inside `admin.html` on your own browser.
- **Public multi-user writes:** Static client-side GitHub Pages cannot safely hide a shared PAT from visitors. For a truly public multi-user chat that writes to GitHub without exposing a token, place a tiny serverless proxy (Cloudflare Worker, Vercel Function, or GitHub Actions `repository_dispatch` workflow) in front of the GitHub REST API.
- **Admin passcode:** Because `admin.html` is static HTML/JS, the client-side passcode gate is suitable for personal/demo organization, not high-security authentication. Always treat GitHub repository permissions (who holds the PAT) as the real access boundary.
- **GitHub API rate limits:** Authenticated REST calls allow ~5,000 requests/hour per token; unauthenticated calls allow ~60 requests/hour per IP. Avoid setting the poll interval below 10–15 seconds.

## Monetization, Compliance & `ads.txt`

This package includes everything needed to prepare the site for **Google AdSense**, **Google Ad Manager (GAM)**, and other SSPs/DSPs once deployed to a verified domain:

- **`/ads.txt`** — Root IAB Tech Lab v1.1 plain-text authorized digital sellers file with clearly marked placeholder entries for Google AdSense (`pub-XXXXXXXXXXXXXXXX`), Google Ad Manager, and commented examples for major SSPs (Magnite, PubMatic, OpenX, Index Exchange, Xandr/AppNexus, TripleLift, Sovrn, Amazon, Media.net, Taboola). Replace placeholders with **your real, approved seller IDs** before going live.
- **`js/ads-config.js`** — Centralized ad configuration (`enabled: false` by default so no fake IDs ever fire). Set `provider` to `"adsense"` or `"gam"`, plug in your real Publisher ID / Network Code and ad unit IDs, and flip `enabled: true` after approval.
- **`js/consent.js`** — EEA/UK/US cookie & privacy consent banner with Google Consent Mode v2 hooks (`ad_storage`, `ad_user_data`, `ad_personalization`, `analytics_storage`) and a persistent **Cookie Settings** control in the footer. Note: For personalized ads in the EEA/UK via Google AdSense/GAM, Google also requires enabling a Google-certified CMP (e.g., Google Funding Choices / Privacy & messaging in your AdSense/GAM account).
- **Standalone Compliance Pages** — Real crawlable HTML pages linked from both the pre-login entry screen and main app footer: `about.html`, `privacy.html`, `terms.html`, `contact.html`, and `404.html`.
- **SEO & Hosting Files** — `robots.txt` (allows `Mediapartners-Google` and `/ads.txt`, disallows `/admin.html` and `/data/`), `sitemap.xml` (replace `https://example.com` with your live domain), `.nojekyll` (GitHub Pages), `netlify.toml` (Netlify headers & MIME types), and `vercel.json` (Vercel headers & MIME types).

### Going Live Checklist
1. Deploy the root directory to **GitHub Pages**, **Netlify**, or **Vercel** (zero build command required).
2. Connect your custom domain and verify HTTPS is enabled.
3. Replace `https://example.com` in `robots.txt`, `sitemap.xml`, and `index.html` canonical tag, and replace `support@example.com` in `contact.html`.
4. Submit your live site to Google AdSense / Google Ad Manager.
5. Once approved, replace placeholder IDs in **`ads.txt`** and **`js/ads-config.js`** (setting `enabled: true`), and enable a Google-certified CMP for EEA/UK traffic if required.
6. Confirm `https://<your-domain>/ads.txt` returns `200 OK` with `Content-Type: text/plain`.
7. For real multi-user public chat persistence, place a small serverless proxy or real backend (Cloudflare Worker, Supabase, Firebase, etc.) behind chat writes rather than exposing a GitHub PAT client-side.
