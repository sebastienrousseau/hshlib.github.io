<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# hshlib.com Website Runbook

Domain: hshlib.com · Repository: sebastienrousseau/hshlib.github.io · Worker: hshlib
Last verified: 2026-12-08

Part 2 of `WEBSITE-STANDARD.md`, filled in for this site. Output
directory: `public`. Security contact:
`https://github.com/sebastienrousseau/hsh/security/advisories/new` in the
site's `security.txt`; the zone's managed security.txt (which answers
`/.well-known/security.txt` on the live domain) names
`mailto:sebastienrousseau@users.noreply.github.com`. Policy:
<https://github.com/sebastienrousseau/hsh/security/policy> (site file),
<https://sebastienrousseau.com/about/#security> (zone file). Retired paths:
`/documentation` (and everything under it) to
<https://docs.hshlib.com/hsh/index.html>, a zone rule.

## 1. Hosting and deploy
- [x] Workers named by product and type
  (2026-12-29: `hshlib` is now `hshlib-site` and `hshlib-preview` is now
  `hshlib-site-preview`; earlier entries use the old names.)
- [x] wrangler config: preview and env.production, route hshlib.com/*
  (`wrangler.jsonc`: `hshlib-preview` on workers.dev, `env.production`
  `hshlib` with route `hshlib.com/*`, zone_name `hshlib.com`;
  2026-12-08 `npx wrangler@4.168.0 deploy --dry-run` passes for both).
- [x] not_found_handling 404-page; html_handling auto-trailing-slash
  (`wrangler.jsonc`; `worker/notFound.js` answers `/404` and `/404/`
  with status 404).
- [x] Deploy workflow: preview on pull requests, production from main
  (`.github/workflows/deploy-cloudflare.yml`: dry run on pull requests,
  preview on `feat/**` pushes, production on `main`; 2026-12-08 the
  `deploy` job on a535ddf deployed the preview, `validate` passed).
- [x] Deploy token created by the owner and stored as a secret
  (2026-12-08: the preview deploy on a535ddf authenticated with
  CLOUDFLARE_API_TOKEN and CLOUDFLARE_ACCOUNT_ID; values never read.
  `gh secret list` not run: gh was unavailable).
- [ ] GitHub Pages kept as fallback until one release has shipped.
  The Pages workflow is removed in 0.0.5, so main deploys only the
  Worker; the last Pages deployment stays configured as the fallback
  until the live domain is verified on the Worker, then the Pages site
  is deleted (`/tmp/hshlib.github.io/finish-release.sh`). Pending.

## 2. Cloudflare zone
- [ ] DNSSEC on, DS at registrar, AD returned. Pending: owner zone script
  (2026-12-08 the parent has a DS record, key tag 2371, and the zone
  serves DNSKEY and RRSIG records; the AD flag could not be read from
  this machine, whose resolver path strips it even for cloudflare.com).
- [ ] Apex and www proxied; verification records DNS-only. Pending: owner
  zone script (apex and www resolve to Cloudflare addresses; the record
  types and proxy flags need the API).
- [x] SPF -all, DMARC reject, null MX, empty DKIM (2026-12-08 `dig`:
  `v=spf1 -all`; `_dmarc` `p=reject; sp=reject`; MX `0 .`;
  `*._domainkey` `v=DKIM1; p=`).
- [x] CAA (2026-12-08 `dig CAA hshlib.com`: letsencrypt.org, pki.goog,
  ssl.com, digicert.com, comodoca.com, issue and issuewild).
- [ ] Full (strict), TLS >= 1.2, TLS 1.3, Always HTTPS, HTTPS rewrites.
  Pending: owner zone script (`http://hshlib.com/` answers 301 to
  https; the other settings need the API).
- [ ] HSTS 12 months, includeSubDomains, preload; preload list submitted.
  Pending: owner zone script (2026-12-08 the apex sends
  `max-age=31536000; includeSubDomains; preload`; preload list
  submission not checked).
- [x] Redirect 1: retired paths (/documentation), ordered first
  (2026-12-08 `https://hshlib.com/documentation/` answers 301 to
  `https://docs.hshlib.com/hsh/index.html`).
- [ ] Redirect 2: www to apex, one hop, both schemes. Pending: owner zone
  script (2026-12-08 `https://www.hshlib.com/about/?q=1` answers 301 to
  `https://hshlib.com/about/?q=1`; `http://www` first answers 301 to
  `https://www`, two hops).
- [ ] Redirect 3: /index.html to directory. Pending: owner zone script
  (2026-12-08 `/about/index.html` answers 200 on GitHub Pages and 307 on
  the Worker).
- [ ] Redirect 4: trailing slash. Pending: owner zone script (the Worker
  answers 307; the zone rule makes it one 301).
- [ ] Security headers rule, CSP covering every third-party host. Pending:
  owner zone script (2026-12-08 the apex sends nosniff, Referrer-Policy,
  Permissions-Policy and X-Frame-Options; the CSP comes from ssg's
  `_headers`, which Workers static assets apply, and from each page's
  meta CSP, which allows images from cloudcdn.pro).
- [ ] Cache rule for fingerprinted assets. Pending: owner zone script.
- [ ] WAF managed rules and the scanner/method block rule. Pending: owner
  zone script.
- [ ] Rate limit, log read after one week. Pending: owner zone script.
- [ ] Bot Fight Mode off, no AI-crawler block, Email Obfuscation off.
  Pending: owner zone script.
- [ ] security.txt: Contact, Policy, Expires. The site publishes
  `.well-known/security.txt` and the same file at `/security.txt`
  (Contact: GitHub security advisories of hsh, Policy: hsh's security
  policy, Expires 2027-12-01). On the live domain Cloudflare's managed
  security.txt answers `/.well-known/security.txt` instead (Contact
  mailto:sebastienrousseau@users.noreply.github.com, Expires 2027-10-30), so the two
  paths will differ once the Worker serves `/security.txt`. Pending:
  owner decision on which file stands.

## 3. Build
- [x] ssg at the latest release, pinned in mise (2026-12-08 the
  static-site-generator latest release is v0.0.77; `mise.toml` pins
  `cargo:ssg` 0.0.77; CI checks the archive SHA-256
  4e2633b0...5452, matched against the release asset's digest).
- [x] Post-build script idempotent; drops unpublished outputs
  (`scripts/prune-output.py`: a second run leaves the tree hash
  unchanged; drops nested sitemap/feed copies, news-sitemap.xml, CNAME,
  ssg build caches, `/404/`, the self-hosted logo; ai-plugin.json and
  mcp.json are off in `ssg.toml`).
- [x] No development host in the output (`scripts/check-seo.py` in
  `make build`: 0 problems).

## 4. Pages and SEO
- [x] Canonical, og:url, hreflang, sitemap and links use /x/
  (`scripts/check-seo.py`: 0 problems, 2026-12-08).
- [x] Titles <= 60, descriptions 110 to 160, unique (2026-12-08 scan of
  the 16 built pages after 0c1f945: all within bounds, no
  duplicates).
- [x] One h1 per page (same scan).
- [x] noindex on 404, thank-you and retired pages; not in the sitemap
  (404.html carries `noindex, follow`; sitemap lists 16 pages, no 404;
  the site has no thank-you page).
- [x] JSON-LD valid (`ssg audit` jsonld gate OK).
- [x] llms.txt (written by post-build.py from the sitemap entries).
- [x] Every external link 200; forms post to real endpoints (2026-12-08:
  49 unique absolute links, every external one 200 with
  `Accept: text/html`; the contact form posts to formspree.io).
- [ ] Image alt, width and height; social cards. The logo has alt,
  width and height and loads from cloudcdn.pro; every page has a
  1200x630 Open Graph card. Pending: the cards (`/og/*.png`) and the
  fallback `/images/screenshot.png` are served from hshlib.com, not
  cloudcdn.pro, until they are uploaded there.

## 5. Search consoles
- [ ] Google Search Console verified; sitemap submitted; old ones removed.
  Pending: owner (a google-site-verification TXT record exists).
- [ ] Bing Webmaster Tools verified; sitemap submitted. Pending: owner.
- [ ] Ahrefs Webmaster Tools verified; site audit run. Pending: owner
  (no ahrefs-site-verification TXT record found).
- [ ] Fixed issues sent for validation after the release. Pending: owner.

## 6. Release
- [ ] feat/v<next> pull request, preview checked, merged by the owner.
  PR #7 (feat/v0.0.5). Preview checked 2026-12-08 on
  hshlib-preview.team-rousseau-account.workers.dev at a535ddf: `/` 200,
  `/no-such-page` 404 with the site's 404 page (noindex), `/404` and
  `/404/` 404, all 16 sitemap URLs 200, `/about` and `/about/index.html`
  307 to `/about/`, `.ssg-plugin-cache.json`, `CNAME`, `/logo.svg`,
  `/about/sitemap.xml`, `ai-plugin.json` and `mcp.json` 404, no
  development host, logo from cloudcdn.pro, CSP from `_headers`.
  Pending: the theme pin (THEME_SHA), then the merge.

## 7. Verification (live domain, after deploy)
- [ ] Every check in WEBSITE-STANDARD.md section 7 passes. Pending.

## Log
- 2026-12-08: migration to Workers static assets prepared on
  feat/v0.0.5; zone checks above read with curl and dig.
