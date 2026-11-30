# Permanent Rules & Quality Standards for Mediator Landing Pages

## 1. Header & Navigation Rigor (Zero Text Wrapping Rule)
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
