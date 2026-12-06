MUST ASSET LOG
prompt: review and update ROADMAP ASSET compliance and business requirements for 2026Q4
path: must/ROADMAP-ASSET-2026Q4.md
target: {repo}

INSTRUCTION FOR AI MODEL:

YOU MAY READ AND UPDATE EXISTING ENTRIES AS REQUIREMENTS EVOLVE.
ADD NEW ENTRIES AT THE TOP FOR NEW TOPICS; UPDATE IN PLACE FOR EXISTING ONES.

FORMAT: ## ASSET:{NAME} {YYYY-MM-DD HH:MM} → {CONTENT}

####### <!-- ANCHOR MARKER - ADD OR UPDATE ENTRIES DIRECTLY BELOW THIS LINE -->
## ASSET:ROADMAP 2026-12-07 12:53 ▸ Shipped surface unchanged at 626e222 (114 days, no commits), with deletion timing and cuisine tiering now flagged as needing confirmation

The latest commit on `main` is still `626e222` (2026-08-15).

- **Marketing site:** `App.jsx` serves `/`, `/privacy`, `/policy` (alias), `/terms`, `/faq` and `/contact`.
- **Generation tiers advertised:** `FAQ.jsx` describes Basic (local model) and Premium (Claude by Anthropic) with hourly quotas. Pricing and quota gaps are in ROADMAP ISSUE items 1–2.
- **Store distribution:** `Home.jsx` links to the App Store (`id6761888929`) and Google Play (`com.toifood.app`).
- **Account deletion path disclosed:** both `FAQ.jsx` and `Privacy.jsx` give an in-app route and an email fallback. The stated removal timing is inconsistent (ISSUE item 8).
- **Legal and contact:** `Terms.jsx` (April 2026), `Privacy.jsx` (11 May 2026) and `Contact.jsx` are in place.
- **Infra:** `_redirects` has 10 redirect rules (301) to `api.toifood.co.nz` plus the SPA catch-all. `functions/sitemap.xml.js` re-serves the backend sitemap.

**Still excluded from the baseline:** Universal/App Links, allergen and dietary notes, og-worker share cards and not-found handling (ISSUE items 3–7).
## ASSET:ROADMAP 2026-11-16 11:27 ▸ Q4 baseline unchanged at 626e2224 (93 days, no commits). Shipped surface is the same, and deep linking, AI-safety messaging, og-worker and 404 handling stay off the asset list

`main` is still at `626e2224` (2026-08-15). I confirmed the HEAD SHA today but did not re-read the individual files, so the baseline from the 2026-11-09 entry still holds:

- **Marketing site:** `App.jsx` serves 6 routes: `/`, `/privacy`, `/policy` (alias for Privacy), `/terms`, `/faq`, `/contact`. `Navbar`, `Footer` and `ScrollToTop` are unchanged.
- **Generation tiers advertised:** `FAQ.jsx` lines 9–10 and the `Home.jsx` feature grid advertise Basic (local model) and Premium (Claude by Anthropic) with hourly quotas. The gaps are tracked in ROADMAP ISSUE items 1–2.
- **Store distribution:** the App Store (`id6761888929`) and Google Play (`com.toifood.app`) links are live on `Home.jsx`.
- **Account deletion disclosed:** `FAQ.jsx` (`delete-account`) documents Profile → Settings → Account → Delete Account, plus email to success@toifood.co.nz.
- **Contact:** `Contact.jsx` has a `mailto:success@toifood.co.nz` CTA.
- **Legal docs:** `Terms.jsx` (Last updated: April 2026) and `Privacy.jsx` (Last updated: 11 May 2026) are unchanged. `Terms.jsx` is about seven months old.
- **Infra:** `_redirects` has its 10 API proxy rules to `api.toifood.co.nz` plus the SPA catch-all. `functions/sitemap.xml.js` re-serves the backend sitemap. `_headers`, `robots.txt` and the React 18 + Vite 5 + React Router 6 stack on Cloudflare Pages are unchanged.

**Still excluded from the asset baseline** (code is present but not functional; see ROADMAP ISSUE items 3–7):
- **Universal/App Links:** the assetlinks SHA-256 is a placeholder, and the AASA `/recipe/*` path has no web route behind it.
- **Allergen WARNING / dietary HEADSUP notes:** nothing imports them.
- **og-worker share cards:** nothing calls the worker.
- **Not-found handling:** no `*` route exists, so unknown URLs return an empty 200 page.
## ASSET:ROADMAP 2026-11-09 10:40 ▸ Q4 baseline unchanged at 626e2224 (86 days, no commits). Shipped surface is the same, and deep linking, AI-safety messaging, og-worker and 404 handling stay off the asset list

`main` is still at `626e2224` (2026-08-15). I confirmed the HEAD SHA today but did not re-read the individual files, so the baseline from the 2026-11-02 entry still holds:

- **Marketing site:** `App.jsx` serves 6 routes: `/`, `/privacy`, `/policy` (alias for Privacy), `/terms`, `/faq`, `/contact`. `Navbar`, `Footer` and `ScrollToTop` are unchanged.
- **Generation tiers advertised:** `FAQ.jsx` lines 9–10 and the `Home.jsx` feature grid advertise Basic (local model) and Premium (Claude by Anthropic) with hourly quotas. The gaps are tracked in ROADMAP ISSUE items 1–2.
- **Store distribution:** the App Store (`id6761888929`) and Google Play (`com.toifood.app`) links are live on `Home.jsx`.
- **Account deletion disclosed:** `FAQ.jsx` (`delete-account`) documents Profile → Settings → Account → Delete Account, plus email to success@toifood.co.nz.
- **Contact:** `Contact.jsx` has a `mailto:success@toifood.co.nz` CTA.
- **Legal docs:** `Terms.jsx` (Last updated: April 2026) and `Privacy.jsx` (Last updated: 11 May 2026) are unchanged. `Terms.jsx` is about seven months old.
- **Infra:** `_redirects` has its 10 API proxy rules to `api.toifood.co.nz` plus the SPA catch-all. `functions/sitemap.xml.js` re-serves the backend sitemap. `_headers`, `robots.txt` and the React 18 + Vite 5 + React Router 6 stack on Cloudflare Pages are unchanged.

**Still excluded from the asset baseline** (code is present but not functional; see ROADMAP ISSUE items 3–7):
- **Universal/App Links:** the assetlinks SHA-256 is a placeholder, and the AASA `/recipe/*` path has no web route behind it.
- **Allergen WARNING / dietary HEADSUP notes:** nothing imports them.
- **og-worker share cards:** nothing calls the worker.
- **Not-found handling:** no `*` route exists, so unknown URLs return an empty 200 page.
## ASSET:ROADMAP 2026-11-02 10:40 ▸ Q4 baseline unchanged at 626e2224 (79 days, no commits). Shipped surface is the same, and deep linking, AI-safety messaging, og-worker and 404 handling stay off the asset list

`main` is still at `626e2224` (2026-08-15), and the tree is identical to the one read on 2026-10-19. I did not re-read the individual files today. The baseline from that entry still holds:

- **Marketing site:** `App.jsx` serves 6 routes: `/`, `/privacy`, `/policy` (alias for Privacy), `/terms`, `/faq`, `/contact`. `Navbar`, `Footer` and `ScrollToTop` are unchanged.
- **Generation tiers advertised:** `FAQ.jsx` lines 9–10 and the `Home.jsx` feature grid advertise Basic (local model) and Premium (Claude by Anthropic) with hourly quotas. The gaps are tracked in ROADMAP ISSUE items 1–2.
- **Store distribution:** the App Store (`id6761888929`) and Google Play (`com.toifood.app`) links are live on `Home.jsx`.
- **Account deletion disclosed:** `FAQ.jsx` (`delete-account`) documents Profile → Settings → Account → Delete Account, plus email to success@toifood.co.nz.
- **Contact:** `Contact.jsx` has a `mailto:success@toifood.co.nz` CTA.
- **Legal docs:** `Terms.jsx` (Last updated: April 2026) and `Privacy.jsx` (Last updated: 11 May 2026) are unchanged. `Terms.jsx` is now about seven months old.
- **Infra:** `_redirects` has its 10 API proxy rules to `api.toifood.co.nz` plus the SPA catch-all. `functions/sitemap.xml.js` re-serves the backend sitemap. `_headers`, `robots.txt` and the React 18 + Vite 5 + React Router 6 stack on Cloudflare Pages are unchanged.

**Still excluded from the asset baseline** (code is present but not functional; see ROADMAP ISSUE items 3–7):
- **Universal/App Links:** the assetlinks SHA-256 is a placeholder, and the AASA `/recipe/*` path has no web route behind it.
- **Allergen WARNING / dietary HEADSUP notes:** nothing imports them.
- **og-worker share cards:** nothing calls the worker.
- **Not-found handling:** no `*` route exists, so unknown URLs return an empty 200 page.
## ASSET:ROADMAP 2026-10-19 09:04 ▸ Q4 baseline re-confirmed at 626e2224 (65 days, no commits). Shipped surface is unchanged, and deep linking, AI-safety messaging and og-worker stay off the asset list

`main` is still at `626e2224` (2026-08-15), and `compare/626e2224...main` shows 0 commits since. I re-read the 2026-10-12 baseline from source today and it still holds:

- **Marketing site:** `App.jsx` serves 6 routes: `/`, `/privacy`, `/policy` (alias for Privacy), `/terms`, `/faq`, `/contact`. `Navbar`, `Footer` and `ScrollToTop` are unchanged.
- **Generation tiers advertised:** `FAQ.jsx` lines 9–10 (`premium`, `generation-limit`) and the `Home.jsx` feature grid advertise Basic (local model) and Premium (Claude by Anthropic) with hourly quotas. The pricing and quota gaps are tracked in ROADMAP ISSUE items 1–2.
- **Store distribution:** the App Store (`id6761888929`) and Google Play (`com.toifood.app`) links are live on `Home.jsx`.
- **Account deletion disclosed:** `FAQ.jsx` (`delete-account`) documents Profile → Settings → Account → Delete Account, plus email to success@toifood.co.nz.
- **Contact:** `Contact.jsx` has a `mailto:success@toifood.co.nz` CTA.
- **Legal docs:** `Terms.jsx` (Last updated: April 2026) and `Privacy.jsx` (Last updated: 11 May 2026) are unchanged.
- **Infra:** `_redirects` still has its 10 proxy rules to `api.toifood.co.nz` (`/auth`, `/recipes`, `/pantry`, `/user`, `/users`, `/lists`, `/flows`, `/stats`, `/health`, `/app-config`), all 301s, plus the SPA catch-all. `functions/sitemap.xml.js` re-serves the backend sitemap. `_headers`, `robots.txt` and the React 18 + Vite 5 + React Router 6 stack on Cloudflare Pages are unchanged.

**Still excluded from the asset baseline** (code is present but not functional; see ROADMAP ISSUE items 3–7):
- **Universal/App Links:** the assetlinks SHA-256 is still a placeholder. The AASA `/recipe/*` path has no web route behind it, and with no 404 route those links show an empty 200 page.
- **Allergen WARNING / dietary HEADSUP notes:** no file imports them.
- **og-worker share cards:** nothing calls the worker.
- **Not-found handling:** no `*` route exists. It was never an asset, but it is listed here so the baseline does not imply that unknown URLs are handled.
## ASSET:ROADMAP 2026-10-12 10:28 ▸ Q4 baseline re-confirmed at 626e2224 with no change in shipped surface. Deep linking, AI-safety messaging and og-worker stay off the asset list

`main` is still at `626e2224` (2026-08-15), with 0 commits since. The 2026-10-05 baseline was re-read from source and still holds:

- **Marketing site:** `App.jsx` serves 6 routes: `/`, `/privacy`, `/policy` (alias), `/terms`, `/faq`, `/contact`. Navbar, Footer and ScrollToTop are unchanged.
- **Generation tiers advertised:** `FAQ.jsx` (`premium`, `generation-limit`) and the `Home.jsx` feature grid advertise Basic (local model) and Premium (Claude by Anthropic) with hourly quotas. The gaps are tracked in ROADMAP ISSUE items 1–2.
- **Store distribution:** the App Store (`id6761888929`) and Google Play (`com.toifood.app`) links are live on `Home.jsx`.
- **Account deletion disclosed:** `FAQ.jsx` (`delete-account`) documents Profile → Settings → Account → Delete Account, plus email to success@toifood.co.nz.
- **Contact:** `Contact.jsx` has a `mailto:success@toifood.co.nz` CTA.
- **Legal docs:** `Terms.jsx` (Last updated: April 2026) and `Privacy.jsx` (Last updated: 11 May 2026) are unchanged.
- **Infra:** `_redirects` has its API proxy rules to `api.toifood.co.nz` (including `/app-config`) plus the SPA catch-all. `functions/sitemap.xml.js` re-serves the backend sitemap. `_headers`, `robots.txt` and the React 18 + Vite 5 + React Router 6 stack on Cloudflare Pages are unchanged.

**Still excluded from the asset baseline** (code is present but not functional; see ROADMAP ISSUE items 3–6):
- **Universal/App Links:** the assetlinks SHA-256 is a placeholder, and the AASA `/recipe/*` path has no web route behind it.
- **Allergen WARNING / dietary HEADSUP notes:** nothing imports them.
- **og-worker share cards:** nothing calls the worker.
## ASSET:ROADMAP 2026-10-05 09:53 ▸ Q4 baseline: shipped surface unchanged at 626e2224, with deep-linking and AI-safety-messaging assets removed from the baseline

`main` is still at `626e2224` (2026-08-15, "feat: homepage avocado hero, floating navbar, email cleanup"), with 0 commits since. This is the Q4 baseline, re-read from source. It corrects the Q3 asset list:

- **Marketing site:** `App.jsx` serves 6 routes: `/`, `/privacy`, `/policy` (alias), `/terms`, `/faq`, `/contact`. Navbar (FAQ link and Download CTA) and Footer (Privacy, Terms, FAQ, Contact) are unchanged.
- **Generation tiers advertised:** `FAQ.jsx` (`free`, `premium`, `generation-limit`) and the `Home.jsx` feature grid still advertise Basic (local model) and Premium (Claude by Anthropic). The pricing and quota gaps are tracked in ROADMAP ISSUE items 1–2.
- **Store distribution:** the App Store (`id6761888929`) and Google Play (`com.toifood.app`) links are live on `Home.jsx` (lines 88/91 and 184/187).
- **Account deletion disclosed:** `FAQ.jsx` line 17 (`delete-account`) documents Profile → Settings → Account → Delete Account, plus email to success@toifood.co.nz.
- **Contact:** `Contact.jsx` has a `mailto:success@toifood.co.nz` CTA.
- **Legal docs:** `Terms.jsx` (Last updated: April 2026) and `Privacy.jsx` (Last updated: 11 May 2026) are unchanged.
- **Infra:** `_redirects` has 10 rules pointing at `api.toifood.co.nz` (`/auth`, `/recipes`, `/pantry`, `/user`, `/users`, `/lists`, `/flows`, `/stats`, `/health`, `/app-config`) plus the SPA catch-all. `functions/sitemap.xml.js` re-serves the backend sitemap with `cacheTtl: 3600`. `robots.txt` points at `app.toifood.co.nz/sitemap.xml`. `_headers` sets no-store on HTML and immutable caching on `/assets/*`. The stack is React 18.3, Vite 5.4 and React Router 6.26 on Cloudflare Pages, with no dependency changes.

**Removed from the asset baseline** (Q3 logs listed these as working; see ROADMAP ISSUE items 3–6):
- **Universal/App Links deep linking:** `assetlinks.json` contains a placeholder SHA-256, and the AASA `/recipe/*` path has no web route behind it.
- **AI-safety messaging (allergen WARNING / dietary HEADSUP notes):** the code is present but nothing imports it.
- **og-worker share cards:** the code is present but nothing calls it.
