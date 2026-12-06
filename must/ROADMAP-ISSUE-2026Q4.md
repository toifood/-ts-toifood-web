MUST ISSUE LOG
prompt: review and update ROADMAP ISSUE compliance and business requirements for 2026Q4
path: must/ROADMAP-ISSUE-2026Q4.md
target: {repo}

INSTRUCTION FOR AI MODEL:

YOU MAY READ AND UPDATE EXISTING ENTRIES AS REQUIREMENTS EVOLVE.
ADD NEW ENTRIES AT THE TOP FOR NEW TOPICS; UPDATE IN PLACE FOR EXISTING ONES.

FORMAT: ## ISSUE:{NAME} {YYYY-MM-DD HH:MM} → {CONTENT}

####### <!-- ANCHOR MARKER - ADD OR UPDATE ENTRIES DIRECTLY BELOW THIS LINE -->
## ISSUE:ROADMAP 2026-12-07 12:53 ▸ main still at 626e222 (114 days, no commits). All seven gaps remain open, plus two new copy conflicts on deletion timing and the cuisine feature

The latest commit on `main` is still `626e222` (2026-08-15). I re-read the pages, redirects and well-known files today. Item numbers 1–7 are unchanged from the 2026-11-16 entry.

1. **Pricing disclosure gap: still open.** `frontend/src/pages/Terms.jsx` says "Contact us for details on available premium tiers and pricing" and is still dated April 2026. `FAQ.jsx` lines 9–10 describe a metered Premium tier, and I found no price on the pages read.
2. **Hard-coded rate limits: still open.** The quotas in `FAQ.jsx` lines 9–10 are static text, although `_redirects` forwards `/app-config` to `api.toifood.co.nz`.
3. **og-worker orphaned: still open.** I found no caller for `og-worker/` in this repo; callers outside it were not checked. The header comment in `frontend/functions/sitemap.xml.js` still refers to the deleted `functions/recipe/[token].js`.
4. **assetlinks fingerprint placeholder: still open.** `sha256_cert_fingerprints` is still `REPLACE_WITH_SHA256_FROM_PLAY_CONSOLE`, so this file cannot verify Android App Links.
5. **AASA points at a route this site does not serve: still open.** It claims `/recipe/*`, and `App.jsx` has no such route.
6. **AnnouncementNote stack orphaned: still open.** The components and pages read today do not import it.
7. **No 404 route: still open.** `App.jsx` has no `path="*"` route, and `/* /index.html 200` returns 200 for unknown URLs.
8. **New: account deletion timing conflicts.** `Privacy.jsx` §7 says data "is removed within 30 days" after a deletion request. §9 says "All data is permanently removed immediately", and `FAQ.jsx` (`delete-account`) also says immediately. Confirm what the backend does, then state one rule, separating in-app deletion from email requests if they differ.
9. **New: cuisine selection is not marked as Premium on the homepage.** `Home.jsx` ("Cuisine Focus") offers up to 7 cuisine regions with no tier caveat, while `Privacy.jsx` §2 calls this a "premium feature". Confirm the gating and label the homepage card or correct the policy.

**Priority:** items 4, 5 and 7 affect the share and deep-link flow. Items 8, 1, 9 and 2 are disclosure risks. Items 3 and 6 are cleanup.
## ISSUE:ROADMAP 2026-11-16 11:27 ▸ main still at 626e2224 (93 days, no commits). All seven open gaps carry over unchanged

`main` HEAD is still `626e2224` (2026-08-15T11:06Z, "feat: homepage avocado hero, floating navbar, email cleanup"). That is 93 days with no commits. I confirmed the HEAD SHA today but did not re-read the individual files, so the findings from the 2026-11-09 entry still hold and the item numbers are unchanged. This updates that entry.

1. **Pricing disclosure gap: still open.** `frontend/src/pages/Terms.jsx` line 21 says "Contact us for details on available premium tiers and pricing." Line 7 reads "Last updated: April 2026", so the terms are about seven months old. `FAQ.jsx` lines 9–10 (`premium`, `generation-limit`) describe a live, metered Premium tier, and no price appears anywhere on the site.
2. **Hard-coded rate limits: still open.** `FAQ.jsx` lines 9–10 state the quotas as static JSX: free users get 2 Premium and 3 Basic recipes per hour, and Premium users get 5 Claude and 10 Basic. `_redirects` line 10 proxies `/app-config` to `api.toifood.co.nz`, but the FAQ does not read from it.
3. **og-worker orphaned: still open.** Nothing calls `og-worker/`. The header comment in `frontend/functions/sitemap.xml.js` still refers to `functions/recipe/[token].js`, which was deleted on 2026-08-02.
4. **assetlinks fingerprint placeholder: still open.** `frontend/public/.well-known/assetlinks.json` still has `sha256_cert_fingerprints: ["REPLACE_WITH_SHA256_FROM_PLAY_CONSOLE"]`, so Android App Links for `com.toifood.app` cannot verify.
5. **AASA points at a removed route: still open.** `frontend/public/.well-known/apple-app-site-association` claims `/recipe/*`, but `App.jsx` has no such route.
6. **AnnouncementNote stack orphaned: still open.** Nothing imports `AnnouncementNote.jsx`/`.css`, `useAnnouncementNoteManager.js` or `utils/announcementNote.js`.
7. **No 404 route: still open.** `App.jsx` has no `path="*"` route, and `_redirects` line 11 (`/* /index.html 200`) returns a 200 for every unknown URL, which search engines treat as a soft 404. This also worsens item 5, because `/recipe/*` links show an empty page.

**Priority note:** the order is unchanged. Items 4, 5 and 7 break the mobile share and deep-link flow in production today. Items 1 and 2 are a disclosure risk while Premium is advertised as live. Items 3 and 6 are dead-code cleanup. With no commits for 93 days, none of these has an owner.
## ISSUE:ROADMAP 2026-11-09 10:40 ▸ main still at 626e2224 (86 days, no commits). All seven open gaps carry over unchanged

`main` HEAD is still `626e2224` (2026-08-15T11:06Z, "feat: homepage avocado hero, floating navbar, email cleanup"). That is 86 days with no commits. I confirmed the HEAD SHA today but did not re-read the individual files, so the findings from the 2026-11-02 entry still hold and the item numbers are unchanged. This updates that entry.

1. **Pricing disclosure gap: still open.** `frontend/src/pages/Terms.jsx` line 21 says "Contact us for details on available premium tiers and pricing." Line 7 reads "Last updated: April 2026", so the terms are about seven months old. `FAQ.jsx` lines 9–10 (`premium`, `generation-limit`) describe a live, metered Premium tier, and no price appears anywhere on the site.
2. **Hard-coded rate limits: still open.** `FAQ.jsx` lines 9–10 state the quotas as static JSX: free users get 2 Premium and 3 Basic recipes per hour, and Premium users get 5 Claude and 10 Basic. `_redirects` line 10 proxies `/app-config` to `api.toifood.co.nz`, but the FAQ does not read from it.
3. **og-worker orphaned: still open.** Nothing calls `og-worker/`. The header comment in `frontend/functions/sitemap.xml.js` still refers to `functions/recipe/[token].js`, which was deleted on 2026-08-02.
4. **assetlinks fingerprint placeholder: still open.** `frontend/public/.well-known/assetlinks.json` still has `sha256_cert_fingerprints: ["REPLACE_WITH_SHA256_FROM_PLAY_CONSOLE"]`, so Android App Links for `com.toifood.app` cannot verify.
5. **AASA points at a removed route: still open.** `frontend/public/.well-known/apple-app-site-association` claims `/recipe/*`, but `App.jsx` has no such route.
6. **AnnouncementNote stack orphaned: still open.** Nothing imports `AnnouncementNote.jsx`/`.css`, `useAnnouncementNoteManager.js` or `utils/announcementNote.js`.
7. **No 404 route: still open.** `App.jsx` has no `path="*"` route, and `_redirects` line 11 (`/* /index.html 200`) returns a 200 for every unknown URL, which search engines treat as a soft 404. This also worsens item 5, because `/recipe/*` links show an empty page.

**Priority note:** the order is unchanged. Items 4, 5 and 7 break the mobile share and deep-link flow in production today. Items 1 and 2 are a disclosure risk while Premium is advertised as live. Items 3 and 6 are dead-code cleanup. With no commits for 86 days, none of these has an owner.
## ISSUE:ROADMAP 2026-11-02 10:40 ▸ main still at 626e2224 (79 days, no commits). All seven open gaps carry over unchanged

`main` HEAD is still `626e2224` (2026-08-15T11:06Z, "feat: homepage avocado hero, floating navbar, email cleanup"). That is 79 days with no commits. The tree is byte-identical to the one read on 2026-10-19, so every finding in that entry still holds. I did not re-read the individual files today. This updates the 2026-10-19 entry, and the item numbers are unchanged.

1. **Pricing disclosure gap: still open.** `frontend/src/pages/Terms.jsx` line 21 says "Contact us for details on available premium tiers and pricing." Line 7 reads "Last updated: April 2026", so the terms are now about seven months old. `FAQ.jsx` lines 9–10 (`premium`, `generation-limit`) describe a live, metered Premium tier, and no price appears anywhere on the site.
2. **Hard-coded rate limits: still open.** `FAQ.jsx` lines 9–10 state the quotas as static JSX: free users get 2 Premium and 3 Basic recipes per hour, and Premium users get 5 Claude and 10 Basic. `_redirects` line 10 proxies `/app-config` to `api.toifood.co.nz`, but the FAQ does not read from it.
3. **og-worker orphaned: still open.** Nothing calls `og-worker/`. The header comment in `frontend/functions/sitemap.xml.js` still refers to `functions/recipe/[token].js`, which was deleted on 2026-08-02.
4. **assetlinks fingerprint placeholder: still open.** `frontend/public/.well-known/assetlinks.json` still has `sha256_cert_fingerprints: ["REPLACE_WITH_SHA256_FROM_PLAY_CONSOLE"]`, so Android App Links for `com.toifood.app` cannot verify.
5. **AASA points at a removed route: still open.** `frontend/public/.well-known/apple-app-site-association` claims `/recipe/*`, but `App.jsx` has no such route.
6. **AnnouncementNote stack orphaned: still open.** Nothing imports `AnnouncementNote.jsx`/`.css`, `useAnnouncementNoteManager.js` or `utils/announcementNote.js`.
7. **No 404 route: still open.** `App.jsx` has no `path="*"` route, and `_redirects` line 11 (`/* /index.html 200`) returns a 200 for every unknown URL. Search engines treat that as a soft 404. This also worsens item 5, because `/recipe/*` links show an empty page.

**Priority note:** the order is unchanged. Items 4, 5 and 7 break the mobile share and deep-link flow in production today. Items 1 and 2 are a disclosure risk while Premium is advertised as live. Items 3 and 6 are dead-code cleanup. With no commits for 79 days, none of these has an owner.
## ISSUE:ROADMAP 2026-10-19 09:04 ▸ main still at 626e2224 (65 days, no commits). All six Q4 gaps remain open, and the Q3 "no 404 route" gap is back on the list because it was never fixed

`main` HEAD is still `626e2224` (2026-08-15T11:06Z, "feat: homepage avocado hero, floating navbar, email cleanup"). `compare/626e2224...main` returns `ahead_by: 0` with no changed files. This updates the 2026-10-12 entry. I re-read every item below from source on `main` today.

1. **Pricing disclosure gap: still open.** `frontend/src/pages/Terms.jsx` line 21 still says "Some features require a premium subscription. Contact us for details on available premium tiers and pricing." Line 7 still reads "Last updated: April 2026", so the terms are now about six months old and have gone unrevised for two full quarters. `FAQ.jsx` line 9 (`premium`) and line 10 (`generation-limit`) still describe a live, metered Premium tier. No price appears anywhere on the site.
2. **Hard-coded rate limits: still open.** `FAQ.jsx` line 10 still has "Free users get 2 Premium and 3 Basic recipes per hour. Premium users get 5 Claude and 10 Basic per hour." as static JSX. Line 9 repeats the free quota ("Free users get 2 Premium recipes per hour"), so a backend change would have to be fixed in two places. `frontend/public/_redirects` line 10 still sends `/app-config` to `https://api.toifood.co.nz/app-config`, but the FAQ does not read from it.
3. **og-worker orphaned: still open.** `og-worker/` (`src/index.js`, `wrangler.toml`, `package.json`, `src/logo-small.png`) is still in the tree and nothing calls it. Lines 1–4 of the header comment in `frontend/functions/sitemap.xml.js` still say "same pattern as functions/recipe/[token].js", but that file was deleted on 2026-08-02.
4. **assetlinks fingerprint placeholder: still open.** In `frontend/public/.well-known/assetlinks.json`, `sha256_cert_fingerprints` is still `["REPLACE_WITH_SHA256_FROM_PLAY_CONSOLE"]`. Android App Links for `com.toifood.app` cannot verify.
5. **AASA points at a removed route: still open.** `frontend/public/.well-known/apple-app-site-association` still claims `"paths": ["/recipe/*"]` for `4NW9GRL499.com.toifood.app`. `App.jsx` registers only `/`, `/privacy`, `/policy`, `/terms`, `/faq` and `/contact`. When the app is not installed, the `/* /index.html 200` catch-all serves an empty SPA shell for `/recipe/*` links.
6. **AnnouncementNote stack orphaned: still open.** I searched `App.jsx`, `main.jsx`, `Navbar.jsx`, `Footer.jsx` and every page (`Home`, `FAQ`, `Privacy`, `Terms`, `Contact`). None of them contains the string `Announcement`, so `AnnouncementNote.jsx`/`.css`, `useAnnouncementNoteManager.js` and `utils/announcementNote.js` still have no importer.
7. **No 404 route: carried over from Q3 and still open.** This was logged in the 2026Q3 ROADMAP ISSUE entries (item 6) but left out of the Q4 entries without being fixed. The `<Routes>` block in `App.jsx` still has no `path="*"` catch-all, and `_redirects` line 11 (`/* /index.html 200`) still returns a 200 for every unknown URL. Any mistyped or stale link, including the `/recipe/*` links from item 5, shows an empty page between `Navbar` and `Footer` with a 200 status. Search engines treat that as a soft 404. Add a `NotFound` route. Item 5's `/recipe/*` gap can be handled in the same change.

**Priority note:** this order is unchanged from 2026-10-12. Items 4 and 5 break the mobile app's share and deep-link flow in production today, and item 7 makes their failure mode worse. Items 1 and 2 are a disclosure risk while Premium is advertised as live. Items 3 and 6 are dead-code cleanup. There have been no commits for 65 days, so none of these has an owner yet.
## ISSUE:ROADMAP 2026-10-12 10:28 ▸ Weekly re-check: main is still at 626e2224, now 58 days without a commit. All six open gaps were re-verified against source and none is resolved

`main` HEAD is still `626e2224` (2026-08-15, "feat: homepage avocado hero, floating navbar, email cleanup"). `compare/626e2224...main` returns `ahead_by: 0` with an empty file list. This updates the 2026-10-05 entry. Every item below was re-read from source today.

1. **Pricing disclosure gap: still open.** `frontend/src/pages/Terms.jsx` still has the "Premium Features" section with the sentence "Contact us for details on available premium tiers and pricing." The date still reads "Last updated: April 2026", so the terms are now more than two quarters old. `FAQ.jsx` (`premium`, `generation-limit`) still describes a live, metered Premium tier, and no price appears anywhere on the site.
2. **Hard-coded rate limits: still open.** `FAQ.jsx` still has "Free users get 2 Premium and 3 Basic recipes per hour. Premium users get 5 Claude and 10 Basic per hour." written as static JSX. `_redirects` still proxies `/app-config` to `api.toifood.co.nz`, but the FAQ does not read from it.
3. **og-worker orphaned: still open.** Nothing calls `og-worker/`. The header comment in `frontend/functions/sitemap.xml.js` (line 4) still refers to `functions/recipe/[token].js`, which was deleted on 2026-08-02.
4. **assetlinks fingerprint placeholder: still open.** `frontend/public/.well-known/assetlinks.json` still has `sha256_cert_fingerprints: ["REPLACE_WITH_SHA256_FROM_PLAY_CONSOLE"]`. Android App Links for `com.toifood.app` cannot verify.
5. **AASA points at a removed route: still open.** `apple-app-site-association` still claims `"paths": ["/recipe/*"]` for `4NW9GRL499.com.toifood.app`. `App.jsx` registers only `/`, `/privacy`, `/policy`, `/terms`, `/faq` and `/contact`. The `/* /index.html 200` catch-all serves an empty SPA shell for `/recipe/*` when the app is not installed.
6. **AnnouncementNote stack orphaned: still open.** `App.jsx`, `main.jsx`, `Home.jsx` and `FAQ.jsx` import only React, the router, layout components and `useReveal`. Nothing imports `AnnouncementNote.jsx`/`.css`, `useAnnouncementNoteManager.js` or `utils/announcementNote.js`.

**Priority note:** items 4 and 5 break the mobile app's share and deep-link flow in production today. Items 1 and 2 are a disclosure risk while Premium is advertised as live. Items 3 and 6 are dead-code cleanup.
## ISSUE:ROADMAP 2026-10-05 09:53 ▸ First Q4 review: main still at 626e2224 (51 days, no commits). The three Q3 gaps carry over, and three new gaps were found: a placeholder assetlinks fingerprint, AASA paths pointing at a removed route, and an orphaned AnnouncementNote stack

`main` HEAD is still `626e2224` (2026-08-15). `compare/626e2224...main` returns `ahead_by: 0`, so the repo has gone 51 days without a commit. This is the first 2026Q4 entry. I re-checked all three gaps carried over from Q3 against the current source:

1. **Pricing disclosure gap, carried over and still unresolved.** `frontend/src/pages/Terms.jsx` line 21 still says "Contact us for details on available premium tiers and pricing". The `Terms.jsx` line 7 date still reads "Last updated: April 2026", so the terms have not been revised for two full quarters. `FAQ.jsx` line 9 (`premium`) and line 10 (`generation-limit`: "Free users get 2 Premium and 3 Basic recipes per hour. Premium users get 5 Claude and 10 Basic per hour.") still describe a live, metered Premium tier. No price appears anywhere on the site.
2. **Hard-coded rate limits, carried over and still unresolved.** The quota numbers in `FAQ.jsx` lines 9–10 are still static JSX. `frontend/public/_redirects` line 10 still sends `/app-config` to `https://api.toifood.co.nz/app-config`, so a runtime config source exists but the FAQ does not use it.
3. **og-worker orphaned, carried over and still unresolved.** `og-worker/` (`src/index.js`, `wrangler.toml`, `package.json`, `src/logo-small.png`, `@resvg/resvg-wasm`) still has no caller. The header comment in `frontend/functions/sitemap.xml.js` (lines 1–4) still refers to "functions/recipe/[token].js", which was deleted on 2026-08-02.

These are **new findings**. None appears in any prior ROADMAP ISSUE log:

4. **Android App Links unverified because the fingerprint is a placeholder.** In `frontend/public/.well-known/assetlinks.json`, `sha256_cert_fingerprints` is still the literal string `"REPLACE_WITH_SHA256_FROM_PLAY_CONSOLE"`. This has been the case since the file was added in `02402f00` (2026-05-04). Android cannot verify `com.toifood.app` against this domain, so App Links fall back to the browser or a disambiguation dialog. The Q3 ASSET logs listed this file as working "deep linking in place". That claim was wrong and should be treated as stale.
5. **The Apple app-site-association file points at a route this site no longer serves.** `frontend/public/.well-known/apple-app-site-association` still claims `"paths": ["/recipe/*"]` for `4NW9GRL499.com.toifood.app`. The `/recipe/:token` web route was removed on 2026-08-02 ("recipe pages now served by ts-toifood-app"). `App.jsx` has no matching route. When the app is not installed, the `_redirects` catch-all (`/* /index.html 200`) serves an empty SPA shell with a 200 status for any `/recipe/*` link. Either serve a web fallback or redirect for `/recipe/*`, or move the association to the domain that now serves recipe pages.
6. **The AnnouncementNote stack is orphaned.** `components/AnnouncementNote.jsx`, `components/AnnouncementNote.css`, `hooks/useAnnouncementNoteManager.js` and `utils/announcementNote.js` (the allergen WARNING and dietary HEADSUP notes) have no importer. `App.jsx`, `main.jsx` and every page (`Home`, `FAQ`, `Privacy`, `Terms`, `Contact`) import only React, `useReveal` and the router. The only consumer was `SharedRecipe.jsx`, deleted on 2026-08-02. The Q3 ASSET logs listed "AI-safety messaging implemented" as a live asset. That claim is stale, because no AI-generated recipe content is rendered on this site any more. Either delete the stack or confirm that the allergen warnings now live in ts-toifood-app.
