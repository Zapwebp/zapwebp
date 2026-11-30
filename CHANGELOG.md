# Changelog

This changelog records the changes included in each Zapwebp version.

## [Unreleased]

### Added

- **`@zapwebp/ui` UI Kit Expansion & Framework Adapters**:
  - **New Framework Adapters**: Added official adapters and typed declarations for **Solid.js** (`@zapwebp/ui/solid`), **Astro** (`@zapwebp/ui/astro`), and **Angular** (`@zapwebp/ui/angular`), augmenting existing React, Vue, Svelte, and Blade integrations.
  - **5 Core Conversion UI Primitives**: Introduced standalone component renderers, Web Components, and CSS tokens for:
    - `ZapFormatSelector` (`<zap-format-selector>`): Accessible segmented format picker with keyboard shortcuts (1–4) and lossless badges.
    - `ZapQualitySlider` (`<zap-quality-slider>`): Accessible slider with live percentage indicator and contextual lossless status.
    - `ZapDiffViewer` (`<zap-diff-viewer>`): High-contrast split visual diff comparison with checkered alpha backdrop.
    - `ZapFileCard` (`<zap-file-card>`): Converted asset card featuring thumbnail preview, dimensions, delta badges, and action toolbar.
    - `ZapBatchBar` (`<zap-batch-bar>`): Batch conversion summary toolbar featuring aggregate size savings, Add more, Download all (ZIP), Delete all, and grid/list view toggles.
  - **Blade Component Templates**: Added Blade templates for Laravel in `packages/ui/src/frameworks/blade/` (`format-selector.blade.php`, `quality-slider.blade.php`, `diff-viewer.blade.php`, `result-card.blade.php`, `batch-bar.blade.php`).
  - **Custom Element Registry**: Registered all 5 components in `packages/ui/src/components/custom-elements.js`.

- **Brand Logo Integration in Minimal Footers (`public/`, `zapwebp-docs/`)**:
  - **Visual Identity Alignment**: Integrated the official Zapwebp SVG logo (`zapwebp.svg`) across all minimal footers in both the main web converter (`public/index.html`, `public/styles.css`) and the documentation hero landing page (`zapwebp-docs/index.html`, `public/hero.html`, `zapwebp-docs/public/hero.html`).
  - **Ergonomic Brand Lockup**: Styled `.footer-brand-link` with `inline-flex` vertical centering, 20–22px SVG icon dimensions, and smooth hover transition to primary brand green.

- **Web UI Responsiveness & Touch Ergonomics (`public/styles.css`)**:
  - **Fluid 2-Column Mobile Grid**: Preserved clean 2-column layout (`repeat(2, minmax(0, 1fr))`) between 340px and 640px, ensuring compact card arrangement on mobile devices without vertical ballooning.
  - **Mobile Dialog Viewport Clamping**: Clamped `.crop-dialog` and `.reports-modal-panel` to `95vw` and `92dvh` with smooth momentum-scrolling aspect ratio pills and responsive metrics grid.
  - **44px Touch Targets & Action Stacking**: Ensured all action buttons on `.result-card`, `.batch-header-bar`, `.crop-dialog`, and `.reports-modal-panel` meet WCAG 2.2 AA 44×44px minimum tap target requirements.

- **Documentation Architecture & Ecosystem Directory Relocation**:
  - **Clean Documentation Footer (`zapwebp-docs/src/render.ts`)**: Removed the heavy 4-column sitemap grid ("Explore Zapwebp Architecture & Ecosystem") from the bottom of documentation articles (`/docs`, `/mcp`, etc.), resolving bottom clutter while preserving the helpful article meta row (raw markdown link, GitHub issue link, translation contribution, and back-to-top action) alongside the brand and zero-telemetry trust bar.
  - **Landing Page Ecosystem Directory (`public/hero.html`, `zapwebp-docs/index.html`)**: Transferred the full 4-column directory (`Core Engine`, `Plugins & Frameworks`, `Developer SDKs & API`, `Platform & Governance`) to the landing page right after the Quick Start section, styled with tactile card surfaces, tokenized borders, badges, and responsive multi-column layouts.
  - **Docs Delivery Engine Integration (`@zapwebp/docs`)**: Added root and docs app `docs.config.json` configurations connecting the `@zapwebp/docs` delivery engine to documentation build and verification workflows.

- **Tactile Refraction, Rim Light & Reflection Design System**:
  - **Specular Highlights & Rim Light (`public/styles.css`, `public/tokens.css`)**: Implemented high-contrast physical depth with razor-sharp 1px top rim highlights (`--rim-highlight`), inset dual-bevel rim lighting (`--rim-light`), ambient shadows, and top-lit glass specular refraction gradients (`--glass-refraction`) across all cards (`.guarantee-card`, `.cockpit-bar`, `.converter-card`, `.single-result-card`, `.feature`, `.code-terminal-card`).
  - **Light Mode Contrast Harmonization**: Solved light mode theme drift by declaring explicit semantic surface tokens (`--bg-card`, `--bg-card-elevated`, `--bg-muted`, `--border-rim`, `--border-subtle`, `--text-secondary`, `--green-text`), eliminating hardcoded dark defaults that previously caused black card backgrounds and unreadable dark-on-dark text in light mode.
  - **Objective Engineering Copy Polish (`public/index.html`)**: Eliminated hype, ego, and buzzword phrasing across the Guarantees and technical overview sections; replaced with calm, factual engineering specifications detailing deterministic standards, alpha channel verification, and client-side execution boundaries.
  - **Mobile Responsive Layout & Touch Targets**: Enhanced fluid responsiveness on mobile viewports (<640px and <480px) with single-column card stacking, 44px minimum touch targets across pills and toggles, and seamless horizontal containment.

- **shadcn/ui Minimal Clean Design System & Custom Documentation Components**:
  - **Custom Component Pipeline (`zapwebp-docs/src/render.ts`)**: Added support for YAML frontmatter headers (`title`, `description`) and JSX-compatible documentation primitives: `<Callout>` (with emerald and dark mode styling), `<LinkedCard>` (interactive card grids with subtle lift and border transitions), and `<Button asChild>` actions.
  - **Minimalist Design Tokens & Styles (`zapwebp-docs/public/docs.css`)**: Styled `.shadcn-callout`, `.shadcn-linked-card`, `.shadcn-btn`, and responsive grid utilities (`.grid`, `.gap-4`, `.gap-6`, `.sm:grid-cols-2`, `.sm:grid-cols-3`) adhering to WCAG 2.2 AA contrast standards.
  - **Index Page Experience Polish (`content/index.md`)**: Restructured documentation index with a prominent emerald callout, Starting Point cards (`Web Converter`, `Use the CLI`, `AI Agents (MCP)`), and Choose Your Framework card grid (Next.js, Vite, Laravel, VS Code).
  - **CLI Reference Polish (`content/cli.md`)**: Elevated CLI documentation with starting point execution cards, structured subcommand reference breakdown (`init`, `undo`, `redo`, `inspect`), and complete option matrices.
  - **Full Documentation Mirror Parity**: Propagated updates across all 4 canonical mirror trees (`content/`, `zapwebp-docs/content/`, `zapwebp-docs/public/content/`, and Tagalog mirrors in `locales/tl/docs/`, `zapwebp-docs/public/locales/tl/docs/`, `public/locales/tl/docs/`), verified by automated byte-for-byte synchronization tests.

- **Hero Landing Page for Documentation Portal**:
  - **Standalone Hero Page (`public/hero.html`)**: Added a zero-framework, token-driven hero landing page at `zapwebp-docs/public/hero.html` featuring a prominent brand tagline ("Convert correctly."), 6 surface highlight cards (Browser, Terminal, AI Agents, Build Tools, Storage Adapters, Inspector), interactive terminal quick-start with one-click copy, and primary CTA directing visitors to `/docs`.
  - **Vercel Routing Governance**: Updated `zapwebp-docs/vercel.json` rewrites to map `/` to `/hero.html` while preserving catch-all `/index.html` for documentation SPA paths (`/docs`, `/cli`, `/mcp`, `/plugins/*`).
  - **Two-Way Navigation Flow**: Updated docs SPA brand lockup in `zapwebp-docs/src/shell.ts` to link to `/` and configured `zapwebp-docs/src/router.ts` to permit full native navigation to `/` without SPA event interception.
  - **Semantic SEO & Agent Discovery**: Incorporated `SoftwareApplication` JSON-LD schema, Inter & JetBrains Mono typography, dark mode synchronization (`localStorage` and `prefers-color-scheme`), and agent links (`/llms.txt`).

- **Universal Stability, Performance & Reliability Contract**:
  - **Nine Universal Promises**: Codified measurable contracts across all surfaces (Correctness, Determinism, Stability, Performance, Accessibility, Reliability, Optimization, Security, Reversibility) into canonical documentation ([content/reliability.md](content/reliability.md)) and mirrors.
  - **Per-Surface Performance Budgets**: Defined exact performance and memory budgets for Web (FCP < 0.8s, TTI < 1.2s, CLS < 0.02, initial JS bundle < 40KB gzipped), VS Code Extension (activation < 100ms, single file < 100ms, memory < 80MB), Core Engine (cold start < 250ms, SVG→WebP < 25ms, PNG→WebP < 80ms), and GitHub Actions (startup < 5s, 100 SVGs < 30s).
  - **Public Reliability Dashboard Expansion**: Expanded the public dashboard to report verified uptime, test cycles, adversarial defense, and memory soak metrics across all primary platform surfaces and plugins.

### Fixed

- **Mobile List View & Grid View Ergonomics & Horizontal Overflow (`public/app.js`, `public/styles.css`)**:
  - **List Mode Horizontal Overflow & Viewport Centering**: Resolved mobile layout blowout where long unbroken filenames and four wide text buttons expanded the list row beyond viewport width, causing the centered container to push the header, thumbnails, and filenames off-screen to the left.
  - **Adaptive Two-Tier Mobile List Row**: Refactored `.result-list-row` to wrap thumbnail, truncated filename, savings pill, and size string in a top `.list-row-main` flex tier, while collapsing action buttons into a balanced 4-button touch bar (`Preview`, `Crop`, `Download`, `Delete`) with hidden text labels, centered icons, and equal `flex: 1` width.
  - **Grid Mode Size Text Line-Break Prevention**: Fixed typographic wrapping where `1.7 MB` broke across two lines (`1.7` on line 1 and `MB` on line 2 with `+1808%` alongside it). Enforced `white-space: nowrap;` on `.result-size-text` and `.list-row-sizes`, inserted non-breaking spaces in `formatKb` (`0\u00A0KB`, `Math.round(kb)\u00A0KB`, `(kb / 1024).toFixed(1)\u00A0MB`), and stacked `.result-meta` into a clean column on viewports under 480px.
  - **Batch Header Bar Mobile Hierarchy**: Restructured `.batch-actions-cluster` on mobile viewports (<640px) so the primary action (`Download all (ZIP)`) takes full width (`order: -1; width: 100%`) on row 1, while `Add more`, `Delete all`, and the grid/list view switcher cleanly balance across row 2.
  - **Container Width Safeguards**: Enforced `box-sizing: border-box; max-width: 100%; min-width: 0;` across `.tool-workspace`, `.converter-card`, `.dropzone-area`, `#results`, and `.results-container` to guarantee zero horizontal shifting or overflow across all mobile screens.

- **Header Language Picker Backdrop & Clean Minimal Footer (`public/`, `zapwebp-docs/`)**:
  - **Transparent Language Backdrop**: Replaced dark tinted overlay (`rgba(0, 0, 0, 0.45)`) and 2px blur with a transparent, non-intrusive backdrop (`background: transparent; z-index: 9998;`) in both `public/styles.css` and `zapwebp-docs/public/docs.css`. Opening the language dropdown no longer dims the header or blurs page content.
  - **Dangling Footer Links Removal**: Removed stray duplicate `<a>` tags and redundant unclosed container tags outside `</footer>` in `public/index.html` that previously rendered unstyled blue links at the bottom left of the screen.

- **CSS Syntax & Mobile Dropdown Placement**:
  - **Syntax Correction**: Removed a stray closing curly brace in `public/styles.css` that prematurely terminated a `@media` query and caused downstream CSS parser errors.
  - **Header-Relative Dropdown Anchoring**: Updated `.lang-dropdown-menu` across `public/styles.css` and `zapwebp-docs/public/docs.css` to use relative anchoring (`position: absolute; top: calc(100% + 8px); right: 0;`), preventing status bar and safe-area header clipping on mobile screens.
  - **WCAG Contrast Harmonization**: Aligned `--gray-600` token to `#575c50` in `zapwebp-docs/public/tokens.css` to guarantee WCAG 2.2 AA contrast ratios on light surfaces.
  - **Route Aliasing**: Corrected route mapping in `zapwebp-docs/src/routes.ts` so `/lock` accurately routes to `/plugins/lock` (idempotent lock plugin) while `/target-lock` routes to `/lock-target`.
  - **Empty Document Guard**: Added validation in `renderDoc` (`zapwebp-docs/src/render.ts`) to reject zero-length markdown payloads and ensure breadcrumbs remain active on fetch error.

### Added

- **Mobile Responsive Language Picker & Stacking Context Isolation**:
  - **Occlusion & Clipping Remediation**: Resolved mobile language dropdown clipping and header occlusion across both `zapwebp-docs` and the main web converter (`public/`).
  - **Fixed Viewport Anchoring**: Configured mobile language dropdown menus with `position: fixed` (`top: 58px; right: 12px; z-index: 9999; width: 230px;`), isolating the dropdown from `.site-header`'s `height: 52px` box bounds and `backdrop-filter` compositing boundary on mobile viewports.
  - **Touch Dismissal & WCAG 2.2 AA Targets**: Added a full-viewport touch backdrop (`.lang-dropdown-backdrop`) for seamless outside-click dismissal, with 44px minimum touch targets (`min-height: 44px`) across all dropdown options.
  - **Robust Fallback & Error Containment**: Updated `renderDoc` in `zapwebp-docs/src/render.ts` to assert that localized markdown responses are not HTML SPA rewrites before parsing, and verified error boundaries in `router.ts` to prevent blank document states.

- **Automated Documentation CI Regression Guards & Synchronization Validation**:
  - **Structure Guard (`scripts/validate-docs-structure.js`)**: Validates that all 47 technical documents strictly include `Covers:`, `Does not cover:`, and `Applies to:` in lines 1–10 and an H1 title, while asserting that the 7 legal and informational documents (`about.md`, `privacy.md`, `terms.md`, `security.md`, `code-of-conduct.md`, `contributing.md`, `translators.md`) do not contain technical metadata headers.
  - **Link Guard (`scripts/validate-docs-links.js`)**: Scans all 162 documentation files across content and mirror trees, extracting 700+ internal links and failing the build if any link targets a raw `.md` extension instead of clean SPA route slugs.
  - **Mirror Synchronization Guard (`scripts/validate-docs-sync.js`)**: Asserts 100% SHA-256 byte-for-byte exact synchronization across `content/`, `zapwebp-docs/content/`, `zapwebp-docs/public/content/`, `locales/tl/docs/`, `zapwebp-docs/public/locales/tl/docs/`, and `public/locales/tl/docs/`.
  - **CI Workflow Integration (`.github/workflows/ci.yml`)**: Added dedicated pre-build steps ensuring any documentation structural drift, raw markdown link, or mirror disparity immediately fails the build.
  - **Developer Tooling (`package.json`)**: Added npm scripts `pnpm run validate:docs`, `pnpm run validate:docs:structure`, `pnpm run validate:docs:links`, and `pnpm run validate:docs:sync`.
- **VS Code Extension ICO/CUR Support & Full Platform Parity (`zapwebp-vscode` v1.4.0)**:
  - **ICO/CUR Container Generation & Extraction**: Full integration of `@zapwebp/format-ico` into the VS Code extension. Enables converting vectors and rasters into multi-resolution `.ico` bundles (`16x16`, `32x32`, `48x48`, `64x64`, `128x128`, `256x256`, or custom user-specified sizes via QuickPick), and extracting individual or all frames from `.ico` and `.cur` containers into PNG or WebP. Added `zapwebp.convertToIco` command.
  - **Target Lock Policy Enforcement**: Automatically detects `.zapwebp/config.json` in the workspace root, defaults the Zap menu to the locked target format, rejects non-compliant conversion requests with `E_FORMAT_REJECTED`, and displays a persistent status bar indicator (e.g. `⚡ Zapwebp: WebP lock active`).
  - **Target-Size Compressor**: Integrated `@zapwebp/compressor` via `zapwebp.convertCompress` ("Zap to specific size..."), prompting users for exact size budgets (e.g. "500 KB", "1.5 MB") and applying binary search quality optimization and adaptive downscaling with `E_TARGET_UNREACHABLE` handling.
  - **Crop & Aspect Ratio Controls**: Added `zapwebp.convertWithOptions` ("Zap with options...") QuickPick workflow for aspect ratio cropping (`1:1` avatar, `16:9` hero, `4:3`, `3:2`) powered by `@zapwebp/crop`.
  - **Idempotent Lock Verification**: Checks sibling destination files for embedded `zapwebp:lock` fingerprints before conversion; skips redundant identical conversions while allowing deliberate new derivative generation.
  - **Folder Batching for ICO/CUR**: Enhanced `scanFolder` and `convertFolder` to discover and convert mixed folders containing `.ico` and `.cur` assets.
  - **New Extension Configuration Settings**: Added `zapwebp.icoPreset`, `zapwebp.compressorEnabled`, `zapwebp.targetLockEnabled`, and `zapwebp.deleteOriginal`.

## [2.28.0] - 2026-11-21

### Added

- **Intent-Aware Conversion Lock & Format Derivatives (`@zapwebp/lock`)**:
  - **Intent-Aware Skip Logic (`shouldSkipConversion`)**: Refined the conversion lock engine to distinguish between redundant conversions (e.g. WebP → WebP with identical options) and deliberate new derivative creations (e.g. WebP → AVIF or WebP → PNG). Requests for a different format return `{ skip: false, reason: 'new_target_format_requested' }` instead of blocking re-conversion.
  - **Explicit Format Storage (`targetFormat`)**: Updated `createLockFingerprint` and `LockMetadata` schema to explicitly persist `targetFormat` inside the container fingerprint with automatic fallback normalization for legacy locks.
  - **Independent Locks & Zero Silent Overwrites**: Each derivative format maintains its own dedicated, non-conflicting lock, preventing multi-format responsive assets from interfering with or overwriting one another.
  - **CLI & MCP User Feedback**: Integrated "New derivative created" notification feedback into CLI batch reporting and MCP tool responses when deliberate format derivations occur.
  - **Comprehensive Verification Suite**: Added 12 package-level tests and end-to-end integration tests verifying format switching, identical skip logic, options mutation detection, and multi-format safety.
- **Exhaustive Documentation Audit, Standardization & Legal Separation**:
  - **Legal & Informational Document Segregation**: Formally separated 7 legal, policy, and informational documents (`about.md`, `privacy.md`, `terms.md`, `security.md`, `code-of-conduct.md`, `contributing.md`, `translators.md`) from technical developer templates (`Covers:`, `Does not cover:`, `Applies to:`, `## Quick start`, `## What it does`, `## Errors`, `## For agents`). Re-authored all 7 documents in structured, legally sound, and professional formats under Republic of the Philippines jurisdiction (R.A. 10173 DPA 2012) and ISO/IEC 27001/27017 security standards.
  - **Comprehensive Project History**: Rewrote `about.md` to comprehensively detail the history and engineering evolution of Zapwebp from its inception solving the infamous SVG-to-WebP "black background bug" to its current multi-format image infrastructure suite.
  - **Internal Link Cleanliness**: Converted all 45+ `.md` relative link endings across documentation files to SPA-compatible path slugs (e.g., `/convert` instead of `convert.md`), preventing raw markdown downloads during web navigation.
  - **Complete Error Catalog Synchronization**: Fully synchronized `content/errors.md` and `locales/tl/docs/errors.md` with all 54 error codes defined in `@zapwebp/shared/src/errors.js`.
  - **Full Mirror Parity**: Synchronized all 54 English and 54 Tagalog documents across `content/`, `locales/tl/docs/`, `zapwebp-docs/content/`, `zapwebp-docs/public/content/`, `zapwebp-docs/public/locales/tl/docs/`, and `public/locales/tl/docs/`.
- **Comprehensive Internationalization (i18n) & Localization Overhaul**:
  - **100% Documentation Parity**: Authored `locales/tl/docs/plugins/docs.md` with complete Tagalog technical translation, achieving 54/54 documents (100% parity) verified by `validate-locales.js` and `test/locales-docs.test.js`.
  - **Open Community Contribution Enablement**: Upgraded `@zapwebp/shared/src/i18n.js` with dynamic `loadFilesystemCatalogs()` to discover and load any community translation catalogs (`/locales/<locale>/*.json`) automatically on boot. Added `registerTranslations(locale, catalog)` and dynamic `getSupportedLocales()` APIs.
  - **CLI Internationalization (`packages/cli`)**: Wired `--lang`, `setLocale()`, and `t()` in `packages/cli/src/index.js` to render fully localized CLI help screens (`getHelpText()`), commands, options, and error diagnostics in both Tagalog (`--lang tl`) and English.
  - **Web Application Accessibility & Localization (`public/app.js`, `public/index.html`)**: Tagged settings drawer sections with `data-i18n` (`settings.theme`, `settings.language`, `settings.quick_links`, `settings.reset_defaults`, `settings.advanced`), fixed drawer radio click handler to call `applyTranslations()`, synchronized `#lang-select` and radio states across the UI, and wired `showError()` to localized error code messages.
  - **Complete Error Catalog Parity**: Added full Tagalog translations for limits and concurrency errors (`E_TOO_MANY_FILES`, `E_REQUEST_TOO_LARGE`, `E_SESSION_LIMIT_EXCEEDED`, `E_USER_LIMIT_EXCEEDED`, `E_CONCURRENCY_LIMIT_EXCEEDED`) across `locales/en/errors.json` and `locales/tl/errors.json`.
- **VS Code Extension (`zapwebp-vscode` v1.3.0)**:
  - Upgraded extension to v1.3.0.
  - Integrated configurable limits and target locking controls.
  - Packaged `zapwebp-vscode-1.3.0.vsix` and published to Open VSX Registry (`ebula.zapwebp-vscode`).
- **Standalone Documentation Site (`zapwebp-docs`)**:
  - Synchronized `/limits`, `/plugins/docs`, and `/plugins/lock` routes with full bilingual navigation.
  - Rebuilt static distribution assets (`npm run build --prefix zapwebp-docs`).
- **Multi-Instance Rate Limiting & Pluggable Stores (`@zapwebp/shared`)**:
  - `RateLimitStore` abstract base interface supporting synchronous and asynchronous storage backends.
  - `MemoryRateLimitStore`: High-speed in-memory sliding window store for standalone tools and test suites.
  - `FileRateLimitStore`: Atomic file-backed store (`.zapwebp/ratelimit.json`) using temporary file renaming and lock retries to coordinate rate limits across multiple Node processes, PM2 cluster workers, and container instances mounting shared volumes without external databases.
  - `RateLimiter`: Enhanced constructor accepting `{ maxRequests, windowMs, store, keyPrefix }` with both synchronous and asynchronous operations (`checkAsync`, `recordAsync`, `remainingAsync`, `resetInAsync`, `clearAsync`).
- **Multi-Tier Concurrency Architecture & Enforcement (`@zapwebp/shared`)**:
  - Unambiguous concurrency scopes in `DEFAULT_LIMITS` and `resolveLimits()`:
    - `concurrency.perRequest`: Worker pool size for a single batch conversion (defaults to 4).
    - `concurrency.perUser`: Maximum active concurrent conversion requests per authenticated user/tenant (defaults to 4).
    - `concurrency.global`: Server-wide concurrency ceiling across all active requests combined (defaults to 16).
  - Backward-compatible `maxConcurrent` alias automatically mapped to `concurrency.perRequest`.
  - `ConcurrencyLimiter`: Semaphore managing `acquire()`, `release()`, and `run(taskFn)` with structured error `E_CONCURRENCY_LIMIT_EXCEEDED` and `getStatus()` reporting.
- **Universal Session Model Across Browser, CLI, MCP, and SDK (`@zapwebp/shared`)**:
  - Unified `SessionState` contract: `{ sessionId: "zap-sess-...", surface, createdAt, updatedAt, expiresAt, filesProcessed, bytesProcessed, requestsCount }`.
  - Dedicated storage adapters: `MemorySessionStore`, `FileSessionStore` (`.zapwebp/session.json`), and `WebSessionStore` (`sessionStorage`).
  - `SessionManager`: Manages rolling 24-hour TTL, `canProcess()`, `record()`, and `reset()`.
  - Integrated into CLI (`packages/cli/src/session.js`), Web App (`public/app.js`), and SDK.
- **Complete Finalization of `@zapwebp/docs` Engine**:
  - Fully decoupled and zero-hardcoding: configurable `lang` attribute, custom `<head>` injections, custom icons/favicons (`theme.icon`, `theme.favicon`), custom search placeholder (`theme.searchPlaceholder`), and user assets directory copying (`assets.dir`).
  - Generalized sitemap priorities engine supporting frontmatter `priority` overrides, configuration priority maps, and standard route hierarchies without project-specific hardcoding.
- **Configurable File Limits & Rate Controls Across All Surfaces**:
  - **Single Contract & Schema (`@zapwebp/shared`)**:
    - Centralized `DEFAULT_LIMITS`: `maxFilesPerRequest: 20`, `maxFilesPerSession: 100`, `maxFilesPerUser: null`, `maxBytesPerRequest: 104857600` (100 MB), `maxConcurrent: 4`, `rateLimit: { maxRequests: 100, windowMs: 60000 }`.
    - `resolveLimits()`: Unified parser supporting positive numbers, `null`, and `"unlimited"`.
    - `evaluateLimits()`: Standardized assertion engine throwing deterministic `ZapwebpError` instances (`E_TOO_MANY_FILES`, `E_REQUEST_TOO_LARGE`, `E_SESSION_LIMIT_EXCEEDED`, `E_USER_LIMIT_EXCEEDED`).
    - `createLimitsMetadata()`: Constructs uniform response metadata blocks with `filesProcessed`, `filesRemaining`, `bytesProcessed`, `bytesRemaining`, and `rateLimit: { remaining, resetIn }`.
    - `RateLimiter`: Zero-dependency sliding window rate limiter with per-key tracking, remaining counts, and seconds until reset.
  - **MCP AI Agent Protocol (`@zapwebp/mcp`)**:
    - Tool schema update: `batch_convert` accepts `maxFiles: z.number().optional()`.
    - Pre-scans glob matches against project limits and returns structured `E_TOO_MANY_FILES` with `suggestedFix: { glob, maxFiles }`.
    - Added hidden system instructions preventing AI agents from exceeding batch thresholds and requiring explicit user confirmation before bypass.
    - Attached `limits` metadata block to all tool responses.
  - **Developer CLI (`packages/cli`)**:
    - New flags: `--max-files <n>`, `--unlimited`, `--concurrency <n>`, `--max-bytes <size>`, `--reset-session`.
    - Cumulative session file tracking persisted in `.zapwebp/session.json`.
    - Throws `E_SESSION_LIMIT_EXCEEDED` when session ceiling is reached, directing maintainers to `zap --reset-session`.
    - Appends `limits` metadata block to all JSON record outputs.
  - **Official Client SDK (`@zapwebp/sdk`)**:
    - Constructor accepts custom limits: `new Zapwebp({ limits: { maxFilesPerRequest: 10 } })`.
    - Enforces batch count and byte boundaries in `convert()` and `convertBatch()`.
    - Attaches `limits` metadata block to converted Buffer instances and batch reports.
  - **Storage Adapters (`@zapwebp/storage`)**:
    - Pre-upload limit evaluation across Supabase, Firebase, and Neocities.
    - Integrated per-user quota ceilings (`maxFilesPerUser`) mapped to authenticated IDs (`auth.getUser()`).
    - Sliding window rate limiting defending against storage flood attempts.
  - **Universal Web Application (`public/app.js`, `public/index.html`)**:
    - Added visible dropzone limit badge (`Max 20 files · Max 100 MB total`).
    - Pre-conversion file drop evaluation blocking oversized payloads and session threshold breaches before memory allocation.
    - Integrated session counter using browser `sessionStorage`.
  - **Universal Documentation & Locale Parity**:
    - Authored `content/limits.md`, `zapwebp-docs/content/limits.md`, and Tagalog translation `locales/tl/docs/limits.md`.
    - Added route to `test/docs.test.js` and `public/llms.txt`.
    - 26 tests across 5 packages (`@zapwebp/shared`, `@zapwebp/storage`, `@zapwebp/mcp`, `zapwebp` CLI, and `@zapwebp/sdk`).

## [2.27.0] - 2026-11-20

### Added

- **Universal Documentation Delivery Engine (`@zapwebp/docs`)**:
  - **Zero-Framework, Zero-Runtime Architecture**: Built a self-contained, MIT-licensed documentation delivery engine that transforms Markdown files into static, bot-crawlable, AI-discoverable, and human-readable documentation sites from a single build step.
  - **Triple-Audience Output Delivery**:
    - **Humans**: Semantic, fast, responsive documentation (< 20KB HTML, first paint < 500ms) with zero client JavaScript required to read, dark/light theme switching respecting `prefers-color-scheme`, and instant client-side search dialog.
    - **Search Engines**: 100% static HTML per page, Open Graph & Twitter meta tags, Schema.org `TechArticle` JSON-LD structured data, clean URLs, and XML sitemaps.
    - **AI Crawlers & Agents**: Byte-for-byte `.md` mirrors for raw context reading, standardized `llms.txt` and `llms-full.txt` catalogs, explicit `robots.txt` crawler allow-listing (GPTBot, ClaudeBot, PerplexityBot, Google-Extended, Applebot-Extended), and machine-readable `agent.json` route directories.
  - **Zero Dependencies**: Requires only `marked` (^18.1.2) for Markdown parsing; all file operations, HTTP preview serving, frontmatter extraction, and asset management run on standard Node.js built-ins.
  - **CLI & Programmatic Suite**: Provides `zapwebp-docs` and `docs` CLI binaries with `build`, `serve` (zero-dependency static preview server), and `init` commands, alongside full programmatic TypeScript definitions in `src/index.d.ts`.
  - **Comprehensive Verification**: 23 unit and integration tests covering config normalization, frontmatter fallback inference, alert blockquotes, permalink slugs, static HTML generation, manifest creation, and HTTP server routing.

## [2.26.0] - 2026-11-19

### Added

- **Original File Deletion Opt-In Architecture (Zero-Data-Loss Guarantee)**:
  - **Strictly Disabled by Default**: No surface deletes original source files unless explicitly configured and consented to by the user.
  - **Unified Configuration Schema (`allowDeleteOriginal`, `deleteBackupRetentionDays`)**: Added `allowDeleteOriginal: false` and `deleteBackupRetentionDays: 30` to `.zapwebp/config.json` resolution schema in `packages/cli/src/config.js`.
  - **Deterministic SHA-256 Backups Before Deletion**: All deletions create a cryptographic backup in `.zapwebp/backups/{txId}/{path}` and verify SHA-256 byte identity before unlinking the source file.
  - **CLI Opt-In & Safety Guards**:
    - Added `--delete-original` flag with interactive TTY consent prompt that saves choice to `.zapwebp/config.json`.
    - Non-interactive environments (CI/scripts) strictly throw `E_DELETE_NOT_ENABLED` unless `--yes` is explicitly passed.
    - Single-command restoration via `zapwebp undo` or `zap undo`.
    - Pruned backups older than 30 days during journal cleanup operations.
  - **MCP AI Agent Protocol Guard**:
    - Added `deleteOriginal: boolean` parameter to `convert_image` tool schema.
    - AI agents are blocked with `E_DELETE_NOT_ENABLED` unless `.zapwebp/config.json` in the project root explicitly sets `"allowDeleteOriginal": true`.
    - Reversible restoration via `undo_last` tool.
  - **VS Code Extension Integration**:
    - Added `zapwebp.deleteOriginalAfterConversion` configuration setting.
    - Added modal confirmation prompt upon first activation with OS Trash integration (`useTrash: true`) and `.zapwebp/backups/` double safety.
    - Registered `zapwebp.undo` ("Zapwebp: Undo Last Conversion") command palette action.
  - **Developer SDK & Storage Adapters**:
    - Added `deleteOriginal` option in `@zapwebp/sdk` and `@zapwebp/storage`.
    - Throws `E_DELETE_NOT_ENABLED` if caller attempts deletion without setting `allowDeleteOriginal: true`.
  - **CI Security Guard (`E_FORK_DELETE_FORBIDDEN`)**:
    - GitHub Action detects fork pull requests (`event.pull_request.head.repo.full_name !== event.repository.full_name`) and strictly rejects deletion requests.
  - **Comprehensive Documentation**:
    - Added `content/deletion.md` and Tagalog translation `locales/tl/docs/deletion.md` detailing opt-in requirements, backup lifecycles, and restoration across all surfaces.
    - Added `/deletion` route to `zapwebp-docs/src/routes.ts` and `zapwebp-docs/src/i18n.ts`.

### Fixed

- **Mobile Viewport Language Dropdown & Stacking Context Remediation**:
  - **Eliminated Backdrop-Filter Containment Clipping**: Replaced `position: fixed` in `zapwebp-docs/public/docs.css` with button-anchored positioning (`position: absolute !important; top: calc(100% + 8px) !important; right: 0 !important;`), preventing the 52px sticky header's `backdrop-filter: blur(12px)` bounding box from trapping and clipping the language menu.
  - **Suppressed Fixed Backdrop Artifact**: Disabled `.lang-dropdown-backdrop` (`display: none !important;`) on mobile, relying on robust document-level pointer events and Escape key listeners for dismissals without obscuring the navigation bar.
  - **Restored Mobile Language Selector on Web Converter**: Removed `display: none !important;` rule on `.header-right .lang-dropdown-wrap` at `@media (max-width: 640px)` in `public/styles.css`, ensuring the language picker is always available on mobile screens.
  - **Touch Target Ergonomics (WCAG 2.2 AA)**: Configured 44×44px minimum touch targets on mobile language buttons and dropdown items.
  - **Verified 51-Route Documentation Parity**: Synchronized all markdown assets across `content/`, `zapwebp-docs/content/`, and `zapwebp-docs/public/content/`. Rebuilt standalone docs client (`npm run build --prefix zapwebp-docs`) and verified all test suites.

## [2.25.0] - 2026-11-19

### Changed

- **Web Converter UI/UX Masterplan (v2.1 Focus) Realization**:
  - **Dropzone Above the Fold**: Removed hero text and marketing headers above `#dropzone`, placing the converter dropzone directly in the initial viewport on both desktop and mobile viewports.
  - **Three Essential Visible Controls**: Streamlined `#cockpit-bar` into 3 essential rows: Target Format pills (`WebP`, `AVIF`, `PNG`, `JPEG`), Quality Slider with live % readout, and Clean Metadata switch. All secondary and advanced controls (Multi-scale @1x/@2x/@3x, Target Lock, JPEG background color, Lossless mode, Retention lifecycles) are organized into the Settings Drawer.
  - **Settings Drawer Architecture**: Redesigned `#settings-slideover` as a clean scrollable drawer with top-level Output and Size groups, collapsible `<details class="setting-accordion">` for Advanced configurations, Theme toggle, Language selector, Quick Links, and a dedicated "Reset to defaults" action button (`#btn-reset-defaults`).
  - **Single Result Layout**: Upgraded single file card layout with prominent centered thumbnail, concise info line (`name · size · dimensions · Transparency ✓`), full-width primary download button (`Download WEBP`), quick actions (`Convert another`, `Inspect`, `Crop`, `Delete`), and expandable `▸ Details` accordion (showing Input, Output, Saved %, Alpha preserved, Metadata removed, Duration in ms).
  - **Tactile Depth CSS System**: Added physical gradients, elevation shadows, inset highlights (`inset 0 1px 0 rgba(255,255,255,0.08)`), active pressed-down inset states (`inset 0 2px 4px rgba(0, 0, 0, 0.25)`), and physical toggle styling with zero GPU-heavy `backdrop-filter` overhead.
  - **Technical Architecture & SEO Section**: Added `#seo-content` below `<main>` with H2 headline, "Why Zapwebp?" bullet points, and 5 interactive FAQ accordions.
  - **Clean Minimal Footer**: Replaced the 4-column mega-footer with a clean one-line footer: `⚡ Zapwebp · © 2026 · MIT · Privacy · Terms · Docs · GitHub`.

### Fixed

- **Mobile Language Dropdown Occlusion**: Added fixed viewport positioning (`position: fixed !important; top: 56px !important; right: 12px !important;`) and a click-away backdrop overlay (`.lang-dropdown-backdrop`) on mobile screens in `zapwebp-docs`, eliminating header occlusion, touch trap errors, and viewport edge clipping.
- **Documentation Markdown Text Extraction**: Switched `innerText` to `textContent || ''` in `zapwebp-docs/src/render.ts` when processing pre-render code blocks, ensuring deterministic rendering across detached DOM containers.
- **Mobile Touch Targets**: Enforced 44×44px minimum touch targets across all interactive buttons, header controls, and format pills on screens $\le 640\text{px}$.

## [2.24.0] - 2026-11-16

### Fixed

- **Mobile Viewport Language Picker & Header Clipping Resolution**:
  - **Button-Relative Anchor with Safe Header Clearance**: Resolved mobile dropdown occlusion where the "LANGUAGE" header was hidden behind the sticky navigation bar. Replaced brittle `position: fixed; top: 58px;` with robust button-anchored positioning (`position: absolute !important; top: calc(100% + 8px) !important; right: 0 !important;`) coupled with explicit `overflow: visible !important;` on `.site-header`, `.header-inner`, and `.header-right` across both `zapwebp-docs/public/docs.css` and `public/styles.css`.
  - **CSS Diagnostic & Syntax Remediation**: Fixed vendor prefix warnings by adding standard `background-clip: text;` alongside `-webkit-background-clip: text;` in `public/styles.css` (lines 626 and 633), and eliminated dangling unbracketed rules around line 1090.
  - **VS Code Marketplace Icon Resolution**: Resized `apps/vscode/zapwebp_logo.png` and `apps/vscode/icon.png` from 1200×1200 to compliant 512×512 pixels, strictly satisfying the Visual Studio Marketplace requirement that icons be between 128×128 and 1024×1024. Repackaged `apps/vscode/zapwebp-vscode-1.2.3.vsix` (300.03 KB).
  - **Pre-Rendered Locale Options**: Pre-populated language options (`English EN ✓`, `Tagalog TL`) on component initialization in `zapwebp-docs/src/shell.ts` and `public/app.js`, preventing empty dropdown rendering on initial touch.
  - **Touch Target Accessibility (WCAG 2.2 AA)**: Enforced `min-height: 44px` with `padding: 10px 14px` on all dropdown options and header control buttons for thumb ergonomics.
  - **Web Converter Mobile Layout**: Refactored `.format-pills` from cramped horizontal nowrap to fluid responsive 4-column grid (`repeat(4, 1fr)`) with 44px button touch targets and clear active states.
  - **Shared Security Test Fix**: Updated `packages/shared/test/shared.test.js` to properly `await` asynchronous `isPrivateIp()` DNS rebinding checks.

### Added

- **Complete 50-Route Documentation Parity & Routing Infrastructure**:
  - **Added Missing Routes in Server & Vercel**: Added 13 missing documentation routes (`/lock-target`, `/backgrounds`, `/policy`, `/smart`, `/lossless`, `/reports`, `/ai-integration`, `/scaffolding`, `/faq`, `/stability`, `/performance`, `/reliability`, `/freeze`) and aliases (`/smart-optimization`, `/carbon`, `/performance-reports`, `/lossless-mode`, `/ai-pipeline`, `/reliability-masterplan`) to `server.js` `DOCS_ROUTES` and `vercel.json` rewrites.
  - **Vite Standalone Docs Verification**: Rebuilt `zapwebp-docs` and `public/docs.js` covering all 50 routes in both English and Tagalog.
  - **Localization Parity**: Achieved 100% key parity (202 keys) across `locales/en/docs.json` and `locales/tl/docs.json`.

## [2.23.0] - 2026-11-16

### Added

- **@zapwebp/format-ico Configurable Architecture & Production Hardening**:
  - **Declarative Config Schema (`IcoConfig`, `DEFAULT_CONFIG`)**: Implemented zero-hardcoded configuration engine with comprehensive bounds validation (`E_ICO_NO_SIZES`, `E_ICO_TOO_MANY_ENTRIES`, `E_ICO_INVALID_SIZE`), environment variable overrides (`ZAPWEBP_ICO_*`), and project-level config file (`zapwebp.config.json`).
  - **Deterministic Presets**: Added immutable presets (`default`, `favicon`, `windows`, `high-res`, `legacy`, `app-icon`, `cursor`).
  - **BMP DIB Encoder & Hybrid Optimization (`bmp.js`)**: Implemented Windows BMP DIB encoding with double-height headers, BGRA XOR masks, and 1-bit AND masks. Encodes 16×16 and 32×32 as BMP DIB for legacy Windows compatibility while encoding larger sizes as PNG.
  - **Multi-Size Favicon Suite Workflow**: Enhanced `zapwebp-favicon` CLI and API to generate `favicon.ico`, `favicon.svg`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `site.webmanifest`, and HTML header snippets.
  - **Core Format Registry Integration**: Registered `icoHandler` into `@zapwebp/core` format registry.

### Fixed

- **Mobile Responsiveness & Header Dropdown Overflow Clipping**:
  - **Fixed Header Clipping**: Removed `overflow-x: hidden;` on `.site-header` in `zapwebp-docs/public/docs.css` on mobile screens (`@media (max-width: 768px)`), which was forcing `overflow-y: auto` and severely clipping absolute dropdown menus (cutting off the "LANGUAGE" header and trapping vertical scrolls).
  - **Standardized Accessible Language Picker**: Integrated the exact same accessible dropdown component (`.lang-dropdown-wrap`, `.lang-dropdown-btn`, `.lang-dropdown-menu`) into the main Web Converter (`public/index.html` & `public/app.js`), replacing the plain text button with globe icon, current language name, chevron icon, active checkmark states, outside click/tap dismissal via `pointerdown`, and keyboard `Escape` closing.
  - **Mobile Layout & Viewport Containment**: Configured responsive positioning on narrow screens (`< 480px`), hiding the text label in favor of clean 34px touch targets while keeping dropdown menus strictly within viewport margins (`max-width: calc(100vw - 16px)`).
  - **Design Token Harmonization**: Synchronized `zapwebp-docs/public/tokens.css` with fluid typography (`clamp(...)`) and WCAG 2.2 AA touch target minimums (`--touch-target-min: 44px`).
  - **Cross-Service Navigation**: Added a direct Web Converter link in the documentation mobile drawer sidebar footer for instant navigation back to the web converter.

## [2.22.0] - 2026-11-16

### Changed

- **SEO & Google Search Entity Authority**:
  - **Dynamic Landing Page Metadata**: Configured `server.js` to dynamically inject distinct `<title>`, `<meta name="description">`, `<link rel="canonical">`, OpenGraph, and Twitter tags for `/png-to-webp`, `/svg-to-webp`, `/jpg-to-webp`, `/webp-to-png`, `/svg-to-png`, `/png-to-avif`, `/avif-to-webp`, and `/reports`, eliminating canonical self-consolidation to root and enabling Google indexing of high-intent search queries.
  - **Brand Entity Disambiguation**: Updated H1 and lead paragraphs in `public/index.html` explicitly pairing `Zapwebp Converter` with `Zap Webp Converter` to prevent Google search autospell splitting ("Showing results for Zap Webp Converter").
  - **Internal Crawl Links & Breadcrumbs**: Added a dedicated "Online Converters" column in `public/index.html` footer with crawlable links to all landing pages and added `BreadcrumbList` schema to JSON-LD.
  - **Cross-Domain Authority Backlinks**: Added crawlable semantic backlinks from `zapwebp-docs/index.html` pointing to `https://zapwebp.vercel.app` with exact anchor text "Zapwebp Converter".
  - **Service Worker API Isolation**: Updated `public/sw.js` to explicitly bypass `/api/`, `/mcp/`, `/health`, `/feed.xml`, and `.md` requests, bumping cache name to `zapwebp-shell-v2.17.0` to purge any stale client cache.
  - **Deterministic Vercel Rewrites**: Added explicit landing route rewrites in `vercel.json` to prevent static 404 fallbacks.

- **Edge-to-Edge Codebase Remediation (Findings 1.1-9.2)**:
  - **Finding 9.1 (DOM XSS in Web Client)**: Implemented `escapeHtml()` in `public/app.js` and wrapped all interpolations of user-supplied filenames, formats, and messages in `innerHTML`.
  - **Finding 4.1 (Laravel Fatal TypeError)**: Corrected `Runner.php` return type declaration from `: string` to `: ConversionResult`.
  - **Finding 2.1 (Plugin Sandbox Global Isolation)**: Replaced monkeypatched `runInSandbox` with isolated Worker Thread execution in `worker-runner.js`.
  - **Finding 5.2 (Server Path Traversal)**: Hardened `server.js` markdown endpoints using `path.basename` and root bounds verification.
  - **Finding 1.1 (Portrait SVG Bounds)**: Set `renderMode = 'height'` in `@zapwebp/core` when `aspect > 1` without explicit dimensions to bound height to 2048px.
  - **Finding 5.1 (Storage Cascade Deletion)**: Fixed `packages/storage/src/wrapper.js` to delete target format extensions (`.jpg` for JPEG) rather than hardcoded `.webp`.
  - **Finding 7.1 (Journal Redo Deletion Bug)**: Handled `op.type === 'delete'` in `journal.js` to re-delete files during journal redo.
  - **Finding 7.2 (Metadata Lossless Chunk Stripper)**: Created `packages/core/src/metadata/chunk-stripper.js` for bitstream chunk manipulation across JPEG, WebP, PNG, and SVG without image re-encoding.
  - **Finding 3.1 (Remote Fetch Bounds)**: Added `AbortSignal.timeout(10000)` and chunked streaming byte limits across storage, SDK, and edge adapters.
  - **Finding 9.2 (SSRF DNS Rebinding)**: Added asynchronous DNS lookup to validate resolved IP addresses against private and loopback subnets.
  - **Finding 2.2 (ParallelMap NaN Concurrency)**: Sanitized concurrency in `packages/core/src/parallel.js` with `Number.isFinite(...)`.
  - **Finding 1.2 (Crop 1px Clamping)**: Corrected percentage coordinate check in `packages/crop/src/index.js` to `< 1 && > 0` so 1px crops are not treated as 100%.
  - **Finding 6.1 (Mocks in Production)**: Removed `createMockSvg` and `createMockImage` from `@zapwebp/core` root index exports.
  - **Finding 6.3 (VS Code Publisher)**: Updated publisher to `"zapwebp"` in `apps/vscode/package.json`.
  - **Findings 8.1 & 8.2 (Dynamic Versions & MIME Types)**: Replaced hardcoded strings in `@zapwebp/api` with package version and standard `getMimeType()`.
  - **Agent Manifest Compliance**: Removed invalid empty string key `""` across all 17 `agent.json` files, resolving VS Code schema diagnostics.

- **Comprehensive Documentation Standardization & Structure Enforcement**:
  - **Workspace-Wide Scope Block Compliance**: Standardized all 20 package READMEs (`packages/*/README.md`), `apps/vscode/README.md`, `zapwebp-docs/README.md`, and all 50 content pages with strict Enterprise Architecture structure: `# Title`, `Covers:`, `Does not cover:`, `Applies to:`, `## Quick start`, `## What it does`, `## Errors`, `## For agents` JSON discovery block, and `## Related`.
  - **Multi-Tier Documentation Mirror Synchronization**: Eliminated static asset drift across deployed mirrors. Synchronized all 50 documentation pages and 50 Tagalog translations across `content/`, `zapwebp-docs/content/`, `zapwebp-docs/public/content/`, `locales/tl/docs/`, `zapwebp-docs/public/locales/tl/docs/`, and `public/locales/tl/docs/`, preventing 404 fetch failures on standalone docs deployments.
  - **Agentic LLMs Catalog Synchronization**: Added `@zapwebp/compressor` and `@zapwebp/format-ico` to plugins and raw markdown mirrors in `public/llms.txt` and `zapwebp-docs/public/llms.txt`.
  - **Test Suite Hygiene**: Deduplicated duplicate test entries in `test/docs.test.js` and `test/locales-docs.test.js` with 100% pass rate maintained across all 24 packages in the workspace.

## [2.21.0] - 2026-11-16

### Added

- **AI-Ready Image Infrastructure Positioning & Public Proofs**:
  - **The Five Guarantees**: Executed brand positioning pivot from marketing features to proving deterministic guarantees across Correctness, Reproducibility, Privacy, Extensibility, and Universality.
  - **Proof 1 — Transparency Preservation (`test/proof-transparency.test.js`)**: Continuous integration test asserting that pixel `(0,0)` alpha is preserved across alpha-capable formats and transparent-to-JPEG conversions without explicit `--background` fail loudly with `E_ALPHA_NOT_REPRESENTABLE`.
  - **Proof 2 — Cryptographic Verification Enforcement (`--verify <hash>`, `E_VERIFICATION_FAILED`)**: Implemented strict CLI verification flag. Compares output SHA-256 to expected hash before writing; on mismatch, throws `E_VERIFICATION_FAILED`, terminates with exit code 1, and writes zero bytes.
  - **Proof 3 — Reproducibility & Public MANIFEST (`MANIFEST.json`, `test/proof-reproducibility.test.js`)**: Published bit-for-bit SHA-256 checksums and byte lengths for all 50 Golden Corpus test fixtures in root `MANIFEST.json`, validated via multi-OS GitHub Actions workflow (`.github/workflows/proofs.yml`) across Ubuntu, macOS, and Windows.
  - **Public Guarantees Section (`public/index.html`)**: Added visible, accessible 5-card technical guarantees section to the web application.

- **Vercel Serverless Function Architecture (`api/index.js`, `vercel.json`)**:
  - **Serverless API Entrypoint**: Created dedicated `api/index.js` module exporting the Express application, enabling Vercel to compile and run the backend as a Serverless Function rather than a static fallback.
  - **Endpoint Resolution**: Configured `vercel.json` rewrites for `/api`, `/api/(.*)`, `/health`, `/mcp`, `/feed.xml`, and docs markdown endpoints pointing to `/api/index.js` with `includeFiles` preservation.
  - **Eliminated 404 on `/api/v1/convert`**: Resolves endpoint availability on `https://zapwebp.vercel.app/api/v1/convert`, routing browser visitors to docs via 303 redirect and serving binary conversion pipelines to HTTP clients.
  - **Automated Verification Test (`test/vercel-api.test.js`)**: Validates serverless function exports, `__zap_url` rewrites, JSON descriptor responses, browser redirects, and multipart image conversions.

- **SEO & Google Search Entity Disambiguation**:
  - **Brand Entity Alignment**: Bound "Zapwebp Converter" and "Zap Webp Converter" variations across page headings, visible body text, meta tags, and JSON-LD schema (`WebApplication`, `Organization`, `WebSite`) to eliminate Google spellcheck splitting.
  - **Documentation Site Verification**: Added Google site verification meta tag to `zapwebp-docs/index.html`.
  - **Plugin Scaffolding Aliases**: Registered `/plugins/building` and `/scaffolding` aliases in `zapwebp-docs/src/routes.ts`.


## [2.20.0] - 2026-11-16

### Added

- **Intelligent Size Reduction Plugin (`@zapwebp/compressor`, `packages/compressor`)**:
  - **Deterministic Binary Search**: Implements an 8-iteration binary search over quality settings (`minQuality` to `maxQuality`) to locate the optimal visual quality that strictly satisfies target byte budgets without manual trial and error.
  - **Adaptive Lanczos3 Downscaling**: Automatically engages an outer downscaling loop (default 0.9 step factor, max 3 attempts) using sharp Lanczos3 resampling when quality reduction alone cannot satisfy the target size constraint.
  - **Flexible Byte Size Parsing**: `parseTargetBytes` supports numeric bytes (e.g. `500000`, `1024`) and human-readable size strings (`"500kb"`, `"1.5mb"`, `"250b"`, `"1gb"`).
  - **Structured Diagnostic Error (`E_TARGET_UNREACHABLE`)**: Emits structured errors containing `actualBytes`, `targetBytes`, `suggestedFix`, and `bestAttempt` telemetry when byte targets are mathematically unreachable.
  - **Non-Throwing Execution Mode**: Supports `throwOnUnreachable: false` returning detailed execution payloads with `achieved: false` and the closest valid attempt.
  - **Plugin Contract Integration (`@zapwebp/plugin-sdk`)**: Extends Plugin SDK with `defineCompressor`, `CompressionHandler`, `CompressOptions`, and `CompressionResult` type contracts.

- **Ecosystem & Core Engine Integrations**:
  - **Core Engine (`@zapwebp/core`)**: Added `registerCompressor`, `getCompressor`, and `getCompressors` to core registry. Wired `targetBytes` and `opts.compressor` into `convertImage`, generating detailed `compression` metadata reports.
  - **CLI Flags (`zapwebp`, `packages/cli`)**: Added `--target <size>`, `--min-quality <int>`, and `--no-downscale` flags with live terminal feedback indicating achieved byte size, iterations, and downscaling passes.
  - **Model Context Protocol (`@zapwebp/mcp`)**: Extended `convert_image` schema with `targetBytes`, `minQuality`, and `allowDownscale`, returning compression diagnostics in MCP responses.
  - **Storage Adapters (`@zapwebp/storage`)**: Integrated target size options into storage pre-upload conversion pipelines for Supabase, Firebase, and Neocities.
  - **Web Application UI (`public/index.html`, `public/app.js`)**: Linked custom size limit controls and API fallback endpoints to compressor target byte pipelines.

- **Documentation & Bilingual Translations**:
  - Added `/plugins/compressor.md` and `zapwebp-docs/content/plugins/compressor.md` adhering strictly to agentic documentation guidelines.
  - Added complete Tagalog translation in `locales/tl/docs/plugins/compressor.md`.
  - Updated route maps, i18n dictionaries, `test/docs.test.js`, and `test/locales-docs.test.js`.
  - Updated `public/llms.txt` and `zapwebp-docs/public/llms.txt`.

## [2.19.0] - 2026-11-16

### Added

- **Performance Reports Engine (`packages/core/src/report.js`, `zap report`)**:
  - **Local Journal Aggregation**: Aggregates conversion metadata from `.zapwebp/journal/` without external telemetry or tracking. Computes total files processed, original bytes, optimized bytes, bandwidth savings, reduction percentage, format breakdowns, and top savings leaderboard.
  - **Green Code Carbon Accounting**: Implements standard Green Software Foundation carbon offset formulas (`0.06 kWh/GB` and `0.4 kg CO2e/kWh`) to report energy savings and carbon emissions avoided.
  - **Multi-Format Export**: Supports ASCII table, CSV, Markdown, and JSON output formats via `--format`.
  - **Web Application Reports Modal (`/reports`, `public/index.html`, `public/app.js`)**: In-browser performance and carbon reporting dashboard reading directly from IndexedDB (`zapwebp-db`). Features time period filtering (All time, 30 days, 7 days), summary metric cards, format breakdowns, top savings, and one-click JSON/CSV exports.
  - **GitHub Actions PR Summary Integration (`packages/github-action/src/comment.js`)**: Enriches Pull Request comment tables with carbon offset estimates (`Wh` and `kg CO2e`).
  - **Model Context Protocol Tool (`get_performance_report`)**: AI agent tool querying transaction history and returning structured performance metrics.
  - **REST API Endpoint (`POST /report`)**: HTTP endpoint analyzing conversion transaction records programmatically.

- **Smart Content Optimization (`packages/core/src/smart.js`, `--smart`, `--explain`)**:
  - **Deterministic Pixel Buffer Analysis**: 100% in-memory mathematical extraction of Sobel 3×3 edge density, color quantization (16-bit color buckets), alpha channel coverage, gradient smoothness scoring, and aspect ratio heuristics. Zero external neural networks or cloud vision APIs.
  - **Ten Content Profiles**: Accurately classifies images into `photo`, `photo_text`, `icon`, `logo`, `screenshot`, `diagram`, `graphic_alpha`, `thumbnail`, `hero`, or `banner` with optimized format and quality recommendations.
  - **Core Engine Integration**: `convertImage` seamlessly applies smart profile recommendations when `options.smart: true` is passed while respecting explicit caller options and conversion policies.
  - **CLI Flags**: Added `--smart` for automatic optimization and `--explain` / `--dry-run` to output detailed structural signals and reasoning without writing files.
  - **MCP & REST Endpoints**: Registered `apply_smart` tool in MCP server, enhanced `suggest_conversion` with smart signals, and added `POST /smart` REST endpoint.

- **Team Workflows & Policy Governance (`packages/core/src/team-policy.js`, `zapwebp.policy.json`, `zap policy`)**:
  - **Policy Governance Contract (`zapwebp.policy.json`)**: Versioned schema defining rejected formats, mandatory Clean Mode, quality boundaries, dimension limits, and file size ceilings.
  - **Exception Lifecycles**: Supports pattern-based exceptions (glob matching) with mandatory `approvedBy` author, written `reason`, and strict `expires` date. Expired exceptions are immediately rejected.
  - **CI/CD Enforcement Blocking**: When `enforcement.onCi` is `"block"`, unapproved formats or policy violations exit with code 1 in automated environments.
  - **CLI Governance Commands**: Added `zap init --team` to scaffold policy contracts, `zap policy validate` to verify syntax and expiration, and `zap policy status` to inspect active rules and exceptions.
  - **MCP Tools**: Added `validate_policy` and `get_policy_status` for autonomous AI agents.

- **Comprehensive Documentation & Validation**:
  - Added `/reports.md` and `/smart.md` documentation pages adhering to strict agentic templates.
  - Updated `/policy.md` to cover team policy contracts, exception lifecycles, and CI enforcement.
  - Added complete Tagalog translations (`locales/tl/docs/reports.md`, `locales/tl/docs/smart.md`, `locales/tl/docs/policy.md`).
  - Rebuilt `llms.txt` mirrors in `public/llms.txt` and `zapwebp-docs/public/llms.txt`.

## [2.18.0] - 2026-11-15

### Added

- **Cloud Storage Guides & Pool Concurrency (`@zapwebp/storage`, `/storage/supabase`, `/storage/firebase`, `/storage/neocities`)**:
  - **Three Complete 10-Section Guides**: Created self-contained, end-to-end integration walkthroughs for Supabase Storage (`/storage/supabase`), Firebase Storage (`/storage/firebase`), and Neocities static hosting (`/storage/neocities`), covering prerequisites, installation, 30-second quickstarts, options configuration, single uploads, batch uploads, machine-readable error codes, production checklists, and cross-links.
  - **Neocities Public Web Notice**: Embedded upfront privacy warnings regarding public discoverability, 1 GB storage limits, and 10 uploads/minute throttling.
  - **Rate-Limited Concurrency Pool (`createPool`)**: Added `createPool(zap, { concurrency, rateLimit })` to `@zapwebp/storage` supporting token-bucket request throttling (`maxPerInterval`, `intervalMs`), automatic file reading, and aggregate byte savings tracking.
  - **Runnable Starters (`examples/`)**: Sourced standalone GitHub template starters for `examples/supabase-storage`, `examples/firebase-storage`, and `examples/neocities-storage` with `.env.example`, `package.json`, and runnable ESM entrypoints.
  - **Agentic & Bilingual Parity**: Added raw markdown mirrors for AI agents (`/storage/*.md`), llms.txt index links, and full Tagalog translations in `locales/tl/docs/storage/`.

- **Real-World E2E Test Corpus & Test Suites (`test/fixtures/`, `test/web-real-world.test.js`, `apps/vscode/test/real-world.test.js`, `.github/workflows/e2e.yml`, `test/SMOKE.md`)**:
  - **Authentic Fixture Corpus (`test/fixtures/`)**: Sourced and structured authentic real-world test assets across `test/fixtures/` (`svg/`, `png/`, `jpg/`, `ico/`, `edge-cases/`), including Tabler icons, Lucide icons, Simple Icons brand assets, dense diagrams, Material icons, Unsplash photography, multi-resolution ICO containers, and adversarial edge cases (`script-injection.svg`, `billion-laughs.svg`, `empty.svg`, `corrupt.png`).
  - **Web Real-World Test Suite (`test/web-real-world.test.js`)**: 10 comprehensive end-to-end integration scenarios verifying drag-and-drop alpha preservation, parallel batch conversion with in-memory ZIP bundle creation (`fflate`), quality scaling, lossless verification, multi-size ICO roundtrips, and zero-trust security rejections.
  - **VS Code Extension Real-World Test Suite (`apps/vscode/test/real-world.test.js`)**: 7 end-to-end integration scenarios verifying right-click conversion, folder batch conversions, preference recall, rich hover previews, and malicious file sandboxing.
  - **Manual Smoke Test Checklist (`test/SMOKE.md`)**: Comprehensive pre-release human verification protocol covering 19 Web App checkpoints and 14 VS Code extension checkpoints (~15 min execution).
  - **Multi-OS CI Workflow (`.github/workflows/e2e.yml`)**: Automated cross-platform verification on Ubuntu, macOS, and Windows.
  - **Core Pipeline Bug Fix**: Fixed custom output format encoding in `packages/core/src/index.js` where rasterized intermediate PNG buffers from SVG inputs were incorrectly re-validated against XML/SVG rules.

- **High-Resolution ICO Plugin & Favicon Generator (`@zapwebp/format-ico`, `packages/format-ico`)**:
  - **Multi-Resolution Container Writer (`encodeIco`)**: Builds standard multi-resolution ICO containers embedding PNG slices (`16×16`, `32×32`, `48×48`, `64×64`, `128×128`, `256×256`) with full 8-bit alpha transparency preservation and zero black background discoloration.
  - **Universal Container Parser & Decoder (`parseIco`, `decodeIco`)**: Parses ICONDIR (6 bytes) and ICONDIRENTRY (16 bytes) headers with strict memory boundary checks. Decodes modern embedded PNG streams and legacy Windows BMP DIBs (32-bit ARGB, 24-bit BGR, and 8/4/1 bpp palletized with 1-bit AND transparency masks).
  - **Favicon Suite Generator (`generateFaviconSuite`)**: One-call generator producing `favicon.ico`, `apple-touch-icon.png` (180×180), `icon-192.png` (PWA), `icon-512.png` (PWA splash), `favicon-32x32.png`, `favicon-16x16.png`, W3C `site.webmanifest`, and HTML link snippets.
  - **Standalone Executable CLI (`zapwebp-favicon`)**: Terminal CLI supporting custom sizes, URL prefixes, HTML file generation, and machine-readable `--json` output for agent integration.
  - **FormatHandler Contract**: Implements `@zapwebp/plugin-sdk` `FormatHandler` (`name: 'ico'`, `supportsAlpha: true`, `detect`, `decode`, `encode`) for immediate drop-in integration with `registerFormat(icoHandler)` in `@zapwebp/core`.
  - **Comprehensive Agentic Docs & Localization**: Added bilingual documentation at `/plugins/format-ico` in English and Tagalog, linked in `llms.txt`, and cataloged in `agent.json`.

- **VS Code Extension: Context-Aware "Zap" Command & Preference Memory (`apps/vscode`)**:
  - **Dynamic Context-Aware Menu (`zapwebp.zap`)**: Replaced hardcoded static commands with a single context-aware "Zap" entry on right-click. Inspects true file formats via magic byte analysis rather than relying solely on file extensions.
  - **Format-Tailored Target Filtering**: Automatically filters conversion options so the source format is never presented as a target. Hides vector retina multipliers for raster images (e.g. PNG, JPEG, WebP) while keeping them for SVGs (or PNGs when `showMultipliersForPng` is enabled).
  - **Preference Memory (`zapwebp.rememberLastChoice`)**: Remembers developer conversion preferences per file type. Frequently chosen targets move to the top of the QuickPick marked `★ Last used`.
  - **Configurable Default Targets (`zapwebp.defaultTargets`)**: Configurable mappings (e.g., SVG → WebP, PNG → WebP, JPEG → WebP, WebP → AVIF, ICO → PNG) ensure the recommended choice is always prioritized.
  - **Smart Multi-Select Routing**: Single format batches convert immediately; mixed format selections offer options to convert all to WebP or route each file to its preferred target format without ambiguity.
  - **Comprehensive Test Suite**: Added 11 new tests in `apps/vscode/test/zap.test.js` verifying format sniffing, dynamic menu generation, preference storage, and safe non-destructive conversions across all image formats.

- **VS Code Extension: Zap Folder & Mixed Formats Panel (`apps/vscode`)**:
  - **Explorer Context Menu Integration**: Added `zapwebp.zapFolder` and `zapwebp.zapPanel` commands when right-clicking folders in Explorer (`when: "explorerResourceIsFolder"`).
  - **Single-Format Direct Conversion (Flow A)**: When all files in a folder share a single format, presents an immediate QuickPick format selector (WebP, AVIF, PNG, JPEG, and Multi-Scale `@1x/@2x/@3x` for SVG).
  - **Mixed Formats Webview Panel (Flow B)**: When a folder contains multiple image formats, opens an interactive Webview Panel (`zapwebpFolder`) where developers can configure target formats and SVG scale multipliers per format in one unified pass.
  - **Opt-In Subfolder Traversal (Flow C)**: Detects nested subfolders and prompts the user to choose between "Scan this folder only" and "Include subfolders", preventing accidental conversions in deep directory trees.
  - **Silently Skipped Assets & Safety Limits**: Automatically skips non-image files without throwing errors, ignores build and dependency directories (`node_modules`, `.git`, `dist`, `build`, `.zapwebp`), caps scans at 500 files, and ensures sources are never overwritten.
  - **Actionable Summary & Output Log**: Toast notification summarizes converted files, total bytes saved, and skipped files, featuring a "Show Details" action opening itemized logs in the Zapwebp output channel.

- **Strict Dependency & Lockfile Governance (`scripts/`, `.github/workflows/ci.yml`)**:
  - **Lockfile Verification**: Added `scripts/verify-lockfile.js` to ensure lockfile integrity and prevent lockfile changes without corresponding `package.json` updates in CI.
  - **Build Hook Hardening**: Audited all dependencies for lifecycle scripts (`preinstall`, `install`, `postinstall`); strictly restricted builds to vetted packages (`sharp`, `esbuild`) in `pnpm-workspace.yaml`.
  - **Zero-Telemetry CI Verification**: Added `scripts/check-zero-telemetry.js` scanning core engines, shared modules, features, and public web bundles for tracking beacons (`sendBeacon`, `fetch`, `XMLHttpRequest`) and analytics domains.
  - **Lint Rule Enforcement**: Added ESLint `no-restricted-imports` forbidding `node:net`, `node:http`, `node:https`, and `node:dgram` in the core engine.

- **Capability Sandboxing & Plugin Runtime Security (`@zapwebp/plugin-sdk`)**:
  - **In-Process Capability Interceptor (`runInSandbox`)**: Blocks unauthorized imports of `node:fs`, `node:fs/promises`, `node:child_process`, and unconsented network modules, throwing structured `E_PLUGIN_SANDBOX_VIOLATION` with clear remediation advice.
  - **Worker Thread Isolation (`executeInWorker`)**: Executes plugins inside isolated `node:worker_threads` with sanitized `process.env` and memory boundaries.
  - **Browser Web Worker Sandboxing (`browser-sandbox.js`)**: Implemented blob-based Web Worker wrappers isolating browser plugins from the main DOM, cookies, and `localStorage`.
  - **Permission Declaration & Consent (`validatePluginPermissions`)**: Storage adapters requiring remote access must declare `"zapwebp": { "permissions": ["network"] }` in `package.json` and prompt for explicit user consent.
  - **Sandboxed Wrappers**: Exported `sandboxedTransform` and `sandboxedFormatHandler` enforcing strict typed byte contracts (bytes in, bytes out).

- **Agent-Native Starter & Scaffolder Redesign (`create-zapwebp`, `content/scaffolding.md`)**:
  - **Context-First Scaffolding**: Redesigned `create-zapwebp` to generate working project context rather than opinionated stub code. Produces empty-but-structured `AGENTS.md`, `SKILLS.md`, and `agent.json` files alongside strict TypeScript (`tsup`), test runner (`vitest`), and GitHub Actions CI.
  - **Six Plugin Archetypes**: Supports `format`, `storage`, `transform`, `metadata`, `build`, and `custom` plugin templates with tailored interface stubs (`FormatHandler`, `StorageAdapter`, `TransformStep`, `MetadataHandler`, `ZapPlugin`).
  - **First-Run Agent Guidance**: Terminal prompts guide developers to provide their intent to their AI assistant before coding, ensuring projects are documented and maintainable.
  - **Upgrade Metadata (`.zapwebp-scaffold.json`)**: Emits scaffold metadata tracking template versions, author, and archetype for non-destructive future migrations.
  - **Scaffolding Documentation (`/scaffolding.md`)**: Added documentation page and Tagalog translation (`locales/tl/docs/scaffolding.md`) for plugin creators and AI agents.
  - **Sandbox Capability Declarations**: Pre-configures sandbox permissions (`zapwebp.permissions: []` for in-memory plugins, `['network']` for storage adapters).

- **Core Engine Remediation & Architectural Hardening (`@zapwebp/core`, `scripts/check-dts-parity.js`)**:
  - **Format Registry Dynamic Dispatch**: Connected `convertImage` and `normalizeOptions` directly to `formats.registry`. Third-party format handlers registered via `registerFormat` now seamlessly decode and encode through the primary `convert` pipeline.
  - **TypeScript Parity & CI Parity Checker**: Aligned `index.d.ts` declarations for `checkPolicyInput` and `evaluateQuality` with runtime object parameter shapes. Added automated `scripts/check-dts-parity.js` CI guard.
  - **Worker Leak Prevention & AbortSignal**: Added `aborted` flag and native `AbortSignal` support to `parallelMap`, immediately halting queued workers on failure and throwing structured `E_ABORTED`.
  - **Single-Pass Metadata Stripping**: Consolidated raster metadata stripping into a single Sharp pass, preventing multi-generational image quality degradation.
  - **ReDoS Elimination**: Replaced backtracking regex with a linear, zero-backtracking `stripCssComments` parser.
  - **Format Iteration Capping**: Implemented format-aware iteration caps (AVIF: 3, WebP: 4, JPEG: 4) for iterative compression.

- **Zapwebp Smart Layer — AI Integration Primitives (`@zapwebp/core`, `@zapwebp/mcp`, `content/ai-integration.md`)**:
  - **Mathematical Content Signals (`inspect`)**: `inspect(input)` now calculates dependency-free, model-friendly content signals including `edgeDensity`, `colorCount`, `sharpness` (normalized Laplacian variance), `luminanceMean`, `luminanceVariance`, `transparencyCoverage`, and deterministic classification (`estimatedType`, `estimatedTypeConfidence`).
  - **Dominant Palette Detection (`inspect`)**: Extracts dominant hex color and frequency-sorted palette percentages across 15-bit quantized color space.
  - **Contextual Suggestions (`suggest`)**: Exported canonical `suggest(info, useCase)` function providing deterministic format and quality recommendations tailored for `'icon'`, `'photo'`, `'hero'`, `'thumbnail'`, `'logo'`, and `'banner'` placements.
  - **Arbitrary Custom Metadata (`customMetadata`)**: Added `customMetadata` option to `ConvertOptions` and `convertImage`, embedding arbitrary model data (IDs, confidence, alt text, bounding boxes) into WebP (`ZAPM` RIFF chunk), PNG (`tEXt` chunk), JPEG (`COM` marker), and SVG (`<metadata>`) containers, with automated extraction in `inspect`.
  - **MCP Tool Alignment**: Updated `suggest_conversion` in `@zapwebp/mcp` to delegate directly to `@zapwebp/core`'s canonical `suggest()` heuristic engine.
  - **AI Integration Guide (`/ai-integration.md`)**: Comprehensive documentation covering OpenAI Vision (GPT-4o), Anthropic Claude, decision caching by SHA-256, and batch streaming pipelines.

- **Lossless Truth, Pixel Verification, and UX Alignment (`@zapwebp/core`, `@zapwebp/cli`, `@zapwebp/mcp`, `public/`, `content/lossless.md`)**:
  - **Pixel Identity Verification Engine (`losslessVerified`)**: Added `verifyLosslessPixels` decoding output back to uncompressed RGBA to compare against source pixels byte-for-byte; verified lossless conversions attach `losslessVerified: true` or throw `E_LOSSLESS_MISMATCH`.
  - **Source Quality Evaluation (`sourceQuality`)**: Evaluates source formats and asset characteristics (`'high'`, `'medium'`, `'low'`) explaining generational quality truth.
  - **Size Impact Analysis (`sizeImpact`)**: Computes mathematical byte ratio comparing actual lossless payload against estimated lossy equivalent, providing actionable advisory notes.
  - **Degraded Source Warning**: Detects JPEG source inputs in lossless mode and emits advisory warnings explaining that lossless preserves existing compression artifacts and bloats file sizes without improving visual quality.
  - **Web App Cockpit Guidance**: Added inline lossless explanation note below toggle switch and reactive warning banner (`#lossless-degraded-banner`) when degraded JPEG sources are uploaded.
  - **CLI Advisory Warnings**: CLI emits warning flags in stderr when `--lossless` is used on JPEG files.
  - **MCP System Instructions & Fields**: Updated hidden agent system instructions with rules against using lossless on JPEG inputs, returning `losslessVerified`, `sourceQuality`, and `sizeImpact` in tool responses.
  - **Canonical Documentation (`/lossless.md`)**: Added dedicated documentation page and Tagalog translation (`locales/tl/docs/lossless.md`) dispelling the misconception that lossless equals high visual quality.

- **Zapwebp Integration Ecosystem — Production Reliability Masterplan (`@zapwebp/shared`, `test/reliability.test.js`, `.github/workflows/reliability.yml`, `content/reliability.md`)**:
  - **Shared Reliability Infrastructure (`@zapwebp/shared/reliability`)**:
    - **50-Case Golden Corpus (`GOLDEN_CASES`, `verifyGoldenCase`)**: Established 50 comprehensive test cases covering SVG, PNG, JPEG, and WebP format permutations with bit-for-bit determinism and SHA-256 output verification.
    - **Adversarial Security Fixtures (`ADVERSARIAL_FIXTURES`, `verifyAdversarialRejection`)**: Hardened rejection suite verifying defensive protection against XML Entity Expansion (`billion-laughs.svg`), active script injection (`script-injection.svg`), external SSRF references (`external-ref.svg`), and corrupt container headers (`corrupt-header.webp`).
    - **Automated Soak Testing Harness (`runSoakTest`)**: Implemented high-iteration soak testing utility monitoring RSS memory growth (ceiling < 60MB), garbage collection behavior, and file descriptor leaks.
    - **Public Reliability Dashboard (`RELIABILITY_METRICS`, `formatReliabilityTable`)**: Exported structured reliability metrics and an ASCII dashboard formatter for all 7 integrations.
  - **Seven-Integration Hardening Across Six Core Dimensions**:
    - **Vite Plugin (`@zapwebp/vite`)**: Verified stability, security against active SVG injection in asset workers, and predictable multi-scale builds.
    - **Next.js Plugin (`@zapwebp/next`)**: Verified webpack asset compilation, adversarial vector rejection, and clean fallback modes.
    - **GitHub Action (`@zapwebp/github-action`)**: Enforced fork safety gates against malicious pull request token exfiltration and strict path traversal validation.
    - **Storage Adapters (`@zapwebp/storage`)**: Enforced boundary sandboxing with ISO 27001/27017 compliance, directory traversal rejection (`..`), and SSRF prevention against link-local and loopback cloud metadata addresses.
    - **Laravel Package (`@zapwebp/laravel`)**: Verified sanitized command invocation, zero memory leaks, and PSR-standard exception boundaries.
    - **Lens CLI (`@zapwebp/lens`)**: Implemented `safeRead` boundary sandboxing preventing unauthorized path traversal outside workspace scopes.
    - **Crop Plugin (`@zapwebp/crop`)**: Enforced strict coordinate clamping, automated bounds calculation, and platform preset exports (`avatar`, `thumbnail`, `banner`, `product`, `story`).
  - **Unified Reliability Workflow (`.github/workflows/reliability.yml`)**: Added scheduled nightly soak loops (100 iterations) and multi-platform CI matrix across Ubuntu, macOS, and Windows on Node 20 and 22.
  - **Documentation & Localization (`/reliability.md`)**: Added comprehensive documentation in English and Tagalog (`locales/tl/docs/reliability.md`) detailing the six dimensions and integration health dashboard.

### Changed

- **Web Service Foundation Migration (`@zapwebp/ui`, `public/`)**: Migrated the main web service from the educational Kite HTML toolkit (`@kitelet/core`) to a production-grade Web Components (Custom Elements v1) architecture powered by `@zapwebp/ui`. Integrated native accessible custom elements (`<zap-toast>`, `<zap-banner>`, `<zap-modal>`, `<zap-dropzone>`, `<zap-card>`), centralized reactive state machine (`createZapStore`), and design system tokens (`tokens.css`). Retained Kite exclusively in `zapwebp-docs/` for the documentation SPA.
- **Standardized Error Architecture (`@zapwebp/core`, `@zapwebp/shared`)**: Replaced all raw `new Error()` throws across `packages/core/src/` with structured `ZapwebpError` containing machine-readable `code`, actionable `fix`, documentation URL, and retryability flags.
- **Fail-Loud Metadata Verification (`@zapwebp/core`)**: Removed empty `.catch()` blocks in `MetadataRegistry` verification pass. Inspector failures or surviving metadata now fail loudly with `E_CLEAN_FAILED`.
- **In-Memory Lifecycle Truthfulness**: Fixed `convertImage` to return `originalDeleted: false` and `action: 'in_memory_only'` when running strictly in memory without filesystem deletion handlers.
- **Format Handler Error Discipline**: Added `failOn: 'error'` uniformly to all Sharp format decoders (`avif`, `gif`, `jpeg`, `png`, `svg`, `tiff`, `webp`), catching truncated or corrupt streams early.

### Removed

- **Kite Toolkit from Core Web Service (`public/vendor/kite.min.js`, root `package.json`)**: Completely removed `public/vendor/kite.min.js` (88.7 KB) and decoupled `@kitelet/core` from root workspace dependencies, eliminating 88.7 KB of unreferenced legacy runtime while preserving `@kitelet/core` in `zapwebp-docs/`.

### Fixed

- **SVG Javascript Scheme Injection**: Added explicit rejection for `javascript:` schemes in `validateSvg`, throwing structured `E_UNSAFE_SVG`.
- **SVG Extreme Aspect Ratio Guard**: Added pre-rasterization checks rejecting aspect ratios `< 0.01` or `> 100` and sub-pixel dimensions with `E_EXTREME_ASPECT_RATIO`.
- **Scale Multiplier Parsing**: Fixed `parseScales` to strip trailing `x` and `X` suffixes (`'1, 2x, 3'` -> `[1, 2, 3]`).
- **Agent Manifest & Documentation Parity**: Exported `cleanMetadata` alias for `metadata.cleanBytes`, aligning runtime exports with `agent.json`, and corrected `inspectImage` and `encodeFromRgba` signatures in `packages/core/README.md`.

### Security

- **Strict Core Isolation**: Core image conversion engine now verifies runtime isolation (`assertRuntimeIsolation`) to prevent accidental imports of unauthorized networking stacks into memory-only conversion loops.
- **Fail-Safe Sandbox Violations**: Malicious filesystem or child process access attempts by third-party plugins are trapped and rejected with `E_PLUGIN_SANDBOX_VIOLATION` rather than compromising the host system.

## [2.17.0] - 2026-11-14

### Added

- **SEO Disambiguation, Knowledge Graph Entity Binding & Manifest Schema Validation (`public/`, `zapwebp-docs/`, `packages/*`)**:
  - **Manifest Schema Compliance**: Added `$schema` (`schemas/agent-manifest.json`) and package classification `type` across `packages/sdk/agent.json`, `packages/core/agent.json`, and `packages/plugin-sdk/agent.json`, eliminating all VS Code schema diagnostics.
  - **Exact Brand Match Title & Visible H1**: Updated `public/index.html` title to `Zapwebp Converter — Fast & Free Online WebP & Image Converter` and added prominent visible `<h1>Zapwebp Converter</h1>` above the tool workspace to prevent search engines from confusing the brand name with third-party converters.
  - **Knowledge Graph Entity Disambiguation (`JSON-LD`)**: Added `alternateName` declarations (`["Zapwebp Converter", "Zap Webp Converter", "Zap WebP", "Zap Webp"]`) across `WebApplication`, `Organization`, and `WebSite` schemas to resolve Google spellchecker ("Did you mean: Zap Webp") query divergence.
  - **Targeted FAQ Schema**: Added comprehensive FAQ schema covering "What is Zapwebp Converter?" and privacy/transparency comparisons against server-side alternatives.
  - **Sitemap Refresh**: Updated all XML sitemap lastmod timestamps to `2026-11-14` across `public/sitemap.xml` and `zapwebp-docs/public/sitemap.xml` to accelerate Google Search Console re-crawling.

- **Agentic Resource Discovery (ARD) 1.0 & WebMCP Standard Implementation (`public/`, `zapwebp-docs/`, `server.js`)**:
  - **`ai-catalog.json` Manifest**: Implemented Agentic Resource Discovery (ARD) 1.0 manifest conforming to `https://agenticresourcediscovery.org/spec/v1/schema.json` at both `/ai-catalog.json` and `/.well-known/ai-catalog.json` on both `zapwebp.vercel.app` and `zapwebp-docs.vercel.app`.
  - **Declarative WebMCP Integration**: Added W3C WebModelContextProtocol declarative HTML form annotations (`toolname="convert_image"`, `tooldescription`, `toolautosubmit`, `toolparamdescription`) enabling autonomous browser agents to operate the web converter without DOM guesswork.
  - **Imperative WebMCP Tools**: Registered browser-native AI agent tools via `navigator.modelContext.registerTool` across the web application (`convert_image`, `get_converter_state`, `set_target_format`, `set_quality`) and documentation SPA (`search_documentation`, `navigate_documentation`).
  - **Performance & Security Tuning**: Preloaded Google Fonts asynchronously to eliminate 1,340ms render-blocking network delay, and configured strict headers (`Content-Security-Policy`, `Cross-Origin-Opener-Policy: same-origin`, `X-Frame-Options: DENY`).

- **Performance Optimization Masterplan & CI Benchmark Suite (`@zapwebp/core`, `bench/`, `.github/workflows/bench.yml`)**:
  - **Persistent Instance Reuse**: Reused compiled Rust vector (`@resvg/resvg-js`) and libvips (`sharp`) instances across conversions, reducing warm start conversion latency by up to 70%.
  - **Direct Target-Width Rasterization**: SVG vectors now directly rasterize to requested output width (`fitTo: { mode: 'width', value: width }`) in a single pass without intermediate scaling.
  - **CPU-Bounded Concurrency**: Implemented `parallelMap` and `ConversionPool` in `@zapwebp/core` to saturate multi-core hardware while preventing thread starvation and memory spikes.
  - **Deterministic LRU Conversion Cache**: Implemented in-memory SHA-256 `ConversionCache` with hit/miss statistics and byte limit eviction for instantaneous idempotent re-conversions.
  - **CI Benchmark Runner (`bench/runner.js`)**: Added automated benchmark harness tracking cold start (< 250ms), warm start (< 50ms), SVG rasterization (< 25ms), 1080p PNG (< 80ms), batch throughput (< 2.5s for 100 files), and peak memory (< 80 MB RSS).
  - **CI Workflow**: Added `.github/workflows/bench.yml` executing `pnpm bench` on pull requests with artifact retention.

- **Zapwebp SDKs — Agentic Development & DX Enhancement (`@zapwebp/core`, `@zapwebp/sdk`, `@zapwebp/plugin-sdk`, `@zapwebp/create-zapwebp`)**:
  - **`agent.json` Runtime Discovery Manifest**: Shipped machine-readable agent manifests in `@zapwebp/core`, `@zapwebp/sdk`, and `@zapwebp/plugin-sdk` allowing AI coding agents (Cursor, Claude Desktop, Antigravity, Windsurf) to discover all functions, options, errors, and copy-paste examples directly from `node_modules` or `unpkg`.
  - **Structured Error Envelope (`ZapwebpError`)**: Upgraded error instances across core and SDK with `code`, `message`, `fix`, `docs`, `retryable: boolean`, `suggestedFix?: Record<string, unknown>`, and machine-readable `.toJSON()` serialization.
  - **`nextAction` Chaining Hints**: All SDK methods (`convert`, `inspect`, `verifyClean`, `verifyAlpha`, `suggestConversion`, `auditCommand`) attach contextual `nextAction` objects `{ tool, arguments, reason }` to guide autonomous agent workflows.
  - **Typed Tool Discovery (`listTools()`)**: Exported typed tool schemas matching MCP specifications from `@zapwebp/core` and `@zapwebp/sdk` for runtime UI and tool menu discovery.
  - **Complete 12-Method `@zapwebp/sdk` API**:
    - `convert(opts | input, options)`: Single and multi-target conversion with alpha preservation and `nextAction`.
    - `convertBatch(opts | inputs, options)`: Concurrent batch processing with progress report.
    - `convertUrl(opts | url, options)`: Private-subnet guarded remote URL fetch and conversion.
    - `inspect(opts | input)`: Container chunk analysis, alpha detection, and target recommendations.
    - `inspectUrl(opts | url)`: Remote URL inspection without persisting to disk.
    - `verifyClean(opts | input)`: Residual metadata audit for EXIF/XMP/IPTC/C2PA chunks.
    - `verifyAlpha(opts | input)`: Pixel-level alpha inspection confirming transparency presence.
    - `suggestConversion(opts)`: AI agent helper analyzing format and placement (`icon`, `hero`, `thumbnail`, `photo`).
    - `auditCommand(opts | command)`: Automated analyzer detecting alpha loss bugs in ImageMagick/ffmpeg/cwebp.
    - `listTools()`: Runtime MCP tool discovery.
    - `getAgentManifest()`: Programmatic retrieval of SDK discovery manifest.
    - `getUsage()`: Local offline memory/operations metrics and remote quota tracking.
  - **Universal `ImageInput` Adapter**: Standardized `resolveInput` across `Buffer`, `Uint8Array`, `ArrayBuffer`, `Blob`, inline SVG markup (`<svg`), Base64 Data URIs, and local file paths.
  - **Testing Fixtures (`@zapwebp/core/testing`)**: Exported `createMockSvg` and `createMockImage` helper utilities for reproducible integration testing.
  - **`@zapwebp/create-zapwebp` Scaffolder Enhancement**: Generated plugins now include `agent.json`, `EXAMPLES.md`, and `TEST_SPEC.md` out of the box.

- **`zapwebp-lens` — Read-Only Hardening & CI Capabilities (`packages/lens`)**:
  - **Safe I/O & Sandbox**: Enforced symlink rejection (`E_SYMLINK`) and 100 MB read limits (`--max-bytes`) with `E_FILE_TOO_LARGE`.
  - **Isolated Temp Writes**: Implemented `safeTempWrite` via `mkdtemp` in `os.tmpdir()` with `realpath` escape verification and owner-only `0o600` permissions.
  - **Decode Timeouts**: Guarded all decodes with automated 5,000ms timeout (`--timeout`) with `E_DECODE_TIMEOUT`.
  - **SVG Security Gate**: Integrated `checkSvgSafety` rejecting active SVG elements with `E_UNSAFE_SVG` unless `--allow-unsafe` is provided.
  - **Standardized CI Semantics**: Standard exit codes (`0`: success, `1`: user error / dirty metadata, `2`: argument error, `3`: internal error), stable JSON envelope `{ version, tool, command, result, errors }`, and `E_OPEN_IN_CI` guard.
  - **3 New Read-Only Capabilities**:
    - `verify <file>`: Cryptographic SHA-256 verification against `--expected-sha256` or `--from-manifest`.
    - `diff --visual <src> <tgt>`: Interactive browser viewer with pixel diff count, percentage, and SSIM estimation.
    - `report <files...> --html [out]`: Self-contained static HTML report table for GitHub Actions PR review artifacts.

### Fixed

- **REST API Endpoint Discoverability & Browser Routing (`@zapwebp/api`, `server.js`)**:
  - Added dedicated GET descriptor handlers for `/api/v1/convert`, `/api/v1/inspect`, and `/api/v1/batch` returning machine-readable JSON endpoint schema, required fields, and copy-pasteable curl examples.
  - Browser requests (`Accept: text/html`) hitting API endpoints directly in browser URL bars are automatically redirected (303) to the interactive documentation at `https://zapwebp-docs.vercel.app/api`.
  - Added seamless endpoint aliases for `/api/convert`, `/api/inspect`, and `/api/batch` routing directly to `/api/v1/*`.
  - Replaced the static HTML 404 fallback for API requests with a structured JSON error response (`E_NOT_FOUND`) detailing available endpoints and documentation links.
  - Removed deprecated static stubs in `public/api/` preventing static file handler collision with live Express API routes.
- **Documentation i18n & Sitemap Title Keys (`zapwebp-docs`, `locales/`)**:
  - Fixed untranslated `title.Stability`, `title.Performance`, and `title.Core Freeze` keys displaying raw key names in footer sitemaps, breadcrumbs, pagination, and sidebars across documentation pages.
  - Added localized strings for `title.Stability` ("Katatagan (Stability)"), `title.Performance` ("Bilis at Performance"), `title.Core Freeze` ("Pag-freeze ng Core (Hardening)"), and `title.Common FAQs` across English and Tagalog catalogs.
  - Hardened `t()` translation helper to safely fall back to route titles and clean key prefixes (`key.slice(6)`) if any key is missing, preventing raw template strings from leaking to UI surfaces.
- **Documentation Route Aliases**: Added explicit route resolution for `/sdk/plugin`, `/sdk/core`, and `/sdk/cli` across `zapwebp-docs/src/routes.ts`.

### Fixed

- **Documentation SPA Routing & 404 Resolution (`zapwebp-docs`, `public/`)**:
  - Eliminated stale static `404.html` from satellite repository deployments by updating `scripts/deploy-repos.js` to prune deleted source files before mirroring into distribution repositories.
  - Replaced abrupt static 404 intercepts with a high-craft in-SPA 404 error boundary card displaying brand lockup, exact requested path, and 1-click navigation to Overview, Web Converter, and key documentation sections.
  - Added comprehensive route aliases in `zapwebp-docs/src/routes.ts` (`/vscode`, `/crop`, `/lens`, `/laravel`, `/actions`, `/quickstart`, `/target-lock`, `/mcp-agent`, `/ai`, `/privacy-policy`, etc.) resolving all shorthand documentation URLs without 404 errors.
  - Attached full 4-column documentation sitemap directory and trust bar directly to 404 and error boundaries in `zapwebp-docs/src/router.ts`.
  - Corrected all outbound documentation and extension links in `public/index.html` footer to canonical destinations (`/plugins/vscode`, `/docs`, `/safety`, `/clean`, `/cli`, `/sdk/core`, `/plugins/vite`, `/plugins/next`, `/plugins/storage`, `/plugins/github-action`).

## [2.16.0] - 2026-11-14

### Added

- **Target Locking — Smart Ingestion & Size Validation Gateway (`@zapwebp/core`, `@zapwebp/shared`, `@zapwebp/cli`, `public/`)**:
  - Implemented 4-Stage Ingestion Gate:
    - **Stage 1 (Detect)**: Magic byte sniffing deterministically detects container headers without trusting file extensions.
    - **Stage 2 (Lock Decision)**: Added `sameFormat: 'passthrough' | 'reencode' | 'reject'`. In pass-through mode, inputs already in the target format bypass decode/encode overhead entirely for zero generational loss and sub-millisecond return. In reject mode, throws structured `E_SAME_FORMAT_REJECTED`.
    - **Stage 3 (Size Bounds)**: Pre-decode ingress bounds validation enforcing `minInputBytes` (`E_INPUT_TOO_SMALL`) and `maxInputBytes` (`E_INPUT_TOO_LARGE`).
    - **Stage 4 (Binary Search Compression)**: Rapid binary search converges on `maxOutputBytes` over quality range $[10, initialQuality]$ in $\le 5$ iterations, reducing CPU overhead by ~70% compared to linear decrements.
  - Implemented 3 size contract modes:
    - `compress` (default): Optimizes quality to fit under `maxOutputBytes`.
    - `strict`: Rejects conversion immediately if initial output exceeds limit (`E_OUTPUT_TOO_LARGE`) or falls below minimum (`E_OUTPUT_TOO_SMALL`).
    - `flexible`: Emits non-blocking warnings while preserving full quality without rejecting.
  - New CLI flags: `--same-format <passthrough|reencode|reject>`, `--size-mode <compress|strict|flexible>`, `--flexible`, `--min-input <bytes>`, `--max-input <bytes>`, `--min-output <bytes>`, `--max-output <bytes>`.
  - Added CLI pass-through reporter: shows `⚡ [same-format passthrough]` prefix and size warnings.
  - Web UI Settings slideover integrates dedicated "Same-Format Ingestion", "Size Contract Mode", and "Minimum Output Bound" controls cards.
  - Web UI results cards render high-contrast `⚡ SAME FORMAT · NO LOSS` badge on passed-through assets.
  - Bounded web app vertical spacing: dropzone card layout refined to maintain ergonomic breathing room on desktop and mobile viewports.
  - Full documentation and bilingual parity in `content/lock-target.md` and `locales/tl/docs/lock-target.md`.

## [2.15.0] - 2026-11-12

### Added

- **Original Asset & Cleanup Lifecycle Management (`@zapwebp/shared`, `@zapwebp/core`, `@zapwebp/cli`, `public/`)**:
  - Implemented 3-dimension lifecycle policy: `keepOriginal` (default: `true`), `deleteOnDownload` (default: `false`), and `cleanupDelay` (`immediate` | `session` | `manual`).
  - Core engine attaches structured `lifecycle` metadata to all conversion results detailing source status, backup locations, and undo eligibility.
  - CLI journal supports pre-deletion file backups (`.zapwebp/backups/<txId>/`), journaled operations, and atomic undo with `zap undo`.
  - Non-interactive CLI deletion protection: `--delete-original` strictly requires explicit `--yes` confirmation flag or exits with `E_CONFIRMATION_REQUIRED`.
  - Added garbage collection pruning command: `zap gc [--all] [--dry-run]` to safely purge backup caches.
  - Web UI Settings slideover integrates dedicated "Original Files" and "After download" lifecycle controls cards with live confirmation dialog for files > 1 MB.
  - Added non-intrusive interactive toast notifications with instant 1-click "Restore" action for auto-cleared downloads.

### Changed

- **Web App Spacing, Responsiveness & Deletion Persistence (`public/`)**:
  - Decluttered hero section by removing redundant badge banners, tightening vertical padding across desktop (820px max-width) and mobile devices.
  - Implemented collapsible cockpit settings toolbar on smaller screen viewports: format selector remains immediately accessible while advanced controls (Scales, Quality, Modes, Background) collapse behind a responsive "Settings" toggle button.
  - Single-file converted layout optimizes action buttons on mobile: prominent primary "Download" button paired with balanced secondary action buttons (Inspect, Crop, Share, Delete).
  - Hardened IndexedDB transaction lifecycle: awaited database write passes on conversion and reactive re-conversion, eliminated race conditions, and ensured `dbClearFiles` and `dbDeleteFile` reliably purge local browser storage so deleted files never reappear upon page refresh.
  - Updated web application script caching token to `v=2.15.0`.

## [2.14.0] - 2026-11-08

### Added

- **GitHub Actions Hardening & Ecosystem Readiness (`packages/github-action` v1.2.0, `content/plugins/github-action.md`)**:
  - Implemented immutable SHA-pinned release recommendations and pre-built GitHub Container Registry (GHCR) image configuration (`ghcr.io/zapwebp/zapwebp-github-action:v1.2.0`).
  - Added strict Least-Privilege permission matrix documentation (`check`: `contents: read`, `comment`: `pull-requests: write`, `commit`: `contents: write`).
  - Implemented Fork Safety Gate (`assertForkSafety`, `isForkPullRequest`) automatically blocking `commit` mode on fork pull requests with structured error `E_FORK_COMMIT_FORBIDDEN`.
  - Added strict input validation in `inputs.js` preventing path traversal (`..`), leading slashes, newlines, and malicious injection across all parameters.
  - Implemented structured GitHub Actions workflow annotations (`core.error`, `core.notice`, `core.warning`, `core.setFailed`) with structured error codes, file paths, and remediation commands.
  - Implemented automated PR failure comments in `check` mode posting formatted Markdown tables of out-of-date assets with runnable local fix commands (`npx zapwebp <files>`).
  - Implemented hash-based idempotency caching (`.zapwebp/hashes.json`) skipping re-conversion of identical assets to conserve CI runner minutes.
  - Implemented 3-attempt exponential backoff retry (`retry`) on transient network errors (`ETIMEDOUT`, `ECONNRESET`, 429, 502, 503, 504) for GitHub REST API calls.
  - Implemented log sanitization (`sanitizeLog`) redacting runner workspace paths and masking authorization tokens.
  - Added GHCR publishing workflow (`.github/workflows/publish-action-image.yml`), action linting workflow (`.github/workflows/action-lint.yml`), and multi-OS test matrix workflow (`.github/workflows/test-action.yml`) verifying Ubuntu, macOS, and Windows runners across all three modes.
- **Core Engine Freeze & Enterprise Architecture (`@zapwebp/core`, `content/freeze.md`, `locales/tl/docs/freeze.md`)**:
  - Implemented the 5-layer Enterprise Architecture freezing Layer 2 (Core Engine) with exactly seven canonical public functions (`convert`, `inspect`, `registerFormat`, `registerMetadataHandler`, `registerTransform`, `getVersion`, `getFormats`) and five interfaces (`ConvertOptions`, `InspectResult`, `FormatHandler`, `MetadataHandler`, `TransformStep`).
  - Refactored modular internal engine subsystems: `engine/` (pure decode/transform/encode pipeline), `safety/` (SVG defense, SSRF blocking, path sandbox), `registry/` (Open/Closed format, metadata, and transform registries), `journal/` (append-only transaction journal), and `errors/` (structured `ZapwebpError` catalog).
  - Enforced 10 Hardening Disciplines: zero external runtime dependencies beyond WASM/TS modules, zero I/O in core (pure byte buffers in, byte buffers out), zero environment variables or configuration files in core, byte-level output determinism verified by SHA-256 hashes, zero silent catches, 95%+ test coverage, physical zero telemetry, cross-platform parity, and SemVer locking.
  - Aligned architecture with ISO/IEC 25010 (Software Quality), ISO/IEC 27001 (Information Security), ISO/IEC 27017 (Cloud Security), and ISO/IEC 27018 (Cloud Privacy).
  - Authored `/freeze` documentation guide with bilingual Tagalog parity (`locales/tl/docs/freeze.md`), route registration, and `llms.txt` cataloging.
- **VS Code Extension Multi-Tier Cloud Fallback & Zero-Install Conversion (`apps/vscode` v1.2.2)**:
  - Eliminated `'zap.cmd' is not recognized as an internal or external command` failures by implementing 4-tier conversion execution: Tier 1 (In-process native bindings), Tier 2 (Bundled Node CLI runner), Tier 3 (Seamless cloud conversion fallback via `https://zapwebp.vercel.app/api/convert`), and Tier 4 (Actionable error dialog with "Open Docs" and "Copy Install Command" buttons).
  - Packaged `apps/vscode/zapwebp-vscode-1.2.2.vsix`.
- **Docs Vercel SPA Routing, Comprehensive Footer Sitemap & In-App Custom 404 (`zapwebp-docs`, `zapwebp-docs/vercel.json`, `zapwebp-docs/src/render.ts`, `zapwebp-docs/src/router.ts`)**:
  - Permanently resolved edge 404 overrides on subpaths (`/mcp`, `/cli`, `/about`, `/faq`, etc.) by removing the static `404.html` from `public/` and configuring standard SPA rewrites (`/(.*)` -> `/index.html`) in `vercel.json`.
  - Implemented a comprehensive, responsive 4-column Documentation Footer Sitemap rendered on all 33 documentation pages with direct links categorized across Core Engine, Plugins & Frameworks, Developer SDKs & APIs, and Platform & Governance.
  - Added article metadata action bar (view raw markdown, open GitHub issue, contribute translation, back to top) and bottom governance trust bar with license and ecosystem links.
  - Implemented an elegant in-app custom 404 view in `zapwebp-docs/src/router.ts` for unrecognized URLs with quick links back to Overview and FAQs.
- **Web App Spacing, Responsiveness & Deletion Persistence (`public/`)**:
  - Removed visual clutter hero text (`hero.badge`, `hero.title`, `hero.description`) from the top of the converter workspace in `public/index.html` and `public/app.js`, placing focus immediately on the dropzone.
  - Balanced desktop and mobile spacing: tuned `.dropzone-area` padding and height to eliminate awkward vertical voids, capped desktop workspace width at 820px, and resized touch targets for mobile viewports.
  - Hardened IndexedDB deletion: updated `dbDeleteFile` and `dbClearFiles` to await transaction completion (`tx.oncomplete`) and `req.onsuccess`, preventing deleted images from reappearing on page refresh.
- **Storage Hardening, Privacy & ISO Standards Compliance (`@zapwebp/storage`, `content/plugins/storage.md`, `content/security.md`, `content/privacy.md`)**:
  - Implemented Storage Security Baseline in `packages/storage/src/sanitize.js`: path sandboxing enforcing 1024-byte path bounds, null-byte rejection, `..` directory traversal elimination (`E_PATH_TRAVERSAL`), absolute filesystem path blocking, and `file://` scheme rejection.
  - Implemented zero-credential leakage guarantee (`stripCredentials`) redacting Bearer tokens, Basic authorization headers, and API keys from error outputs and logs.
  - Autonomous SSRF prevention via `validateSafeUrl` and `isPrivateIp` blocking internal subnets (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `127.0.0.1`), link-local metadata endpoints (`169.254.169.254`), and IPv6 loopbacks.
  - Hardened Neocities adapter with automated rate-limit pacing and public web host privacy disclosure warnings (noting 24-month server access log retention).
  - Exported official Supabase Row Level Security (RLS) and Firebase Storage Security Rules templates enforcing least privilege.
  - Implemented bounded worker concurrency pool for batch uploads (`uploadMany`, default: 4 concurrent workers).
  - Implemented and exported universal `validateAdapterContract` and `validateStorageConfig` validators.
  - Documented statutory jurisdiction under the **Republic of the Philippines** and full compliance with **Republic Act No. 10173** (Data Privacy Act of 2012 / DPA) with Transparency, Legitimate Purpose, and Proportionality principles.
  - Formally documented alignment with **ISO/IEC 27001:2022** (A.8.1, A.9, A.10, A.12, A.13, A.18) and **ISO/IEC 27017:2015** cloud security controls with full Tagalog bilingual parity.
- **Final Hardening, Stability & Performance Governance (`content/stability.md`, `content/performance.md`, `CONTRIBUTORS.md`)**:
  - Implemented the complete 22-code canonical error taxonomy across `@zapwebp/shared` and `@zapwebp/ui` with actionable `fix` suggestions and agent specifications.
  - Hardened `@zapwebp/storage` with automated 3-attempt exponential backoff retry (`writeWithRetry`) on transient network and rate-limit failures, failing fast on permanent auth exceptions.
  - Authored authoritative guides for Stability & Error Boundaries (`/stability`) and Performance & Resource Budgets (`/performance`) with bilingual Tagalog localization (`locales/tl/docs/`).
  - Published root contributor recognition directory (`CONTRIBUTORS.md`) acknowledging maintainers, ecosystem contributors, and translators.
- **AI-Aware Subject Detection & Crop Plugin Expansion (`@zapwebp/crop`)**:
  - Implemented Mode 1 — Body-Posture (`mode: 'body'`) with `BODY_PRESETS` (`head`, `head-shoulders`, `upper-body`, `full-body`) detecting keypoints via MoveNet SinglePose and anatomic heuristics.
  - Implemented Mode 2 — Object-Aware (`mode: 'object'`) detecting dominant foreground subjects via COCO-SSD and contour segmentation.
  - Implemented Mode 3 — Smart-Subject (`mode: 'subject'`) offering model-free 0 KB algorithmic saliency using edge/color contrast (`attention`) and 16-bin local Shannon information density (`entropy`) via 2D Summed-Area Table integral image querying ($O(1)$ multi-scale window evaluations).
  - Added universal percentage padding expansion (`padding: 0-0.5`) and target aspect ratio box anchoring (`computeCropRect`).
  - Added fail-safe fallback chain degrading gracefully to Smart-Subject attention analysis without throwing errors.
  - Interactive Cropper Modal UI updated with mode selector chips (`Auto`, `Body-Posture`, `Object-Aware`, `Smart-Subject`, `Manual`), body presets, and live offscreen canvas detection.
- **VS Code Extension Multi-Tier Execution & VSIX Packaging (`apps/vscode` v1.2.1)**:
  - Eliminated `zap.cmd` missing command errors on Windows by bundling self-contained CLI runner in `dist/zap.js` for zero-install offline fallback.
  - Packaged `apps/vscode/zapwebp-vscode-1.2.1.vsix` with hardened multi-tier fallbacks.
- **JSON Schema Specification for Agent Manifests (`schemas/agent-manifest.json`, `zapwebp-docs/public/schemas/agent-manifest.json`, `public/schemas/agent-manifest.json`)**:
  - Implemented authoritative JSON Schema (Draft 2020-12) validating all 13 package agent manifests (`agent.json`).
  - Validates package identity, architecture capabilities, formats, commands, flags, MCP tools/resources, and runtime compatibility.
  - Added workspace-level `.vscode/settings.json` mapping `**/agent.json` to `./schemas/agent-manifest.json` for offline IDE autocomplete, validation, and hover tooltips.
- **Full Multi-Format Laravel Package (`@zapwebp/laravel`, `zapwebp/laravel`)**:
  - Implemented `ConversionResult` value object holding verified metrics (`outputPath`, `originalSize`, `convertedSize`, `format`, `hasAlpha`, `durationMs`) with `savedBytes()`, `savedPercentage()`, and `Stringable` contract.
  - Implemented `ZapConvertCommand` (`php artisan zap:convert`) supporting single files, recursive directories, format target locking, quality, clean mode, and dry-run console reporting.
  - Implemented `ZapCheckCommand` (`php artisan zap:check`) supporting image integrity checks, alpha transparency enforcement (`--assert-alpha`), and metadata auditing.
  - Implemented native Blade directives (`@zapwebp`, `@picture`, `@srcset`) and global helper functions (`zap_url`, `zap_picture`, `zap_srcset`) for modern `<picture>` markup with AVIF/WebP sources.
  - Added test suite with PHP syntax verification (`php -l`), helper execution, and `ConversionResult` calculation.
- **Full Multi-Format Vite Support (`@zapwebp/vite`, `zapwebp-vite`)**:
  - Expanded asset conversion from SVG-only to all supported image formats: SVG, PNG, JPEG, WebP, AVIF, GIF, TIFF.
  - Added multi-format generation in parallel (e.g. `formats: ['webp', 'avif']`).
  - Added query string import transformation: `?picture` (returns sources object for modern picture tags), `?srcset` (returns responsive srcset string), and `?zapwebp` (returns optimized URL).
  - Added `generatePictureHtml` helper and dev server middleware for on-the-fly converted image delivery.
- **Full Multi-Format Next.js Support (`@zapwebp/next`, `zapwebp-next`)**:
  - Expanded image scanning and pre-compilation build hooks from SVG-only to all raster and vector image formats.
  - Implemented official Next.js image custom loader `zapwebpLoader` for `<Image loader={zapwebpLoader} ... />` and `images.loaderFile`.
  - Added parallel multi-format asset generation (`formats: ['webp', 'avif']`).
  - Updated Webpack asset rules for all raster and vector extensions.
- **Comprehensive Common FAQs Documentation (`content/faq.md`, `zapwebp-docs/content/faq.md`, `locales/tl/docs/faq.md`, `zapwebp-docs/src/routes.ts`)**:
  - Authored definitive, multi-lingual troubleshooting and FAQ guide covering official package naming scopes, npm and npx 404 resolution, Socket.dev dependency alerts interpretation (sharp CVE patches, young publisher heuristics, native binary install scripts), VS Code extension multi-tier execution (`zap.cmd` elimination), deterministic alpha transparency preservation (`E_ALPHA_NOT_REPRESENTABLE`), SVG defensive gates (`E_UNSAFE_SVG`), fail-open Laravel middleware, and AI agent MCP configurations.
  - Registered `/faq` route and `/faqs` canonical alias with bilingual i18n support in `zapwebp-docs` and `llms.txt`.

### Fixed

- **UI State Store Anti-Simulation (`@zapwebp/ui`)**:
  - Removed simulated progress and fallback object generation in `packages/ui/src/state/index.js` when no `uploader` callback was provided.
  - Implemented explicit fail-fast rejection throwing `E_UPLOADER_REQUIRED` with dedicated error mapping in `ERROR_MAP`.
- **Laravel Upload Middleware Logging (`@zapwebp/laravel`)**:
  - Added `\Illuminate\Support\Facades\Log::warning` to `ConvertUploads.php` to log conversion exceptions before falling open.
- **Dependency Security Patches & Sharp Upgrade**:
  - Upgraded `sharp` to `^0.35.5` in `@zapwebp/core` and `apps/vscode`, resolving inherited `libvips` (CVE-2026-33327, CVE-2026-33328, CVE-2026-35590) and `libheif` vulnerabilities.
  - Upgraded `vite` in `zapwebp-docs` to `^8.3.5`, achieving clean zero-vulnerability audit (`pnpm audit`).
- **Workspace Version Synchronization**:
  - Synchronized root `package.json` version from `1.1.0` to `2.14.0` matching `CHANGELOG.md` and release governance.
- **Schema Resolution & SPA Rewrite Conflict (`zapwebp-docs/vercel.json`, `vercel.json`)**:
  - Fixed `Parse error at offset 0` in VS Code and IDE schema validators caused by documentation catch-all rewrite rules serving HTML (`index.html`) on schema requests.
  - Deployed `agent-manifest.json` and `plugins.schema.json` to static assets directories across `zapwebp-docs` and root web app.
  - Added strict Vercel rewrite exclusion pattern `((?!schemas/|content/|assets/|locales/|.*\\..*).*$)` preventing static assets with extensions or under `/schemas/` from being rewritten to `index.html`.
  - Added HTTP headers `Content-Type: application/json; charset=utf-8` and `Access-Control-Allow-Origin: *` for all `/schemas/(.*)` routes.
- **MCP Package Name & npx Resolution (`@zapwebp/mcp`)**:
  - Fixed documentation, quickstart guides, CLI error outputs, and examples across `content/mcp.md`, `content/index.md`, `content/developers.md`, `scripts/translate-docs.js`, and `zapwebp-docs/` from `npx zapwebp-mcp` (which caused npm registry 404 errors) to `npx -y @zapwebp/mcp`.
  - Explicitly clarified Claude Desktop, Cursor, and Windsurf MCP configuration templates with scoped package name `@zapwebp/mcp`.
- **Web App Deletion Persistence & IndexedDB Sync (`public/app.js`)**:
  - Fixed issue where deleting an individual image (`removeItem`) or clearing all converted files (`clearAllItems`) only cleared in-memory state while leaving IndexedDB (`zapwebp-db`) records intact, causing deleted images to reappear upon browser refresh.
  - Wired `dbDeleteFile(id)` into `removeItem(id)` and `dbClearFiles()` into `clearAllItems()`, guaranteeing permanent deletion across sessions.
- **Web App Workspace Decluttering (`public/index.html`, `public/styles.css`)**:
  - Removed visual hero clutter (`100% In-Browser · Zero Server Uploads`, `Convert correctly.`, and `Transparency preserved • Metadata stripped • Zero server uploads`), placing the converter workspace directly in primary focus.
  - Added semantic, screen-reader accessible `<h1>` (`.sr-only`) preserving WCAG 2.2 AA document hierarchy and search indexing without visual distraction.
- **Mobile Responsive Controls & Collapsible Settings Toolbar (`public/index.html`, `public/styles.css`, `public/app.js`)**:
  - Implemented collapsible settings cluster in the cockpit controls bar (`.cockpit-advanced-cluster`) with an interactive toggle button (`#cockpit-toggle-btn`) on screens < 640px.
  - Keeps primary format pills immediately reachable while hiding advanced controls (Scales, Quality slider, Lossless and Clean Mode switches) behind an on-demand expandable panel, eliminating mobile screen crowding.
  - Optimized single result card action buttons (`Download`, `Inspect`, `Crop`, `Share`, `Delete`) with responsive touch targets (minimum 44px) and full-width primary download button on mobile devices.
- **Brand Identity & Footer Design Redesign (`public/zapwebp.svg`, `public/index.html`, `public/styles.css`)**:
  - Restored authentic brand vector logo across all public and documentation asset directories.
  - Fixed footer link color overrides in dark mode and corrected `data-i18n` span targeting preventing text destruction.
- **Documentation SPA Rewrites & 404 Resolution (`zapwebp-docs/vercel.json`)**:
  - Fixed Vercel routing 404 error on `/cli`, `/mcp`, and documentation sub-pages by eliminating unsupported negative lookahead PCRE regex patterns in `source`.
  - Configured explicit static bypass rules for `/schemas/*`, `/content/*`, `/locales/*`, and `/assets/*`, while routing documentation routes to `/index.html`.
- **Custom Branded 404 Pages (`public/404.html`, `zapwebp-docs/public/404.html`)**:
  - Implemented standalone, zero-dependency, theme-reactive custom 404 error pages for both the web app and docs portal.
  - Features the authentic brand vector logo, high-contrast status badge, and recovery navigation to the Web Converter and Documentation Overview.
- **Visual Spacing & Screen-Reader Typography (`public/styles.css`)**:
  - Defined standard accessible `.sr-only` utility class ensuring semantic heading tags remain 100% visually hidden with zero layout impact.
  - Eliminated vertical over-stretching on mobile dropzone (`calc(100dvh - ...)`) in favor of balanced `230px` natural height.
  - Optimized desktop `.page-content` alignment and padding, eliminating excessive top/bottom voids.

## [2.13.1] - 2026-11-08

### Added

- **Vector SVG Brand Asset Optimization (`public/zapwebp.svg`, `public/assets/zapwebp.svg`, `zapwebp-docs/public/zapwebp.svg`)**:
  - Replaced 646 KB raster-embedded SVG logos with a precision-crafted, high-fidelity vector SVG (2.06 KB, 99.7% payload reduction).
  - Dramatically improves Largest Contentful Paint (LCP) and Speed Index metrics on web app and documentation sites.
- **Enhanced Footer Sitemap & Product Architecture Tagline (`public/index.html`, `public/styles.css`)**:
  - Added descriptive architecture tagline under the brand link communicating zero-telemetry, memory-only execution.
  - Added descriptive subtitles and badges across all documentation links in the 4-column sitemap directory.
  - Added direct extension download links for Open VSX and VS Marketplace.
- **Static Configuration Manifest (`public/zapwebp.json`)**:
  - Added clean default static configuration file eliminating console 404 errors during client-side target lock initialization.
- **Enhanced Single & Multiple Image Results View (`public/app.js`, `public/styles.css`)**:
  - Added dedicated Crop button and "+ Convert Another Image" trigger to the single image card layout.
  - Added Crop button alongside preview and download across grid cards and list view rows.
  - Enhanced elevation, border contrast, and touch targets across single card and batch grid components.

### Fixed

- **Web App Upload Blocker & Dropzone Black Screen (`public/app.js`)**:
  - Fixed `Uncaught ReferenceError: currentViewMode is not defined` on line 1838 when uploading single or multiple files.
  - Restored seamless transition between idle dropzone, converting skeleton, single-file card, and batch grid layout.
- **VS Code Extension Windows `spawn EINVAL` & CLI Discovery (`apps/vscode/src/core.js`)**:
  - Completely eliminated Windows `spawn EINVAL` errors by switching CLI execution to direct `node.exe` invocation with injected `NODE_PATH` and safe `cmd.exe /d /s /c` fallback patterns.
  - Updated extension icon to `apps/vscode/zapwebp_logo.png` and synced `apps/vscode/icon.png`.
  - Removed 8 redundant activation event warnings from `apps/vscode/package.json` for modern VS Code compatibility.
  - Repackaged `zapwebp-vscode-1.2.0.vsix` with zero warnings and verified multi-format conversion.
- **Accessibility & Heading Hierarchy (`public/index.html`, `public/tokens.css`)**:
  - Added `<h2 class="sr-only">Platform Directory &amp; Documentation</h2>` before footer columns and adjusted footer titles from `<h4>` to `<h3>` to ensure strictly descending heading levels.
  - Changed `<aside class="settings-slideover-panel" role="dialog">` to `<div class="settings-slideover-panel" role="dialog">` to comply with W3C HTML-ARIA rules.
  - Updated `--gray-600` text color in `public/tokens.css` from `#73776b` to `#575c50` (light mode) and `#9ca296` (dark mode), lifting contrast ratio from 4.3:1 to > 6.5:1 to exceed WCAG 2.1 AA requirements.
- **Mobile Cockpit Bar Responsiveness (`public/styles.css`)**:
  - Fixed flex-wrap layout glitch on mobile devices (320px–393px viewports) where the `3x` scale button awkwardly wrapped to a second line.
  - Added fluid equal-width distribution for `.format-pills` and `.scale-toggles` with `flex-wrap: nowrap !important;`.
- **Render-Blocking Resources & Security Headers (`public/index.html`, `public/vercel.json`)**:
  - Added `defer` attribute to `<script src="/vendor/fflate.min.js">` in `public/index.html`.
  - Removed stray `<br />` preceding `<h1>` to eliminate layout shift (CLS).
  - Added `Cross-Origin-Opener-Policy: same-origin-allow-popups` security header in `public/vercel.json`.

### Added

- **Centralized Zero-Trust SSRF Defense Module (`@zapwebp/shared/security`)**:
  - Implemented `isPrivateIp` and `validateSafeUrl` enforcing Rule 6.3 across all subsystems.
  - Automatically blocks IPv4 loopback (`127.0.0.0/8`), private networks (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), cloud metadata services (`169.254.0.0/16`, `169.254.169.254`), CGNAT (`100.64.0.0/10`), IPv6 loopback (`::1`), link-local (`fe80::/10`), unique local (`fc00::/7`), and IPv4-mapped IPv6 ranges (`::ffff:...`).
  - Integrated into `@zapwebp/mcp` (`fetchUrlImage`), `@zapwebp/sdk` (`resolveInput`), and `@zapwebp/edge` (`createZapHandler`).
- **Self-Contained Standalone Runner in VS Code Extension (`apps/vscode`)**:
  - Bundled `dist/zap.js` directly into the VS Code extension package via `esbuild`, providing a complete local runner inside `dist/`.
  - Added `resolveNodeExecutable()` resolving the platform Node.js binary (`C:\Program Files\nodejs\node.exe`, standard paths) to safely execute the runner without command shell wrapping or Node CVE-2024-27980 restrictions.
  - Repackaged `zapwebp-vscode-1.2.0.vsix` with zero external runner requirements, supporting SVG, PNG, WebP, AVIF, JPEG, GIF, and TIFF across any workspace folder.

### Fixed

- **Cyclic Workspace Dependencies (`@zapwebp/crop` & `@zapwebp/plugin-sdk`)**:
  - Removed devDependency loop between `@zapwebp/crop` and `@zapwebp/plugin-sdk`, resolving all cyclic dependency warnings during pnpm package installation.
- **REST API Multipart Field & Extension Flexibility (`@zapwebp/api`)**:
  - Updated `/api/v1/convert` to accept image payloads across `file`, `image`, and `svg` form fields via `upload.fields`.
  - Relaxed extension validation for generic binary blobs (`.bin`) when magic bytes correspond to a supported raster/vector format.
- **SDK Remote API Mode Multipart Payload Alignment (`@zapwebp/sdk`)**:
  - Fixed remote conversion payload generation to infer extension from magic bytes (`detectFormat`) and populate both `file` and `svg` fields, ensuring seamless compatibility with any Zapwebp API endpoint.
- **Web App Modal i18n Translation Attributes (`public/index.html`)**:
  - Re-attached localized `data-i18n` attributes across preview modal view tabs, metrics, and action buttons (`modal.tab_converted`, `modal.tab_original`, `modal.tab_side_by_side`, `modal.dimensions`, `modal.file_size`, `modal.reduction`, `modal.btn_crop`, `modal.btn_download`).

## [2.12.0] - 2026-11-07

### Added

- **Full Web Platform Real-Time i18n Translation Engine (`public/app.js`, `public/locales`)**:
  - Implemented client-side translation engine supporting English (`en`) and Tagalog (`tl`) across hero, navigation, dropzone, cockpit controls, results cards, batch header, preview modal, crop dialog, and footer sitemap.
  - Added real-time language toggling via `#header-lang-btn` and `#footer-lang-btn` with localStorage persistence and immediate DOM updates without page reloads.
  - Added static JSON locale mirrors in `public/locales/` ensuring static host compatibility on Vercel (`Zapwebp/web`).
- **Open VSX & VS Marketplace Badges and Canonical Links**:
  - Added direct extension download links for Open VSX (`https://open-vsx.org/extension/ebula/zapwebp-vscode`) and VS Marketplace (`https://marketplace.visualstudio.com/items?itemName=ebula.zapwebp-vscode`) in the web sitemap footer, `content/plugins/vscode.md`, `zapwebp-docs/public/content/plugins/vscode.md`, and `apps/vscode/README.md`.
- **Docs Canonical Sitemap URL Aliases (`zapwebp-docs/src/routes.ts`)**:
  - Added canonical alias mappings in `ROUTE_MAP` for `/vscode`, `/getting-started`, `/transparency`, `/clean-mode`, `/multipliers`, `/sdk`, `/vite`, `/next`, `/storage`, and `/github-action`, ensuring direct navigation without broken routes.
- **Resilient Multi-Tier VS Code Extension Architecture (`apps/vscode` v1.2.0)**:
  - Added complete multi-format conversion commands: `Zap to PNG` (`zapwebp.convertToPng`), `Zap to AVIF` (`zapwebp.convertToAvif`), `Zap to JPEG` (`zapwebp.convertToJpeg`), and `Zap to Any Format...` (`zapwebp.convertPrompt`).
  - Added dedicated `Zap Image To...` submenu in Explorer context menu, Editor context menu, and Editor tab title menu.
  - Added interactive multi-scale format prompt (`zapwebp.convertScalesPrompt`) for generating retina scale variants in WebP, PNG, or AVIF.
  - Added background flattening prompt on JPEG conversion (defaulting to `#ffffff`) to strictly prevent accidental black background artifacts on transparent inputs.
  - Added dynamic `Module._resolveFilename` native resolution hook enabling in-process `@zapwebp/core` and `sharp` execution directly from workspace and extension node_modules, bypassing subprocess overhead.
  - Packaged clean, self-contained `zapwebp-vscode-1.2.0.vsix` with verified multi-format conversion across SVG, PNG, WebP, AVIF, JPEG, GIF, and TIFF.

### Fixed

- **VS Code Extension Windows `spawn EINVAL` & Workspace CLI Discovery (`apps/vscode`)**:
  - Eliminated `Error: spawn EINVAL` on Windows by wrapping all `execFile` invocations in synchronous try-catch blocks, enforcing `{ shell: process.platform === 'win32' }`, and prioritizing direct in-process conversion via the `Module._resolveFilename` native module resolution hook.
  - Added workspace and relative path discovery for `@zapwebp/core` and `packages/cli/bin/zap.js` in `getCore()` and `findLocalCli()`, enabling instant in-process or local node CLI conversion without relying on globally installed binaries or network calls.
  - Added buffer magic byte format sniffing (`sniffInputExtension`) for temporary files during CLI fallback to ensure format-specific CLI handlers correctly identify the input format.
- **Vercel Serverless Function Rewrite Normalization (`vercel.json` & `server.js`)**:
  - Fixed `Cannot GET /server.js` 404 error when navigating to `zapwebp.vercel.app/api/v1` or `/health` by passing explicit `__zap_url` parameter in `vercel.json` rewrites and properly parsing it in `server.js` middleware before routing.
  - Added automatic 301 redirect from `/api` to `/api/v1` for consistent API discovery.
- **Core Native Engine Lazy Loading (`@zapwebp/core`)**:
  - Replaced top-level static `require('sharp')` and `require('@resvg/resvg-js')` with lazy loader functions `getSharp()` and `getResvg()` across core index, all 7 format handlers, and metadata registry.
  - Enabled `@zapwebp/core` to be imported cleanly in any Node or Electron environment without throwing `MODULE_NOT_FOUND` or ABI mismatch errors when native modules are absent.
  - Updated `detectFormat()` in core to consult format registry handlers first, ensuring dynamic format plugins are sniffed accurately.

## [2.11.1] - 2026-11-05

### Added

- **Open-Source Icon Standard Across Web Platform**:
  - Replaced legacy unicode emoji characters with clean, crisp, open-source Lucide/Feather outline SVG icons (`viewBox="0 0 24 24"`, 2px stroke width, rounded caps and joins) for Download, Preview/Inspect, Share, Delete/Trash, Grid View, List View, and Add More.
  - Added dedicated Inspect & Preview action buttons (`.btn-single-preview`, `.result-preview-btn`, `.btn-row-preview`) directly on single-file cards, grid cards, and list rows, opening the split-view comparison modal on click.
- **Dedicated Vercel Web Deployment Configuration**:
  - Created `public/vercel.json` with clean static headers and security policies specifically for `Zapwebp/web` standalone deployments.
  - Added Vercel Serverless Functions (`public/api/index.js`, `public/api/v1.js`, `public/api/health.js`) providing structured, informative JSON responses describing the client-side local-memory conversion architecture and linking to documentation, eliminating `Cannot GET /server.js` 404 errors.
- **Dedicated Batch Add More Quick Action**:
  - Added `#btn-batch-add` button directly inside the batch header bar allowing users to quickly queue additional images into active batches without resetting the workspace.

### Fixed

- **Dropzone Event Bubble & False Upload Trigger**:
  - Fixed issue where clicking the Grid View or List View toggle buttons, batch action buttons, or card controls bubbled to `#dropzone` and accidentally triggered the system file picker.
  - Enforced strict event propagation stopping (`e.stopPropagation()` and `e.preventDefault()`) across all view toggles and batch controls.
  - Added state-aware guard in the dropzone click listener ensuring the file picker only opens when the dropzone is in an idle state.
- **Dark Mode Transparency Checkerboard**:
  - Replaced stark high-contrast white-and-black chessboard pattern with a subtle, muted dark-gray geometric grid in dark mode (`#121510` / `#1d211b`), preventing eye strain on transparent SVG and PNG previews.

## [2.11.0] - 2026-11-05

### Added

- **Full Responsive & Device Optimization Architecture**:
  - Implemented 6-class responsive layout system: Mobile (`< 640px`), Closed Foldables (`280px – 340px`), Open Foldables (`670px – 730px`), Tablets (`640px – 1024px`), Laptops (`1024px – 1440px`), and Desktops (`> 1440px`).
  - Added fluid typography tokens (`--text-xs` to `--text-2xl` using `clamp()`) in `tokens.css`.
  - Enforced strict touch target standard: $\ge 44 \times 44\text{px}$ across all interactive buttons, toggles, chips, and controls on touch devices (`@media (pointer: coarse)`).
  - Enforced $16\text{px}$ font floor on inputs to prevent iOS Safari auto-zoom on mobile.
  - Implemented fluid dropzone height (`min-height: calc(100dvh - var(--header-height) - var(--footer-height) - safe-area)`) when idle, collapsing into a compact action bar upon file ingestion.
  - Added adaptive header navigation: hides secondary links on mobile/closed foldables, exposes Docs link on tablets, and surfaces full developer navigation (Docs, CLI, MCP) on laptops and desktops.
  - Upgraded settings slide-over into a full-width bottom sheet (`sheetSlideUp` animation, $90\text{dvh}$ height, rounded top) on mobile viewports (`< 640px`), transitioning to variable-width drawers on tablet ($400\text{px}$), foldable ($360\text{px}$), and desktop ($480\text{px}$).
  - Integrated dual-screen and foldable hinge avoidance using `@media (horizontal-viewport-segments: 2)` and `env(viewport-segment-...)`.
  - Added native Web Share API (`navigator.share`) integration on single converted cards for one-tap mobile sharing.
  - Added battery-aware optimization mode (`navigator.getBattery()`) disabling heavy animations and filters when battery level is $< 20\%$ and discharging.
  - Integrated Progressive Web Application (PWA) offline application shell caching via `sw.js` and updated `site.webmanifest` (`orientation: "any"`).
  - Added global desktop keyboard shortcuts `Cmd/Ctrl + ,` and `Cmd/Ctrl + K` to open the settings drawer, with `Escape` dismiss.

## [2.10.0] - 2026-11-05

### Added

- **Web App 3-Tap Layout Architecture & Landing Page Migration**:
  - Restructured the primary web application (`public/index.html`, `public/styles.css`, `public/app.js`) to strictly satisfy the 3-Tap doctrine: Tap 1 (Drop file), Tap 2 (Optional settings/quick toggles), Tap 3 (Download).
  - Migrated marketing showcase, pillars, and comparison matrix from the web application root into the official documentation portal (`zapwebp-docs.vercel.app` / `content/index.md`).
  - Added streamlined App Header with instant workspace reset via the brand logo (`#brand-reset-btn`), single accessible theme toggle (Sun/Moon), and Settings Gear button (`#settings-btn`).
  - Added lean App Footer with creator attribution (`⚡ Zapwebp · Convert correctly.`), multilingual toggle (`🌐 EN`), and documentation link.
- **Output File Size Enforcer & Multi-Mode Compression**:
  - Integrated four distinct output size modes: Auto (default quality 85, unbounded), Limit strict (iterative quality step-down until $\le \text{limit}$ KB), Target best-effort (5-step binary search to get as close to target KB as possible without exceeding), and Pass-through / Unlimited (Lossless).
  - Implemented automatic Quality Downgrade Badge (`📉 Quality reduced from X to Y to fit Z KB`) displayed on single result cards, batch rows, and grid cards.
  - Implemented Lossless & Size Limit Conflict Warning System (`#lossless-conflict-banner`) with one-click resolution actions: `[ Switch to Lossy ]` and `[ Remove Size Limit ]`.
  - Added Input Size Restriction enforcing rejection of files exceeding configurable threshold (default 50 MB) before processing.
- **Slide-Over Settings Drawer with Dual-Tab Architecture**:
  - Upgraded settings interface into a responsive right-side slide-over panel with two distinct tabs:
    - **Essentials Tab**: Target format (WebP, AVIF, PNG, JPEG), Quality slider (1–100), Output Size Limit (Auto / Custom Limit in KB), Theme (Auto, Light, Dark), and Clean Metadata stripping toggle.
    - **Advanced Tab**: Compression Target strategy (Limit strict vs Target best-effort), Input Size Restriction (MB), and Lossless Mode with override warnings.
  - Offloaded compression loops to Web Worker (`public/worker.js`) with automatic canvas fallback.

## [2.9.0] - 2026-11-05

### Added

- **Full Enterprise SEO Suite Across Web Platform**:
  - Embedded complete canonical link and multilingual `hreflang` alternates (`en`, `tl`, `x-default`).
  - Added full OpenGraph dimensions (`og:image:width="1200"`, `og:image:height="630"`, `og:image:type="image/svg+xml"`, `og:locale="en_US"`, `og:locale:alternate="tl_PH"`).
  - Integrated comprehensive Schema.org JSON-LD graph containing `WebApplication`, `Organization`, `WebSite` (with SearchAction), and `FAQPage` rich search snippets.
  - Dynamic `<meta name="theme-color">` synchronization matching light (`#f7f7f4`) and dark (`#10120f`) themes.
- **Web App Full Revamp: Single Dropzone & Auto-Detection**:
  - Auto-detection without manual mode toggling: single file uploads render high-craft focused card (`single-result-card`), while batches of 2+ files render summary header (`X files converted · In → Out (-Z%)`), ZIP export, and Grid/List view toggle.
  - Offloaded background conversion to dedicated Web Worker (`public/worker.js`) with bounded concurrency (2 threads, dropping to 1 on devices with $< 4\text{GB}$ RAM) and seamless Canvas/DOM fallback.
  - Persistent queue via IndexedDB (`zapwebp-db`), restoring converted files across tab closes and refreshes.
  - Keyboard shortcuts (`1` -> WebP, `2` -> AVIF, `3` -> PNG, `4` -> JPEG) and quick format badge toggle.
  - Minimal Settings Modal (gear icon ⚙️) for default format, quality slider (1–100), theme (Auto/Light/Dark), and clean metadata stripping.
  - Confirm Delete All modal preventing accidental loss of batch assets.

### Fixed

- **Duplicate Mode Toggle Button**:
  - Eliminated redundant duplicate `<button id="theme-toggle-btn">` from the top header navigation.
  - Enforced single accessible theme switcher toggling between Light and Dark mode with Sun/Moon SVGs.
  - Connected `tokens.css` and added complete `[data-theme="dark"]` token overrides in `styles.css` ensuring full page background and text contrast updates immediately upon toggle.

## [2.8.0] - 2026-11-05

### Added

- **Dual Mode Switch Toggles (Clean Mode & Lossless)**:
  - Implemented accessible, high-craft switch toggles (`role="switch"`, `aria-checked`, pill track and sliding thumb) for both **Clean Mode** and **Lossless** in the web converter cockpit toolbar.
  - Linked Lossless toggle with automatic quality slider lock (disabling slider and displaying `100% (Lossless)`), live client-side re-conversion, and local preference persistence (`zapwebp_lossless`).
- **Comprehensive SEO & Machine Discoverability Across Web App and Docs**:
  - Embedded complete OpenGraph (`og:title`, `og:description`, `og:url`, `og:image`, `og:type`) and Twitter Cards (`summary_large_image`) across `public/index.html` and `zapwebp-docs/index.html`.
  - Added dynamic meta tag synchronization in `zapwebp-docs/src/render.ts` updating document title, description, canonical link, and OpenGraph/Twitter tags on route transitions.
  - Enforced canonical domains `https://zapwebp.vercel.app/` for the main converter web application and `https://zapwebp-docs.vercel.app/` for the documentation platform.

### Fixed

- **Mobile Documentation Responsiveness & Viewport Clipping**:
  - Eliminated horizontal layout overflow on mobile screens ($\le 768\text{px}$ and $\le 480\text{px}$) by enforcing `overflow-x: hidden` and `max-width: 100vw` across root containers.
  - Collapsed secondary header actions on small screens and truncated language dropdown labels, preventing the header from pushing the sidebar toggle button and article headings off-canvas.
  - Fixed mobile drawer clipping by hiding closed off-canvas navigation from layout scroll calculation (`visibility: hidden; pointer-events: none;`).
  - Added auto-close behavior when mobile users select any documentation link in the navigation drawer.

### Changed

- **High-Craft Drag-and-Drop Converter Interface**:
  - Elevated `.dropzone-area` with radial surface gradient, double-bezel border tokens, refined drop circle icon, high-contrast typography, and tokenized format chips with transparency indicators (`chip-alpha`).
  - Enhanced active drag-over state (`.is-dragging`) with smooth scaling feedback (`scale(1.008)`), pulsing green accent border glow, and interactive hover feedback.

## [2.7.0] - 2026-11-04

### Added

- **Ecosystem Production Registry Publication**:
  - Published all 19 Zapwebp packages to the official npm registry (`https://www.npmjs.com/org/zapwebp`) with public access:
    - Core & Engine: `@zapwebp/core` (1.1.0), `@zapwebp/shared` (1.1.2), `@zapwebp/config` (1.0.0), `@zapwebp/ui` (1.1.0), `@zapwebp/features` (1.0.0).
    - SDK & Edge: `@zapwebp/sdk` (1.1.0/1.1.1), `@zapwebp/edge` (2.0.0), `@zapwebp/api` (1.1.0).
    - Plugins & Adapters: `@zapwebp/plugin-sdk` (1.1.0), `@zapwebp/storage` (1.1.0), `@zapwebp/crop` (1.0.0), `@zapwebp/laravel` (1.0.0).
    - CLIs & AI Protocols: `zapwebp` (1.1.0), `@zapwebp/mcp` (1.1.0), `zapwebp-lens` (1.0.0), `create-zapwebp` (1.0.1).
    - Framework Integrations: `zapwebp-vite` (1.0.0), `zapwebp-next` (1.0.0), `zapwebp-github-action` (1.0.0).
  - Built, validated, and published VS Code extension `ebula.zapwebp-vscode` (1.1.0) to Open VSX Registry (`https://open-vsx.org/extension/ebula/zapwebp-vscode`).
  - Packaged standalone VSIX bundle (`apps/vscode/zapwebp-vscode-1.1.0.vsix`) with zero SVGs in metadata, dedicated 128x128 PNG icon, and full offline conversion command integration.

## [2.6.0] - 2026-11-04

### Added

- **Documentation Platform Integration & Elimination of Redundant Duplicates**:
  - Integrated all 7 governance and community policies ([`PRIVACY.md`](PRIVACY.md), [`TERMS.md`](TERMS.md), [`SECURITY.md`](SECURITY.md), [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md), [`CONTRIBUTING-TRANSLATIONS.md`](CONTRIBUTING-TRANSLATIONS.md), [`CONTRIBUTING.md`](CONTRIBUTING.md), [`TRANSLATORS.md`](TRANSLATORS.md)) with official documentation portal routes at `https://zapwebp-docs.vercel.app/` and machine-readable agent mirrors.
  - Added dedicated documentation pages for `security.md`, `code-of-conduct.md`, `contributing.md`, and `translators.md` in `content/` and `locales/tl/docs/` conforming to strict agentic specifications.
  - Registered `/security`, `/code-of-conduct`, `/contributing`, and `/translators` routes in `zapwebp-docs/src/routes.ts`, `server.js`, `zapwebp-docs/src/i18n.ts`, and catalog files.
  - Synchronized complete documentation to `zapwebp-docs/public/content/` and purged obsolete duplicate directory `zapwebp-docs/content/` to eliminate content drift.
- **Legal, Policy, and Community Governance Formalization**:
  - Authored comprehensive Terms of Use ([`TERMS.md`](TERMS.md)) with governing law (Republic of the Philippines), AS-IS warranty disclaimers, user content responsibilities, and limitation of liability.
  - Rewrote and expanded Privacy Policy ([`PRIVACY.md`](PRIVACY.md)) detailing local in-browser and terminal execution, zero server uploads, zero telemetry, local storage keys, and Data Privacy Act compliance.
  - Formalized Security Policy ([`SECURITY.md`](SECURITY.md)) with version support matrix, coordinated disclosure protocol via `eldrexdelosreyesbula@gmail.com`, 48h/72h/7d response SLA, and architectural scope definitions (SVG XXE/XSS defense, WASM bounds, SSRF private network filters).
  - Authored Translation Guide ([`TRANSLATIONS.md`](TRANSLATIONS.md)) and Contributor Recognition Directory ([`TRANSLATORS.md`](TRANSLATORS.md)).
  - Formalized contributor and AI agent operating contracts in [`AGENTS.md`](AGENTS.md) and [`Skills.md`](Skills.md).
  - Updated [`README.md`](README.md) with tagline ("Convert correctly."), canonical documentation URLs, and policy references.

## [2.5.0] - 2026-11-04

### Added

- **Exhaustive Localization Parity & Full Tagalog Documentation (`locales/`)**:
  - Achieved 100% key parity between English (`en`) and Tagalog (`tl`) across all localization catalogs (`common.json`, `errors.json`, `cli.json`, `docs.json`), expanding from 89 to 185 validated keys with 0 missing or orphaned keys.
  - Added 31 structured error codes to `locales/en/errors.json` and `locales/tl/errors.json` with exact placeholder interpolation alignment (`{{from}}`, `{{to}}`, `{{maxBytes}}`, `{{locale}}`, `{{targetFormat}}`, `{{path}}`, `{{scale}}`, `{{message}}`).
  - Added complete CLI command and flag descriptions to `cli.json` with human-readable Tagalog translations while preserving English flag names (`--quality`, `--to`, `--background`).
  - Synchronized in-code catalogs in `@zapwebp/shared` and `zapwebp-docs/src/i18n.ts`.
  - Added 32 full Tagalog documentation pages under `locales/tl/docs/` with zero untranslated English paragraphs, strictly preserving code blocks, commands, flags, and error codes.
  - Enhanced CI validation script `scripts/validate-locales.js` and added automated test suite `test/locales-docs.test.js`.

## [2.4.0] - 2026-11-04

### Removed

- **Complete Removal of `listen` Feature**:
  - Removed `--listen` local Wi-Fi / directory watch daemon and all associated endpoints.
  - Removed `content/listen.md` and `/listen` route from documentation platform.
  - Removed `title.Listen` keys from localization catalogs (`locales/en/docs.json`, `locales/tl/docs.json`).
  - Removed `listen` command definition from `packages/cli/agent.json`.

## [2.3.0] - 2026-11-04

### Added

- **`@zapwebp/crop` Transform Plugin**:
  - Implemented pure transform crop step (`cropTransform`, `cropImage`, `calculateCropBox`) executing between decode and encode stages on in-memory `RawImage` RGBA buffers.
  - Auto-crop mode with aspect ratio evaluation (`1:1`, `16:9`, `4:5`, `3:2`, `9:16`, `21:9`) and gravity anchors (`center`, `top`, `bottom`, `left`, `right`, `face`, and custom `{ x, y }`).
  - Face detection heuristic with skin-tone clustering analysis and 500ms safety timeout fallback to `center`.
  - Manual coordinate crop supporting pixels and percentages with automatic boundary clamping and `E_CROP_EMPTY` protection.
  - Dual fit strategies: `cover` (crops excess borders) and `contain` (letterbox padding with custom background color).
  - Predefined platform crop presets (`avatar`, `thumbnail`, `banner`, `product`, `story`).
  - Composable `withZapwebp` cloud storage integration supporting `crop` preset options and `transforms` pipeline.
  - Interactive web application cropper modal (`#crop-dialog`) with aspect ratio preset buttons, draggable crop selection box, resize handles, and keyboard accessibility.
  - Scaffolding generator `create-zapwebp` updated with `transform` archetype template.
  - Agentic documentation at `/plugins/crop` (`content/plugins/crop.md` and `zapwebp-docs/content/plugins/crop.md`).

## [2.2.0] - 2026-11-04

### Added

- **`@zapwebp/ui` Universal Error & Upload UI Kit**:
  - Zero-dependency, framework-agnostic UI kit with vanilla DOM core and tree-shakable subpath exports (`/toast`, `/banner`, `/modal`, `/card`, `/dropzone`, `/button`, `/progress`, `/errors`, `/state`).
  - 4 notification primitives: `ZapToast`, `ZapBanner`, `ZapModal`, `ZapErrorCard` with built-in accessibility (WCAG 2.1 AA, keyboard focus traps, `role="alert"`, `aria-live`).
  - 3 upload components: `ZapDropzone`, `ZapUploadButton`, `ZapUploadProgress` supporting drag-and-drop, clipboard paste (`Ctrl+V`), and upload progress tracking.
  - Comprehensive `ERROR_MAP` mapping all Zapwebp error codes to human-readable titles, contextual messages, actionable fixes, component targets, and one-click self-correcting auto-retries.
  - Unified CSS custom properties token system with 4 presets (`default`, `minimal`, `glass`, `dark`) and layout customization.
  - First-class framework adapters for React/Next.js (`@zapwebp/ui/react`), Vue (`@zapwebp/ui/vue`), Svelte (`@zapwebp/ui/svelte`), Laravel Blade components (`@zapwebp/ui/blade`), and Vanilla Custom Elements (`<zap-toast>`, `<zap-banner>`, `<zap-modal>`, `<zap-error-card>`, `<zap-dropzone>`, `<zap-upload-button>`, `<zap-upload-progress>`).
  - Optional conversion state management store (`createZapStore` / `useZapStore`).
  - Agentic-ready documentation at `/ui` (`content/ui.md`).

## [2.1.0] - 2026-11-04

### Changed

- **Global Domain & Canonical URLs**:
  - Main Web App canonical URL updated to `https://zapwebp.vercel.app`.
  - Documentation canonical URL updated to `https://zapwebp-docs.vercel.app` (dedicated Vite + Marked deployment).
  - API base URL updated to `https://zapwebp.vercel.app/api`.
  - Contact email globally unified to `eldrexdelosreyesbula@gmail.com` across `SECURITY.md`, `CODE_OF_CONDUCT.md`, package manifests, web app, and documentation footers.
  - All workspace `package.json` files updated with canonical `homepage`, `bugs`, and `repository` links.

- **Extension Registry & VSIX Deployment**:
  - Shifted deployment target from VS Code Marketplace to the Open VSX Registry.
  - Publisher namespace configured to `zapwebp` with homepage `https://zapwebp.vercel.app`.
  - GitHub Actions release workflow configured with `ovsx publish`.

- **Web Application UI/UX & Functional Overhaul (`public/`)**:
  - **Automatic Batch Detection**: Eliminated manual Single/Batch toggle buttons; file input and dropzone automatically detect single versus batch workflows.
  - **Non-Destructive Ingestion Queue**: Dropping or selecting additional files appends them to the active session without overwriting or clearing previously converted files.
  - **Interactive Image Preview**: Added high-resolution modal dialog (`#preview-dialog`) supporting Converted, Original, and Side-by-Side comparison views over transparency checkerboard, showing exact pixel dimensions, file size comparison, and percentage reduction.
  - **Reactive Live Re-conversion**: Changing Target Format (WebP/AVIF/PNG/JPEG), Multipliers (1x/2x/3x), Quality, Clean Mode, or Lossless immediately re-converts all loaded items in-place without requiring re-upload.
  - **Client-Side Persistence**: Preserves user format, quality, scale, clean mode, and lossless preferences in `localStorage` (`zapwebp_settings_v2`).
  - **Lossless & Clean Mode Controls**: Added Lossless compression toggle and Clean Mode metadata stripping with full multi-scale `@1x`/`@2x`/`@3x` packaging and manifest generation.

## [2.0.0] - 2026-11-03

### Added

- **Background Preservation & Deterministic Flattening**:
  - Three background states guaranteed: transparent-to-transparent (exact alpha preserved), opaque-to-opaque (zero invented transparency), and transparent-to-opaque boundary safe flattening.
  - Fail-fast boundary enforcement with structured `E_ALPHA_NOT_REPRESENTABLE` when converting transparent assets to JPEG without an explicit background.
  - Pixel-accurate background blending via `--background <color>`, `defaultBackground`, and `background` project configuration with zero black boxes.
  - Web UI checkerboard preview with contextual JPEG background color picker and conversion transparency report.
  - Storage adapter `defaultBackground` configuration and MCP `convert_image` automated `suggestedFix: { background: "#ffffff" }`.
  - Documentation page `/docs/backgrounds` (`content/backgrounds.md`) detailing three states, CLI workflows, and storage configurations.

- **Many-to-One Conversion & Target Lock Gateway**:
  - Universal target lock configuration across Core, Storage, Edge, CLI, MCP, Web App, and Laravel (`decode(any) -> pixels -> encode(target)`).
  - Strict mode contract (`strict: true`): guarantees unconvertible or corrupt inputs fail fast with structured `E_UNSUPPORTED_FORMAT`.
  - Best-effort mode (`strict: false`): passes unconvertible inputs through unchanged without breaking ingestion pipelines.
  - CLI flags `--lock-target <format>`, `--strict`, `--no-strict`, and `--override-lock`.
  - Edge runtime package `@zapwebp/edge` with `createZapHandler` for Cloudflare Workers, Vercel Edge, and Node.js fetch runtimes.
  - Storage adapter target locking and opt-in per-upload override auditing in `@zapwebp/storage`.
  - MCP `convert_image` locked target enforcement and Web App dynamic format picker hiding.
  - Fluent builder API in Laravel bridge (`Zap::convert($path)->lockTarget('webp')->strict()->save($outPath)`).

- **Format Expansion Registry (`@zapwebp/core`)**:
  - Decoupled `FormatRegistry` with dynamic Gate 4 file sniffer and Open/Closed extensibility.
  - Actionable `E_UNKNOWN_FORMAT` hints when encountering community format signatures (TIFF, HEIC, JXL).
- **`zapwebp-lens` (`packages/lens`)**:
  - Dedicated read-only image inspection and visual comparison companion CLI (`compare`, `inspect`, `alpha`, `diff`, `report`).
  - Terminal ANSI, ephemeral browser viewer with SVG checkerboard (`--open`), and structured JSON (`--json`).
  - Strict read-only guarantee preventing writes outside system `tmpdir()`.
- **Advanced CLI DX & Green Batch Execution (`packages/cli`)**:
  - Interactive selection via `--pick` using Node.js built-in `node:readline/promises` with zero dependencies.
  - File discovery via `--list` (with `--json` automation) and programmatic file lists via `--files <path>`.
  - Bounded concurrency streaming worker pool (default 4 workers) with `setImmediate` event loop yielding.
  - Windows file locking resiliency: `writeAtomic` with 3-attempt exponential backoff on `EBUSY`/`EPERM`.
  - Standardized exit codes: `0` (success), `1` (user/file error), `2` (config error), `3` (internal error), `130` (SIGINT).
- **Web App Rich Ingestion & Zero-Telemetry (`public/app.js`)**:
  - Global clipboard `paste` event handler: direct image blobs (`Ctrl+V`), raw `<svg...>` text, and image URLs.
  - Cross-tab drag-and-drop (`text/uri-list`, `text/html`).
  - Direct in-browser CORS fetch with strict SSRF/private-subnet guards and educational fallback prompt.
- **Localization (i18n) Engine (`@zapwebp/shared`)**:
  - Zero-dependency `t(key, vars)` localization engine supporting English (`en`) and Tagalog (`tl`) with canonical fallback.
  - CLI `--lang <locale>` flag and `process.env.LANG` auto-detection.
  - Web UI footer language selector with `<html lang>` updates and `localStorage` persistence.
  - Automated CI validator script `scripts/validate-locales.js` checking key parity and XSS injection.
- **Clean Mode Extensibility (`@zapwebp/core`)**:
  - Open/Closed `MetadataRegistry` and `MetadataHandler` contract for EXIF, XMP, C2PA, PNG-tEXt, and ICC profiles.
  - Granular `--keep <handlers>` and `--strip <handlers>` flags in CLI.
  - Zero-Trust verification re-inspection pass asserting zero targeted metadata remains.
- **Scaffolding CLI & Public Plugin SDK (`@zapwebp/plugin-sdk`, `packages/create-zapwebp`)**:
  - `create-zapwebp` CLI generator supporting format plugins, storage adapters, build plugins, and custom CLI wrappers.
  - SDK safety utilities: `safeDecode()`, `createMockRawImage()`, `validateStorageWrite()`.
- **Cross-Platform Filesystem Abstraction (`packages/cli/src/fs.js`)**:
  - Cross-platform paths supporting Windows extended paths (`\\?\`), UNC paths, and Android Termux (`process.env.ANDROID_ROOT` fsync bypass).
- **First-Party Laravel Bridge (`packages/laravel`)**:
  - Composer package `zapwebp/laravel` with `Zap` facade, `SafeImage` validation rule, `ConvertUploads` middleware, and Laravel Filesystem disk support via `Illuminate\Support\Facades\Process`.
- **Community Governance & Security Scaffolding**:
  - Issue forms (`.github/ISSUE_TEMPLATE/`), PR template (`.github/PULL_REQUEST_TEMPLATE.md`), `CODE_OF_CONDUCT.md`, `SECURITY.md`, `TRANSLATORS.md`.
  - JSON schema `schemas/plugins.schema.json` and `.github/workflows/validate-plugin.yml`.

## [1.6.0] - 2026-11-03

### Added

- **Zapwebp for VS Code (`apps/vscode` — Master Plan)**:
  - Feature 1: Explorer context menu command `zapwebp.convert` ("Zap to WebP") supporting single and multi-selection across `.svg`, `.png`, `.jpg`, `.jpeg`, `.webp`, and `.avif`. Converts in-memory without modifying source files, writing sibling outputs and surfacing actionable toast notifications (`✅ logo.webp saved (2.1 KB, −75%)`).
  - Feature 2: Convert on save (`zapwebp.convertOnSave`, opt-in) debounced to 500ms for `.svg` edits with silent Output channel logging.
  - Feature 3: Multi-scale output command `zapwebp.convertScales` ("Zap to WebP (@1x, @2x, @3x)") generating `@1x`, `@2x`, and `@3x` Retina variants using configurable `zapwebp.baseWidth` (default: 512).
  - Feature 4: Hover preview provider on `.svg`, `.png`, `.jpg`, `.jpeg` rendering WebP previews with an SVG checkerboard background in native editor hover tooltips.
  - Feature 5: Native status bar counter (`⚡ Zapwebp: X files converted`) with daily automatic reset, total bytes saved metrics, and click-to-view Output channel logs.
  - Structured modular architecture in `apps/vscode/src/` (`commands/convert.js`, `commands/convert-scales.js`, `hover/provider.js`, `watcher/on-save.js`, `ui/status-bar.js`, `ui/toast.js`, `config.js`, `core.js`).
  - Fail-fast error classification: `E_UNSAFE_SVG`, `E_UNSUPPORTED_FORMAT`, `E_WRITE_FAILED`.
  - Comprehensive unit test suite with 20 tests (`apps/vscode/test/`).

## [1.5.0] - 2026-11-03

### Added

- **Extensible Storage Architecture (`@zapwebp/storage` ^1.1.0)**:
  - Exported canonical `StorageAdapter`, `WriteOptions`, `WriteResult`, and `ZapwebpStorageInstance` TypeScript interfaces alongside `withZapwebp()`.
  - Created [`docs/plugins/storage-adapters.md`](file:///C:/Users/Eldrex/.gemini/antigravity/brain/b2327880-2e62-4359-be22-660e758622b7/docs/plugins/storage-adapters.md) guide with full contract specifications and a production-grade AWS S3 / Cloudflare R2 adapter implementation.
  - Subpath entry points for lightweight consumption: `@zapwebp/storage/supabase`, `@zapwebp/storage/firebase`, and `@zapwebp/storage/neocities`.
  - Bumped `plugins.json` and `plugins/registry.json` to version `1.1.0` registering modular adapter packages under the canonical `https://github.com/Zapwebp/` organization.

### Changed

- Updated GitHub Action, Vite, and Next.js plugin descriptors in `plugins.json` to universal format conversion.

## [1.4.0] - 2026-11-02

### Added

- **First-Party Storage Adapters `@zapwebp/storage` (`packages/storage`)**:
  - Full implementation of the `Zapwebp Storage Adapters` Master Plan contract (`withZapwebp(adapter, options)`).
  - Intercept → Convert → Upload architecture: converts assets in-process with `@zapwebp/core` before files leave infrastructure.
  - Three production storage adapters sharing a single unified interface:
    - `supabaseAdapter(client)`: Wraps `@supabase/supabase-js` storage API (`upload`, `download`, `remove`, `list`, `exists`, `getPublicUrl`).
    - `firebaseAdapter(storage)` & `firebaseAdminAdapter(storage)`: Wraps modular Firebase v9+ client SDK and `firebase-admin/storage`.
    - `neocitiesAdapter({ user, password, site? })`: Uses native Node.js `fetch` and `FormData` with HTTP Basic auth, rate limit (HTTP 429) mapping to `E_RATE_LIMIT`, and auth (HTTP 401) mapping to `E_AUTH`.
  - Multiplier Retina rendering (@1x, @2x, @3x) with automatic `<img srcset>` metadata.
  - Delete cascades: `remove(bucket, path)` deterministically cascades deletion across all scaled outputs (@1x, @2x, @3x), manifests, and original assets.
  - Strict SVG security validation: halts execution on active `<script>`, `<foreignObject>`, or external URLs (`E_UNSAFE_SVG`).
  - Size constraint protection: rejects assets exceeding `maxBytes` (`E_TOO_LARGE`).
  - Conflict resolution strategies: `overwrite`, `skip`, and `error` (`E_CONFLICT`).
  - Exported through `@zapwebp/plugin-sdk/storage`.
  - Comprehensive unit and integration test suite (29 tests in `packages/storage/test/`).
  - 8-section agentic-ready package `README.md` and updated `content/plugins/storage.md`.
- **First-Party GitHub Action `zapwebp-github-action` (`packages/github-action`)**:
  - Full implementation of the `zapwebp-github-action` Master Plan contract (`action.yml`, `Dockerfile`, `entrypoint.sh`).
  - Supports three distinct workflow modes: `commit` (converts and commits back), `check` (verifies in CI and exits code 1 on diff), and `comment` (posts markdown comparison table to PRs).
  - Multiplier Retina rendering (@1x, @2x, @3x) with proportional aspect ratio math into source directories or custom `out-dir`.
  - Fail-fast security validation: halts builds loudly with actionable diagnostics if active SVG scripts (`<script>`, `<foreignObject>`, or `on*=` handlers) are detected.
  - Automatic `zapwebp.manifest.json` report generation with cryptographic SHA-256 hashes and compression savings.
  - Idempotent execution: produces zero new git modifications on repeated runs against clean outputs.
  - Exported through `@zapwebp/plugin-sdk/action`.
  - Comprehensive unit and integration test suite (10 tests in `packages/github-action/test/`).
  - 8-section agentic-ready package `README.md` and updated `content/plugins/github-action.md`.
- **First-Party Next.js Plugin `zapwebp-next` (`packages/next`)**:
  - Full implementation of the `zapwebp-next` Master Plan contract (`withZapwebp(options)(nextConfig)`).
  - Webpack hook injection (`applyWebpack`) converting discovered SVGs across `sourceDirs` during `next build` before compilation starts.
  - Generates multipliers (@1x, @2x, @3x) with proportional aspect ratio math into `outDir` (`public/icons`).
  - Seamless `next/image` integration: registers `image/webp` in `nextConfig.images.formats` when `respectNextImage: true`.
  - Injects Webpack `.svg` loader resolving SVG imports directly to WebP public URLs.
  - Automatic `zapwebp.manifest.json` report generation reporting total files, byte savings, and SHA-256 hashes.
  - Strict SVG immutability and fail-fast XSS/script validation.
  - Dual import export: `import { withZapwebp } from 'zapwebp-next'` and `import { withZapwebp } from '@zapwebp/plugin-sdk/next'`.
  - Comprehensive unit and integration test suite (13 tests in `packages/next/test/`).
  - 8-section agentic-ready package `README.md` and updated `content/plugins/next.md`.
- **First-Party Vite Plugin `zapwebp-vite` (`packages/vite`)**:
  - Full implementation of the `zapwebp-vite` Master Plan contract (`scale`, `baseWidth`, `quality`, `lossless`, `clean`, `outDir`, `emitManifest`, `emitToPublic`, `onConflict`, `include`, `exclude`).
  - In-process rasterization powered directly by workspace `@zapwebp/core` (`convertImage`, `validateSvg`).
  - Strict SVG vector immutability (source SVGs are never altered or overwritten).
  - Multiplier Retina rendering (@1x, @2x, @3x) with proportional aspect ratio math.
  - Fail-fast security validation: halts builds loudly with actionable diagnostics if active SVG scripts (`<script>`, `<foreignObject>`, or `on*=` handlers) are detected.
  - Manifest generation writing `zapwebp.manifest.json` with cryptographic SHA-256 hashes, byte savings, and conversion totals.
  - Dual import export: `import { zapwebp } from 'zapwebp-vite'` and `import { zapwebp } from '@zapwebp/plugin-sdk/vite'`.
  - Comprehensive unit and integration test suite (10 tests in `packages/vite/test/`).
  - 8-section agentic-ready package `README.md` and updated `content/plugins/vite.md`.

### Fixed

- **Web Application Converted State Visibility**: Fixed `resultsContainer.hidden = false` in `public/app.js` so converted result cards and previews render immediately upon drop.
- **Development Cache Prevention**: Configured `no-store, no-cache, must-revalidate` response headers on Express static assets in `server.js` and added cache-busting version query parameters (`?v=2.1.0`) in `public/index.html` to eliminate stale browser rendering.

## [1.3.0] - 2026-11-02

### Added

- **Platform Documentation Consolidation in `content/`**: Added comprehensive agentic-ready Markdown documentation for `api.md` (REST API), `developers.md` (developer tools), `about.md` (mission & architecture), `privacy.md` (zero-telemetry guarantees), and `terms.md` (MIT terms). Updated Kite SPA router and sidebar navigation in `zapwebp-docs/` to index all 17 platform documents.
- **Vibrant, Interactive Web Application & Landing Page**: Overhauled `public/index.html` and `public/styles.css` with a lively, responsive developer interface:
  - Sticky glassmorphic header with brand identity, live status pulse, quick docs navigation, and mode switcher (`Single` / `Batch`).
  - Interactive converter cockpit with highlighted dropzone, supported format chips, target format segmented pills (`WebP`, `AVIF`, `PNG`, `JPEG`), quality slider with live percentage display, multiplier scales (`1x`, `2x`, `3x`), and Clean Mode toggle.
  - Results grid with transparent checkerboard thumbnails, dimension/size savings metrics, single-click downloads, ZIP batch bundles via `fflate`, and responsive `<img srcset>` copy buttons.
  - Four engineering value pillar cards with SVG icons.
  - Interactive developer command center with tabbed snippets (CLI, MCP, Vite, cURL) and one-click copy buttons.
  - Feature audit comparison matrix table.
  - Rich 5-column accessible footer with system status indicator, product navigation, documentation index, and legal links.

### Changed

- **Ignored Internal Governance Docs (`docs/`)**: Added `docs/` to `.gitignore` so internal architectural decision records (ADRs), process maps, and governance documents remain local to developer machines and are strictly excluded from public repository commits.
- **Documentation Single Source of Truth**: All documentation for the entire platform is now canonically housed in `content/` and rendered via the Kite documentation SPA.

### Removed

- **Redundant Static HTML Files in `public/`**: Deleted obsolete static HTML directories (`public/api/`, `public/developers/`, `public/mcp/`, `public/about/`, `public/privacy/`, `public/terms/`, and static format redirect folders), leaving `public/` lean and clean.

## [1.2.0] - 2026-11-02

### Added

- **Format Registry in `@zapwebp/core` (`packages/core/src/formats/`)**: Implemented decoupled `FormatHandler` interface and `FormatRegistry` supporting Open/Closed format extensions without touching conversion core. Ships 7 built-in handlers (`svg`, `png`, `jpeg`, `webp`, `avif`, `gif`, `tiff`) with automated roundtrip tests.
- **Design System Package `@zapwebp/ui` (`packages/ui`)**: Implemented three-tier token architecture (`primitives.css` &rarr; `semantic.css` &rarr; component classes), fluid clamp typography (`--step--1` to `--step-5`), centralized motion tokens (`duration`, `easing`, `reducedMotion`), Tailwind CSS preset (`tailwind.preset.js`), and 12 core accessible primitives (`Button`, `IconButton`, `Input`, `Switch`, `Badge`, `Card`, `Dropzone`, `Progress`, `Dialog`, `Toast`, `Skeleton`, `Tooltip`).
- **Vertical Features Package `@zapwebp/features` (`packages/features`)**: Implemented pure conversion state machine (`ConvertState`, `ConvertEvent`, `reduce(state, event)`), Web Worker message dispatcher (`convert.worker.js`), concurrency-limiting `BatchManager`, `CleanService` for AI metadata detection and certification, and `MultiplierService` for @1x/@2x/@3x scaling.
- **Kite Documentation Engine (`zapwebp-docs/`)**: Rebuilt documentation using `@kitelet/core` and `marked` across 13 Markdown documents (9 core pages + 4 plugin guides: `vite.md`, `next.md`, `github-action.md`, `storage.md`). Features client-side markdown rendering, unified responsive sidebar, 1-click code copying, and updated `llms.txt`.
- **Centralized Defaults & Constants in `@zapwebp/shared`**: Extracted all default parameters into `packages/shared/src/defaults.js` (`DEFAULT_OPTIONS`), magic numbers and limits into `packages/shared/src/constants.js`, and code-keyed errors into `packages/shared/src/errors.js`.
- **Configuration Package `@zapwebp/config` (`packages/config`)**: Exported shared ESLint rules banning literal hex color strings in UI code (`no-restricted-syntax`), hardcoded URLs, and magic numbers, alongside downward-only dependency boundaries (`no-restricted-imports`).
- **Community Documentation & ADRs**: Created `docs/design/palette-rules.md` (6 palette guardrails), `docs/contributing/adding-a-format.md` (30-minute guide to adding format handlers), root `CONTRIBUTING.md`, and four comprehensive ADRs in `docs/adr/` (`0001-two-stage-pipeline.md`, `0002-wasm-in-worker.md`, `0003-format-registry.md`, `0004-design-tokens.md`).

### Removed

- **Static HTML Documentation**: Deleted legacy `public/docs.html` in favor of the Kite-based documentation app.

### Fixed

- **Web Service UI State Overlap**: Fixed author stylesheet specificity bug where `.converting-state` and `.results-container` had `display: flex`/`grid` in `public/styles.css`, overriding HTML5 `hidden` attribute. Added `[hidden] { display: none !important; }`, guarded empty thumbnail `src`, and fixed footer alignment.

## [1.1.2] - 2026-11-02

### Fixed

- Removed raw absolute Windows filesystem paths (`C:\Users\Eldrex\...`) from all package `README.md` headers.
- Replaced all incorrect references to `zapwebp.dev` with the canonical production URL `https://zapwebp.vercel.app/` across all code, error links, and documentation.
- Fixed root `README.md` and `public/index.html` logo references by ensuring `public/assets/zapwebp.svg` is properly linked and served as both `/assets/zapwebp.svg` and `/zapwebp.svg`.

### Changed

- Completely overhauled all package README files across the monorepo (`@zapwebp/core`, `@zapwebp/api`, `zapwebp` CLI, `@zapwebp/mcp`, `@zapwebp/sdk`, `@zapwebp/plugin-sdk`, `apps/vscode`, and root `README.md`) to be comprehensive, detailed, and informative.
- Added full REST API endpoint specifications with cURL examples and OpenAPI 3.1 documentation to `packages/api/README.md`.
- Documented all 16 CLI subcommands, 10-Gate selection chain, flags, and reversible transaction journal in `packages/cli/README.md`.
- Added complete reference tables for all 15 MCP tools, 6 prompts, and 7 resources in `packages/mcp/README.md`.
- Completed branded SVG badge assets in `public/assets/packages-readme-icons` for all workspace packages and apps.

## [1.1.1] - 2026-11-01

### Fixed

- Resolved test suite assertion failure in `packages/core/test/conversion.test.js` where the test fixture generated opaque TIFF data via default JPEG compression instead of lossless deflate compression.
- Corrected default output path resolution in `@zapwebp/mcp` (`convert_image` and `convert_svg_to_webp`) so that omitting `outputPath` writes next to the source file rather than in the project root.
- Aligned Node engine specifications to `>=22` across root `package.json`, `Dockerfile`, and GitHub Actions workflows, resolving universal engine mismatch warnings.

### Added

- Complete Agentic-Ready Documentation suite across 9 pages (`index`, `convert`, `cli`, `mcp`, `listen`, `clean`, `formats`, `safety`, `errors`) strictly adhering to the six-rule template with structured `For agents` JSON metadata blocks.
- Root `public/llms.txt` index and raw Markdown serving endpoints (`/:page.md`) with `text/markdown; charset=utf-8`.
- Automated documentation integrity test suite (`test/docs.test.js`) and LLMS generation script (`scripts/build-llms.js`).
- Automated integration test suite for `@zapwebp/mcp` (`packages/mcp/test/mcp.test.js`) and VS Code extension activation (`apps/vscode/test/extension.test.js`).
- Rule 0 Enterprise Architecture governance contracts: root `Skills.md`, `/docs/architecture/overview.md`, `/docs/decisions/` ADRs, and `/docs/processes/image-conversion.md`.
- Universal format-agnostic pipeline (`decodeToRgba`, `encodeFromRgba`, `convert`) and comprehensive TypeScript definitions (`index.d.ts`) in `@zapwebp/core`.
- 28-combination Golden Matrix test suite in `packages/core/test/conversion.test.js` validating every input (`svg`, `png`, `jpeg`, `webp`, `avif`, `tiff`, `gif`) to every output (`webp`, `png`, `jpeg`, `avif`) with alpha retention and JPEG flattening assertions.
- Format-aware MCP agent prompts: `optimize-web-assets`, `convert-with-alpha-safety`, and `icon-pipeline`.
- VS Code direct shortcut commands (`zapwebp.convertToWebp`, `zapwebp.convertToAvif`, `zapwebp.convertToPng`) and `zapwebp.multiTarget` workspace configuration.
- Dedicated format-direction SEO routes (`/svg-to-webp`, `/png-to-webp`, `/jpg-to-webp`, `/webp-to-png`, `/svg-to-png`, `/png-to-avif`, `/avif-to-webp`) in `server.js` and route-aware target auto-selection in `public/app.js`.
- Quick-copy developer affordances: 1-click CLI command generator on converted web result cards and copy buttons on documentation code blocks.
- Comprehensive package README files for root, CLI, MCP, VS Code, and Core with client configuration snippets (Claude Desktop, Cursor, Windsurf).
- Launched official `@zapwebp/sdk` (JS/TS SDK) supporting zero-config offline in-memory execution, remote edge API mode, multi-target generation, and webhook HMAC-SHA256 signature verification.
- Introduced `@zapwebp/plugin-sdk` and public plugin catalog `plugins/registry.json` supporting lifecycle hooks (`beforeConvert`, `afterConvert`) and cloud storage adapters.
- Published OpenAPI 3.1 specification at `openapi/openapi.json` and implemented `/api/v1/inspect` metadata inspection endpoint.
- Shipped `zap` CLI alias binary alongside `zapwebp` for zero-friction terminal workflows.
- Client-side in-browser image conversion with 100% local processing, zero server upload, privacy badge indicator, and automatic serverless API fallback.
- Multiplier scale generation (@1x/@2x/@3x): responsive `<img srcset>` generation, `@2x`/`@3x` filename conventions, and `manifest.json`.
- Batch and recursive folder drop with client-side ZIP bundle download using `fflate`.
- CLI flags for multipliers and archives: `--scale`, `--base-width`, `--zip`, `--srcset`.
- Clean Mode container sanitization: raw RGBA memory-only pipeline that scrubs C2PA manifests, EXIF, XMP, Photoshop IPTC, and trailing comments, with tamper-evident Clean Certificate generation (`generateCleanCertificate`).
- AI Agent Alpha Guardrails: shell command auditing (`auditConversionCommand`) to detect ImageMagick black background bugs and metadata leaks, plus technical explanation tool (`explainBlackBackground`).
- Extended `@zapwebp/mcp` with `verify_clean`, `audit_conversion`, `explain_black_background` tools, and `clean-conversion` prompt.
- Enhanced CLI with `--clean`, `--no-clean`, `--verify-clean`, `--assert-alpha`, `--report` flags and subcommands `zap audit "<cmd>"`, `zap explain-black-bg`, and `zap inspect <file>`.
- Upgraded agentic documentation for `content/clean.md` and `content/safety.md` with runnable units, error codes, and structured JSON blocks.
- Documented Enterprise Architecture contracts: `ADR-003-zap-developer-platform.md` and `developer-platform-api.md` (BPM-002).
- Full Model Context Protocol (`@zapwebp/mcp`) Server Suite:
  - 15 Tools: `convert_image` (with structured `alpha_not_representable` error and `suggestedFix: { background: "#ffffff" }`), `batch_convert` (multipliers & manifest), `optimize_assets`, `inspect_image` (with `aiProvenanceHints`), `suggest_conversion`, `verify_clean`, `verify_alpha`, `audit_conversion`, `explain_black_background`, `read_config`, `read_ignore`, `read_history`, `convert_url`, `undo_last`, and `list_transactions`.
  - 6 Prompts: `optimize-assets`, `clean-image`, `svg-to-responsive`, `fix-black-background`, `batch-convert`, and `verify-clean` with hidden system instructions prioritizing Zap tools and alpha verification.
  - 7 Read-Only Resources: `zapwebp://config`, `zapwebp://ignore`, `zapwebp://history`, `zapwebp://manifest`, `zapwebp://certificate/{sha256}`, `zapwebp://formats`, and `zapwebp://errors/{code}`.
  - Dual transport architecture: local stdio for IDE agents (Cursor, Claude Desktop, VS Code) and remote Streamable HTTP / SSE (`/mcp`) for cloud chatbots.
- Safe, Reversible, Scoped CLI Subsystems:
  - 10-gate file selection chain: `not_found`, `ignored`, `internal_artifact`, `unsupported_format`, `unsafe_svg`, `too_large`, `symlink`, `outside_root`, `changed_during_run`, `up_to_date`.
  - Reversible transaction journaling: `.zapwebp/journal/<id>.json` logs with SHA-256 pre/post checks and atomic backups in `.zapwebp/backups/<id>/`.
  - Full transaction lifecycle commands: `zap undo`, `zap redo`, `zap history`, `zap show <id>`, and `zap gc`.
  - 3-layer ignore hierarchy: built-ins, project `.zapwebpignore`, and `.zapwebp.config.json` with `zap ignored [dir]`.
  - Git-aware inputs: `--changed` (vs HEAD) and `--staged` (index only).
  - Gitignore marker block integration: `# >>> zapwebp >>> ... # <<< zapwebp <<<` with `zap init [--hook]`, `zap gitignore <show|add|remove>`, and `--commit-outputs`.
  - Config precedence engine: flags > config file > environment variables > defaults with `zap config show`.
  - System diagnostics and safety inspection: `zap doctor` and `zap explain <file>`.
  - Zero-telemetry, zero-network security guarantee documented in root `PRIVACY.md`.

### Changed

- Streamlined the web home application to strictly embody the Four Rules Design Doctrine: 48px header, idle arrow glyph dropzone, 8px state dot indicator, and single quality knob ("Drop. Convert. Done.").
- Added `targets` batch output parameter documentation to `public/openapi.json`.
- Restructured `AGENTS.md` into the 9-section Enterprise Architecture specification.

### Removed

- Removed orphaned, non-functional `#extra-format-options` UI elements and dead marketing sections from `public/index.html`.
- Removed empty and unused `sources/` directory.

### Security

- Purged hardcoded plaintext npm credentials from `.env` and established sanitized `.env.example`.
- Hardened `.vercelignore` to explicitly block `.env` and `.env.*` from serverless deployments.

## [1.1.0] - 2026-11-01

Today's version adds developer workflows and expanded image-format support around the existing Zapwebp web app. The 1.0.0 web release below remains unchanged.

### Added

- Shared `@zapwebp/core` package for the alpha-preserving SVG to WebP conversion engine.
- SVG, PNG, JPEG, WebP, AVIF, GIF, and TIFF input support; WebP, PNG, JPEG, and AVIF output.
- JPEG alpha safety that requires an explicit background color before flattening transparent images.
- Image inspection and suggestions, multi-target output options, resize/fit settings, metadata stripping, and first-frame/page handling for GIF and TIFF.
- `zapwebp` CLI with single-file, batch, glob, stdin/stdout, watch, JSON, manifest, dry-run, and CI check workflows.
- `@zapwebp/mcp` server with single conversion, batch conversion, asset optimization, preview, and project configuration tools.
- VS Code extension source with Explorer conversion actions, folder conversion, checkerboard preview, and optional convert-on-save.
- Versioned single-file and batch REST API routes, health endpoint, and OpenAPI specification.
- Developer, API, and MCP pages describing the new integration surfaces and their release status.
- pnpm workspace, Docker configuration, automated checks, and Changesets-based npm release workflow.
- Conversion and API regression coverage for transparency, SVG safety, size bounds, batch behavior, and CLI workflows.

### Changed

- Hardened SVG handling, path boundaries, upload limits, response limits, and conversion option validation across the integration surfaces.
- Updated the VS Code extension build to bundle the shared core for packaging.
- Clarified API hosting limits and that public availability and rate limits are not guaranteed.

## [1.0.0] - 2026-10-31

Initial web app release.

### Added

- SVG to WebP conversion through transparent PNG, preserving alpha transparency.
- Batch conversion for up to 20 SVG files, with output width, lossy quality, and lossless options.
- Source and result previews, checkerboard transparency backgrounds, and individual downloads.
- Browser-local IndexedDB persistence for queued SVGs and converted WebPs across refreshes, with controls to clear saved data.
- Responsive interface, animated interactions, Zapwebp mascot logo, and About, Privacy, and Terms pages.
- In-memory file processing without an upload archive, database, or job queue.
- Vercel deployment support with request and response size limits, security headers, and function duration settings.
- Live app links, canonical URLs, Open Graph URLs, and a sitemap for the deployed site.
- Privacy and About disclosures describing local browser storage and retention controls.
