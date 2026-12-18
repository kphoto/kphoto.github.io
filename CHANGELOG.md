# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Optional handwriting font (ADR 0042):
  - `<kp-font-picker>` in the header next to the theme picker: "Standard
    font" or "Handwriting font", in English and Spanish;
  - choice stored as `font` in `kphoto:settings:v1`, applied before first
    paint as `<html data-font>`, with a preload of
    `public/fonts/regular.woff2` only for readers who chose it;
  - `[data-font='handwriting']` swaps `--font-body` (new `--font-sans`
    keeps the system stack); monospace text is unchanged; `size-adjust:
115%`; characters the font lacks (accents, `ñ`, `¿`, `¡`) fall back to
    the system font;
  - `FontController` and `FONT_FILES` in `src/client/font.ts`; shared
    `renderSettingSelect` and `defineSettingSelect` for both pickers;
  - unit tests (`font.test.ts`, settings, pre-paint script, components,
    routes) and e2e tests for choosing, reloading, switching back and
    combining with a theme.

- Labs (ADRs 0036–0038):
  - `/labs/` index and a "Labs" header link, in English and Spanish;
  - `/labs/flapping-airplane/`: an interactive explainer of the
    flappingairplanes.com animation — 28 drawings, play/pause, single-frame
    steps, frame scrubber, 1–60 fps, `<img>` / canvas / CSS-only rendering,
    a "Climb" slider using the original tilt and fade curves, a live
    `t × fps → frame` readout and a filmstrip;
  - `<kp-flipbook>`: scoped styles, CSS-only playback without JavaScript,
    reduced-motion start paused, off-screen loop pause; preferences in
    `kphoto:flipbook:v1`;
  - `src/lib/flipbook.ts`, `src/client/flipbook{Preferences,Controller,Element}.ts`,
    `src/components/flipbook.ts`, `src/pages/labs.ts`;
  - theme tokens `--ink-filter` and `--ink-blend`;
  - visible disclaimer: the drawings belong to Flapping Airplanes and are
    used for educational and demonstration purposes only;
  - unit tests and `tests/e2e/labs.spec.ts`.

- Narrated posts (ADRs 0034, 0035):
  - optional `narration` frontmatter on posts and translations, naming a file
    in `public/spoken/`; a missing file fails the build;
  - `<kp-narration>`: captioned native player, typed source, spoken `lang`,
    AI-voice note, no autoplay; post cards say "with audio";
  - speed stored as `playbackRate` in `kphoto:settings:v1`; position in
    `kphoto:listening:v1`;
  - English and Spanish narrations for `2026-10-08-clean-hands-clean-food`
    and `2026-10-09-the-temperature-danger-zone`;
  - unit tests and `tests/e2e/narration.spec.ts`.

- Ten-episode "Kitchen Fundamentals" series with Spanish translations
  (`content/blog/2026-10-08-…` through `2026-10-17-…`, plus `*.es.md`),
  publishing one episode per day via scheduled publishing (AI-written).
- Languages (ADRs 0026–0029, `docs/i18n.md`):
  - Spanish under `/es/`; English keeps every existing URL.
  - Typed catalogs `src/i18n/messages/{en,es}.ts` with per-key fallback
    marked `lang`, `Intl` plurals, numbers, dates and language names.
  - Sibling translation files `*.es.md` for posts and pages; optional `lang`
    frontmatter for posts written in another language.
  - Untranslated posts listed everywhere with a language badge, linking to
    the original; translated posts link back to theirs.
  - `<html lang dir>`, hreflang + `x-default` alternates, per-locale Atom
    feeds with `xml:lang`, sitemap `xhtml:link` alternates.
  - `<kp-language-switcher>`: endonym links, choice stored as `locale` in
    `kphoto:settings:v1`, "Read this page in …" suggestion from the stored
    choice or `navigator.languages`; no redirects.
  - Live statistics text localized via a `data-messages` attribute.
  - Spanish translations of the interface, About, Contact and
    `2026-03-22-good-morning` (AI-written).
- Build provenance: the footer links the commit the site was built from
  (`GITHUB_SHA`, else git with a "with local changes" flag) — ADR 0030.
- TypeScript 7.1 preview gate: `typescript-native-next`,
  `scripts/typecheck-next.sh`, a `check.sh` step and a CI step — ADR 0032.
- `kphoto/no-comments` ESLint rule, `noInlineConfig`, and
  `src/repoHygiene.test.ts` — ADR 0033.
- E2E: `tests/e2e/i18n.spec.ts` (language declaration, switching and memory,
  browser-language suggestion, localized navigation and feed, commit link).
- Unit tests for i18n, build info, locale suggestion, translations, settings.

### Changed

- Toolchain moved to the latest stable releases:
  - TypeScript 7.1.2 is the compiler (`typescript-native`); the 7.1
    preview gate, `typescript-native-next`, `yarn typecheck:next` and
    `scripts/typecheck-next.sh` are removed and `check.sh` has eight steps
    (ADR 0043, amending ADRs 0031 and 0032);
  - Vite 8.4.4, Vitest and @vitest/coverage-v8 5.1.2, ESLint 10.17.0,
    typescript-eslint 8.76.0, eslint-config-prettier 10.2.0, Prettier
    3.10.3, @types/node 26.6.12, Playwright 1.66.1 (image
    `v1.66.1-noble`, new digest), Yarn 4.19.0, corepack 0.37.0;
    `yarn.lock` regenerated, so transitive dependencies are current too.
- `.yarnrc.yml` preapproves TypeScript 7.1.2 and Playwright 1.66.1 by exact
  version so they install inside the 72-hour gate; `src/versionSync.test.ts`
  rejects stale or open-ended entries (ADR 0045, amending ADR 0014).
- typescript-eslint's experimental TypeScript 7.1 lint backend was
  evaluated and not adopted; the `@typescript/typescript6` facade stays
  (ADR 0044).
- Dependencies: Vite 8.3.8, Vitest and @vitest/coverage-v8 5.1.0, ESLint
  10.15.0, typescript-eslint 8.72.2, Prettier 3.10.1, @types/node 26.6.6.
  Playwright 1.65.1, with the `v1.65.1-noble` image pinned by digest in
  `compose.yaml` and `verify.yml`. typescript-eslint 8.73.0 waits for the
  72-hour gate.
- TypeScript 7.1 preview gate moves from `7.1.0-beta` to the nightly
  `7.1.0-dev.20261114.1`; no 7.1 release candidate exists (ADR 0032
  amendment).
- The theme picker renders through `renderSettingSelect`; `main.ts` no
  longer defines its own picker element.
- About pages list the font among the things stored in the browser.
- TypeScript 7.0.2 is the only compiler; `typescript` is now the official
  `@typescript/typescript6` facade used by typescript-eslint alone, replacing
  the `packageExtensions` block (ADR 0031 supersedes ADR 0006).
- VS Code uses the TypeScript native-preview extension
  (`js/ts.experimental.useTsgo`, `js/ts.tsdk.path`).
- Every relative import has an explicit `.ts` extension; minimal
  `tsconfig.json` (`module: preserve`, `allowImportingTsExtensions`, defaults
  dropped). Vite's native config loader warnings are gone.
- Every comment removed from TypeScript, CSS, shell, YAML, SQL and ignore
  files (`export.sh` exempt).
- `SiteConfig`: `language` and `description` replaced by `defaultLocale`,
  `locales` and the `site.description` message.
- Components and pages take a `RenderContext`/`PageContext` with a
  translator and locale-aware `href()`.
- Dependencies: Vitest 5.0.5, @vitest/coverage-v8 5.0.5, ESLint 10.13.0,
  typescript-eslint 8.72.0, Vite 8.3.5, Playwright 1.64.1 (image
  `v1.64.1-noble`), Prettier 3.9.10, @types/node 26.6.5, Yarn 4.18.1.
- TypeScript 7.1 preview gate moves from the `7.1.0-dev.20261003.1` nightly
  to `7.1.0-beta` (ADR 0032 amendment).
- `vite.config.ts` uses `build.rolldownOptions`; `rollupOptions` is
  deprecated in Vite 8.3.5 (ADR 0005 amendment).
- GitHub Actions: `actions/setup-node` v6 → v7.
- The theme-init test evaluates the script with `node:vm`.
- CI runner-hosted jobs use Node 26 LTS from the new `.node-version`; the
  e2e job uses the image's Node and no longer runs `actions/setup-node`
  (ADR 0041). Yarn and corepack downloads are cached with `actions/cache`
  v6.

### Fixed

- `verify / e2e` failed with `corepack: not found`: the
  `v1.64.1-noble` image was republished with Node 26, which no longer
  bundles corepack. `scripts/lib.sh` now installs a pinned corepack
  (0.36.0) into `~/.cache/kphoto` and shims the `packageManager` Yarn first
  on `PATH`, also shadowing the image's classic Yarn; no workflow,
  compose service or README step runs `corepack enable` any more
  (ADR 0039).
- Local runs did not catch it because podman reused its older copy of the
  same tag. The image is now pinned by tag and digest in `compose.yaml` and
  `verify.yml` (ADR 0040).
- `src/versionSync.test.ts` guards the digest pin, identical images, exact
  corepack and Yarn pins, the absence of direct corepack calls and the
  `.node-version` contract.

## [0.1.0]

### Added

- Optional live statistics backed by the free-tier Supabase project
  "colorado" (ADRs 0022–0025):
  - The footer shows readers on the site and on this page right now, plus
    page views in the last 24 hours.
  - New `/live/` page with site totals, the 25 busiest pages and a
    plain-language account of what is collected.
  - The feature is strictly non-blocking:
    - hidden until a request succeeds;
    - 5 s timeouts;
    - a circuit breaker persisted in localStorage
      (`kphoto:live-stats:retry-after:v1`) that stops every page trying for
      ten minutes after three failures, or immediately on a 4xx such as a
      bad key, missing functions or the free tier's 402.
  - Privacy by construction:
    - an in-memory per-page-view UUID;
    - no IPs, cookies or stored identifiers;
    - per-minute view counters deleted after 25 hours;
    - visits counted only on the production origin, and never under
      automation or Global Privacy Control.
  - The client talks to PostgREST with plain `fetch` — no Supabase SDK, still
    zero runtime `dependencies`.
  - Off until `siteConfig.liveStats.publishableKey` is set.
- `docs/supabase/live-stats.sql` — an idempotent schema to paste into the
  Supabase SQL editor. It creates:
  - a private `kphoto_stats` schema with two `UNLOGGED` tables;
  - four `SECURITY DEFINER` RPC functions granted to `anon` only;
  - fair-use caps;
  - pg_cron retention jobs, including pruning pg_cron's own run log.

  It was verified on PostgreSQL 16 with pg_cron and against PostgREST 14.18.
  `docs/supabase/live-stats-teardown.sql` removes it all.

- `docs/live-stats.md` runbook: switching on, checking with curl, free-tier
  costs, recovery, switching off.
- New client modules with injected dependencies and unit tests:
  - `src/client/liveStats.ts` (validation, tracking policy, formatting);
  - `liveStatsApi.ts`;
  - `circuitBreaker.ts`;
  - `livePoller.ts`;
  - `liveTestDoubles.ts` (manual clock, scheduler and lifecycle fakes).

  The DOM glue is in `browser.ts` and `liveStatsElements.ts`. There is a
  server component, `src/components/liveStats.ts`, and a page,
  `src/pages/live.ts`. `liveStatsEnabled()` in `src/lib/config.ts`.

- Unit tests grow from 158 to 285.
- `tests/e2e/fixtures.ts`: every e2e test now runs with any `*.supabase.co`
  request aborted, so the whole suite proves the site works with the backend
  down.
- New e2e test asserting pages load nothing from any foreign origin.
- `tests/e2e/live.spec.ts` covers:
  - the footer line;
  - apikey-only authentication;
  - that automated browsers never write;
  - the breaker persisting across pages;
  - the board rendering and dropping unsafe paths;
  - the unavailable and empty states;
  - the switched-off build.

- Scheduled publishing (ADR 0021): a post dated in the future is validated
  on every build but excluded from the site — pages, feed and sitemap — until
  its date arrives in the site's time zone (`siteConfig.timeZone`, new). The
  deploy workflow now also runs on a daily cron (05:10 UTC, just past
  midnight US-Eastern) so each scheduled post goes live on its date without
  a commit; `KPHOTO_SHOW_FUTURE=1` lets the dev server preview scheduled
  posts. New pure helper `isoDateInTimeZone` in `src/lib/dates.ts`;
  `loadSiteModel` takes an optional `publishedThrough` cutoff.
- Twenty-episode "Photography Fundamentals" series
  (`content/blog/2026-07-13-…` through `2026-08-01-…`), publishing one
  episode per day via the scheduling above.
- Containerised end-to-end testing: `compose.yaml` (services `e2e`, `dev`,
  `preview`) on the official pinned Playwright image, driven by podman
  compose (docker also works), plus the `scripts/test-e2e-container.sh`
  wrapper and a CI `e2e` job running in the same image (ADR 0017).
- `src/versionSync.test.ts` — unit test that fails when the Playwright
  container image pins in `compose.yaml` or `.github/workflows/verify.yml`
  drift from `devDependencies["@playwright/test"]`.
- `./check.sh --e2e-host` flag; `./check.sh` now prefers the containerised
  e2e run when podman (or `$CONTAINER_ENGINE`) is available.
- `scripts/dev.sh` and `scripts/preview.sh` forward extra arguments to Vite
  (the compose services use this to bind `0.0.0.0`).

### Changed

- `renderSiteFooter(config, buildYear, currentPath)` takes the current page
  path (for the live line). The never-throwing localStorage wrapper moved from
  `main.ts` to `src/client/browser.ts` as `browserStore`.
- The client bundle grows from 0.77 kB to 3.70 kB gzipped (ADR 0022 records
  why a lazily loaded chunk was tried and rejected).
- ADR 0004 amended: one sanctioned foreign origin for live statistics.
- ADR 0010 amended: the e2e suite runs with the backend unreachable.
- ADR 0013 amended: a second, non-settings localStorage key.
- About page: live statistics, and what the browser stores.

- The home-page e2e scenarios are content-agnostic (ADR 0010 amendment):
  "navigates from a post card to the post" derives the expected URL and
  title from the first card instead of naming a specific post, and the card
  count comes from `siteConfig.postsOnHome`. Previously the test hard-coded
  a post that new content had displaced from the home page, timing out in
  all four browser projects.
- Routine dependency bumps past the 72-hour quarantine, exactly as ADR 0014
  scheduled: vite 8.1.3 → 8.1.4, prettier 3.9.4 → 3.9.5. eslint 10.7.0 and
  typescript-eslint 8.64.0 remain quarantined at the time of this change
  (yarn refuses them with `YN0016`) and stay at 10.6.0 / 8.63.0 until the
  next routine `yarn up`.
- Reduced-motion visitors no longer engage the view-transition machinery at
  all: the `@view-transition { navigation: auto }` opt-in now lives inside
  `@media (prefers-reduced-motion: no-preference)`, replacing the previous
  approach of zeroing the `::view-transition-*` animations after the
  transition had already started (ADR 0018).
- `repo_root()` in `scripts/lib.sh` derives the repository root from the
  script's own location instead of `git rev-parse`, so it behaves
  identically on the host, under podman, and in CI containers where git's
  dubious-ownership protection previously made it print a spurious
  `[error] not inside a git repository` (ADR 0020).

### Fixed

- `yarn install` is warning-free again: the ADR 0006 packageExtensions realm
  now also gives `typescript-eslint` (the meta package) and
  `@typescript-eslint/utils` the nested `typescript@6.0.3` fallback, which
  satisfies their `typescript` peer edge and removes the `YN0002`/`YN0086`
  post-resolution warnings (ADR 0006 amendment).
- `.yarnrc.yml` carries `npmMinimalAgeGate: 4320` again. ADR 0014 documents
  the 72-hour supply-chain quarantine as accepted policy, but the setting
  itself had been lost from the config; restored and verified (a 2-hour-old
  release is refused with `YN0016: … quarantined`).
- Stale ADR references in `.yarnrc.yml` comments now point at the real
  files (`0006-dual-typescript-toolchain.md`,
  `0014-yarn-and-dependency-policy.md`).
- Containerised chromium and mobile-chrome e2e runs no longer freeze for
  30 s on "header navigation reaches every section": the real Chromium
  build reproduced the Headless Shell's view-transition rendering stall
  inside the Playwright container, so the Playwright config now emulates
  `prefers-reduced-motion: reduce` in every project and — with the opt-in
  motion-gated — navigations under test never enter the transition
  pipeline (ADR 0018, amending ADR 0016).
- Firefox launches again in the CI `e2e` container job: GitHub points
  `$HOME` at `/github/home`, which the job's root user does not own and
  which Firefox refuses to run under; the job now pins `HOME=/root`,
  Playwright's documented workaround (ADR 0019).
- Chromium and mobile-chrome e2e runs no longer time out on "header
  navigation reaches every section": the site's cross-document view
  transitions freeze Chrome Headless Shell's rendering loop after
  link-click navigations, so the chromium projects now run the real
  Chromium build in "new headless" mode via `channel: 'chromium'`
  (ADR 0016). Browser installs skip the now-unused shell (`--no-shell`).

## [0.1.0] - 2026-07-09

### Added

- Static site generator written from scratch in TypeScript 7 as a Vite plugin:
  dev server renders every route live from `content/`, production build writes
  every page, `404.html`, `feed.xml` and `sitemap.xml` with hashed asset names.
- Hand-rolled content pipeline with zero runtime dependencies: YAML subset
  parser, frontmatter reader, markdown renderer with HTML escaping and URL
  sanitisation, reading-time estimator.
- Content model: date-stamped post URLs (unique per day, duplicate titles
  allowed across days), required tags, optional series with validated unique
  episode numbers, authors as YAML files, standalone markdown pages.
- Aggregated build-time content validation with file-scoped error messages
  and a friendly in-browser error page during development.
- Pages: home (hero + latest posts), blog index, post detail with series
  navigation and author card, tag index/detail (newest first), series
  index/detail (episode order), author index/detail, about, contact, 404.
- Reusable components with scoped styles via declarative shadow DOM: header
  (wordmark + nav + theme picker), footer (GitHub repository highlight,
  license and AI-disclosure line), post card, post meta, series nav, author card.
- Theming: light, dark, solarized light, solarized dark and system, resolved
  before first paint, persisted in one versioned localStorage key, following
  the OS while set to system; all colour pairs verified against WCAG AA.
- Accessibility: skip link, focus-visible styles, aria-current navigation,
  labelled controls, reduced-motion handling; cross-document view transitions.
- Atom feed and sitemap generation.
- Test suite: 147 Vitest unit tests co-located with the code, plus a
  Playwright end-to-end suite (chromium, firefox, webkit, mobile) covering
  navigation, ordering rules, theming persistence and 404 behaviour.
- Tooling: TypeScript 7 native compiler for type-checking with a side-by-side
  TypeScript 6 install for typescript-eslint (ADR 0006), ESLint 10 strict
  type-checked config, Prettier, Yarn 4 via corepack, exact-pinned versions.
- `scripts/` suite and root `check.sh` mirroring CI exactly; slim GitHub
  Actions workflows that only call those scripts; GitHub Pages deployment on
  every push to `main`.
- Documentation: README with prominent AI/LLM assistance disclosure,
  architecture and content-authoring guides, and ADRs 0001–0015.
- Ignore generated .pnp files when generating `dump.txt` using `export.sh`

### Fixed

- Corrected the `kphoto-team` author file, which carried a bio and e-mail
  address copy-pasted from an unrelated project.

[Unreleased]: https://github.com/kphoto/kphoto.github.io/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/kphoto/kphoto.github.io/releases/tag/v0.1.0
