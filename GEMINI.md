# Permanent Rules & Quality Standards for Mediator Landing Pages

## 1. Header & Navigation Rigor (Zero Text Wrapping Rule)
- **Top-Left Brand Identity & Role Descriptor (Mandatory)**: The top-left `.brand` lockup must ALWAYS display two clean single-line rows: (1) `.brand-name` with the mediator's name/title, and (2) `.brand-sub` with a concise, verified role + primary practice descriptor (<= 52 chars, e.g., EN: `Employment & Wage-and-Hour Mediator`, RU: `Медиатор по трудовым спорам`), so visitors immediately know whose site it is and what disputes they mediate. Both lines must use `white-space: nowrap; overflow: hidden; text-overflow: ellipsis;`.
- **NO TEXT WRAPPING IN MENU LINKS**: Navigation links (`nav.links a`) must NEVER break text onto two lines. Always apply `white-space: nowrap !important;` to `.links`, `.links a`, and `.nav-cta`.
- **Concise Link Labels**: Use short, concise labels:
  - English: `Authority`, `Jurisdiction`, `Practice`, `Process`, `Calendar`, `Credentials`, `FAQ`, and `Book Session` / `Reserve Date`.
  - Russian: `Полномочия`, `Юрисдикция`, `Практика`, `Регламент`, `Календарь`, `Квалификация`, `FAQ`, and `Забронировать`.
- **Responsive Overflow Protection**:
  - Use `gap: clamp(12px, 1.6vw, 24px)`.
  - On screens between 900px and 1200px, secondary links must hide gracefully (`@media (max-width: 1150px) { .nav-secondary { display: none; } }`) so the menu NEVER wraps, pushes, or cramps the CTA button.
  - The CTA button must remain a clean, single-line pill button (`line-height: 1.2`, `white-space: nowrap`).
  - Always visually inspect or verify the rendered header at common laptop resolutions (1280px, 1366px, 1440px) before submitting.

## 2. Visual Identity & No-Photo Archetype Standards
- **Avoid Heavy/Faux Medieval Seals ("Гербы-монеты")**:
  - Do NOT use heavy, dark circular coins or esoteric seals that look artificial or clutter the card.
  - Instead, use clean, modern architectural credentials:
    1. Minimalist luxury monogram plaques (e.g. refined serif Roman letterpress, clean brass hairlines).
    2. Verified Judicial Panel Credentials Cards (Court Panel #, State Bar ID, Special Master statutes).
    3. Live Docket Terminal / Direct Availability Selector inside the card.

## 3. Bilingual Parity
- Every site must ship with both `index.html` (EN) and `ru.html` (RU).
- Both versions must share identical CSS, responsive behavior, and interactive functionality.
- US visitor tracker beacon (`zonus.co/api/track`) must be present in both.

## 4. Verification Before Presentation
- Always verify external deployment via `curl -sI https://zonus.co/<slug>` and `curl -sI https://zonus.co/<slug>-ru`.
- Both must return HTTP 307 -> HTTP 200.

## 5. Content Integrity (Zero Fabrication, Zero Boilerplate) — learned from the 182-page audit
Every statement on a mediator page must be one of: (a) VERIFIED about this exact person, (b) correct public law/procedure for their state, clearly written as law (not as the person's promise), or (c) absent. A block with no real content is REMOVED from the page, never filled.

- **Evidence first**: build each page only from facts traced to the seed record (directory data), the person's NADN biography, their own website, a bar/court-roster profile, or a web source that clearly refers to the SAME person (match city/state/firm/bar number; ignore namesakes). Each profile JSON must carry `audit.verified_facts` = [{fact, source}] for every specific fact shown, plus `removed_claims` and `sections_dropped`.
- **No invented quotes**: the pull-quote band under the photo is a factual third-person positioning statement built from verified facts (no quotation marks, no first person), unless a real sourced quotation exists.
- **No invented process or policies & ZERO rates/fees on pages**: stages/"how it works", principles/standards, cancellation, response times, availability, languages, office locations, "typically handles", "most frequently", case counts, conflict-check procedures — only if the mediator publishes them (own site/NADN). **NEVER publish hourly rates, daily fees, flat fees, per-party rates, retainers, or dollar fee schedules on mediator pages** (even if published on NADN or court directories) — parties discuss pricing directly upon inquiry.
- **No generic blocks**: "court vs mediation" comparisons, process steps, principles and "publications/recognition" cards are shown only when grounded in this person's materials. Otherwise the arrays are empty and the section disappears (renderer skips it; nav adapts). Never pad credentials/recognition cards with statutes, protocols or "Evid. Code" cards.
- **No hype without a source**: leading, premier, top-rated, renowned, decades of, unparalleled, AV-rated, Super Lawyers etc. require a cited source with year/body.
- **Client-facing copy only (Zero Meta-Citations)**: Every page is written directly for the mediator's prospective clients and counsel — NEVER write audit/source attributions ("per his website", "published on example.com", "according to his NADN profile", "as documented in his biography", "согласно его сайту", "опубликовано на ...", "в профиле NADN", "по данным реестра") or cite the mediator's old domain in visible copy. Sources belong strictly inside `audit.verified_facts` in the profile JSON.
- **No placeholder wording**: TBD, TODO, Lorem, "listed as", undefined/null never appear on pages.
- **Form/CTA copy is neutral**: do not promise conflict checks, scheduling terms or fees in form text unless sourced.
- **Bilingual parity**: EN and RU carry identical facts; the same sections are present/absent in both.
- **Pipeline order for new batches**: seed -> research+fact-check in ONE pass (profile written to `profiles_182_audited/`) -> render with `REQUIRE_AUDITED=1` -> `audit_182_sites.py` (includes the content lint) -> multi-viewport browser QA -> deploy. Never render or deploy un-audited profiles.
- **Persistence**: US-only visit tracking and outreach "sent" state live in Postgres via `/api/track` and `/api/outreach-state`; never store them in container files or only in localStorage.

## 6. Mandatory Pre-Generation Website Presence & Health Gate (Zero Live-Site Waste)
Before generating photos, profiles, or landing pages for any mediator batch, ALWAYS run a live HTTP/HTTPS check of every candidate's own/firm website (`audit_172_websites.py` or equivalent):
- **Check all candidate domains**: `Discovered_Website_URL`, custom email domain (excluding free webmail), and any personal/firm domain matching the mediator's name or firm found during research (ignoring directories like NADN, Justia, Martindale, court rosters, bar directories).
- **Use real HTTP/2 `curl` (`curl -sLk` / `curl -sILk`), NEVER Python `urllib` alone** — many WordPress/nginx/WAF hosts drop `urllib` connections and cause false `DEAD_OR_PARKED` classifications.
- **Strict Keep/Exclude Gate**:
  - **EXCLUDE** any mediator who already has a live, working personal or firm website (HTTP 200 with responsive `viewport` / modern CMS, or WAF-protected live site). Do NOT generate or deploy a page for them; record them in `excluded_live_sites.json`.
  - **KEEP ONLY** mediators with: (1) **no website** (free email / directory-only), (2) a **dead, parked, or broken** domain (DNS error, 404/500/503, "Coming Soon", "Index of /", PHP error), or (3) a **severely outdated** legacy site (no `viewport` meta, 2000s table layout, tiny/broken HTML).
