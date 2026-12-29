<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# Changelog

All notable changes to the hsh website, hshlib.com (formerly hshlib.one),
are documented here.

## [0.0.5] - Unreleased

In step with hsh 0.0.14.

### Fixed

- The site described hsh 0.0.10 as the latest release; 0.0.14 is, and
  the first since 0.0.10 with all five crates on crates.io. The header
  badge, install snippet, crate table, release verification commands
  (with the versioned binary name the 0.0.10 instructions lacked), the
  FAQ, the Rust version (1.89 for every crate since 0.0.13) and the
  changelog page (0.0.13 and 0.0.14) follow.

### Added

- Cloudflare Workers static assets host the site (WEBSITE-STANDARD
  section 1): `wrangler.jsonc` deploys `hshlib-preview` on workers.dev
  from `feat/**` pushes and `hshlib` on the `hshlib.com/*` route from
  `main`, through `.github/workflows/deploy-cloudflare.yml` (a dry run
  on pull requests). A missing page gets the site's 404 page with a 404
  status, and `worker/notFound.js` answers `/404` with a 404 too.
- `mise.toml` pins ssg 0.0.77, the version CI installs by SHA-256
  (was 0.0.69).
- The layouts are declared as `themes/hshlib` in ssg-themes; the
  quality gate fails when `_layouts/` differs from the theme at its
  pinned commit (`make theme-sync`).
- Dependabot keeps the SHA-pinned GitHub Actions current.
- `docs/WEBSITE-RUNBOOK.md`: the standard's runbook, ticked with
  evidence.

### Removed

- `.github/workflows/pages.yml`: `main` deploys the Worker only. The
  last GitHub Pages deployment stays as the fallback until hshlib.com
  is verified on the Worker, then the Pages site is deleted.

### Changed

- The Cloudflare Workers say what they are: `hshlib` is now `hshlib-site` and
  `hshlib-preview` is now `hshlib-site-preview`. The route and the site are
  unchanged.
- The layouts come from the renamed, brand-free `digest` theme
  (formerly `hshlib`) in ssg-themes.github.io. The product copy the
  old layouts printed now lives in each page's front matter, so the
  pages render as before.
- The build writes `public/` instead of `docs/`. `scripts/prune-output.py`
  drops what the host must not serve: nested sitemap and feed copies,
  the news sitemap, CNAME, ssg's build caches and `/404/` (the root
  `404.html` is noindex). `scripts/check-seo.py` fails the build on
  `index.html` links, development hosts and sitemap defects.
- The logo and favicon come from cloudcdn.pro, which the page CSP now
  allows for images. `/.well-known/ai-plugin.json` and `mcp.json` are
  off: the site has no such endpoints.
- `security.txt` is published at the root as well (ssg wrote an empty
  file there), and expires within a year.
- Titles of 60 characters or fewer and descriptions of 110 to 160
  characters on every page (WEBSITE-STANDARD section 4): five titles
  and eight descriptions were outside those bounds.

- The API guide moves from /documentation/ to /guide/. hshlib.com
  redirects /documentation to the API reference on docs.hshlib.com, so
  the page there could not be reached, and the sitemap, the footer and
  the Getting started link all pointed at a redirect.

## [0.0.4] - Unreleased

### Changed

- Re-themed the site with the cipher theme from the ssg-themes suite,
  replacing Prism. The accent colour tokens use the teal taken from the
  hsh logo; every other colour is cipher's. Content, URLs, structured data
  and the build checks are unchanged; the contrast gate now checks
  cipher's tokens, including the aliases its components use.
- Only the navigation, theme toggle, search and FAQ parts of cipher's
  `main.js` are kept; its password generator and the word list it carries
  have no use on this site.

## [0.0.3] - 2026-10-26 (merged, not tagged)

### Changed

- Serve the site at https://hshlib.com/, the homepage in hsh's own
  Cargo.toml, instead of hshlib.one: base URL, canonical and Open Graph
  URLs, the CNAME the build writes, robots.txt, security.txt and the README.

## [0.0.2] - 2026-10-26 (merged, not tagged)

### Changed

- Rebuilt the site with Static Site Generator 0.0.69 and the Prism theme,
  coloured from the hsh logo, replacing the 2023 Shokunin site.
- Rewrote every page from the hsh repository at version 0.0.12 and the
  0.0.10 release on crates.io: the site now describes the policy-based
  API, rehash on login, the pepper and the FIPS 140-3 mode, and drops the
  claim that hsh is quantum-resistant and the getting-started step that
  installed the site generator instead of the library.
- `make build` checks colour contrast (WCAG AAA), requires ssg's quality
  gate at 10/10, verifies every `#fragment` and SRI hash, renders one social
  image per page and runs `ssg audit`; the Pages workflow builds and deploys
  the result instead of uploading committed output.
- Removed Google Analytics and the third-party scripts the old pages
  loaded; the site sets no cookies.

## [0.0.1] - 2026-10-26 (merged, not tagged)

### Changed

- Licensed the site's source under Apache-2.0 OR MIT.
- Deployed GitHub Pages with GitHub Actions instead of from a branch.
