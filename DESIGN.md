# BoostMyMarks & LessonLoop — Brand and Design Document

**Purpose:** everything a UI designer needs to design for BoostMyMarks and its product LessonLoop — who we are, what the product actually does, what we may and may not claim, and the design system the current interface is already built on.

**Status of this system:** the **Creative Classroom Paper-Cut** system described here is implemented and live in the codebase — `static/home.css` for the marketing site, `static/experience.css` + `static/teams.css` for the product — with all three typefaces self-hosted in `static/fonts/` (the CSP is same-origin only, so nothing may be fetched from a font CDN). This document describes what exists and flags the open items a designer should take on.

---

## 1. What we're all about

**BoostMyMarks is the company. LessonLoop is the product** — the teaching workspace that tutors and students sign into.

**The problem.** A tutoring day is usually run across a doc, a spreadsheet, a quiz site and three email threads. Learning evidence gets lost between sessions: what the student mastered, what slipped, and what to do next lives in the tutor's head or in scattered files. Students see work before it's ready; parents get messages the tutor never approved; AI tools promise certainty they can't deliver.

**The promise.** *Every lesson picks up where the last one ended.* LessonLoop closes the circle with one continuous loop:

> **Plan → Teach → Assign → Review → Revisit**

- **Plan** — reviewed curriculum objectives and the tutor's own book references combined into one draft.
- **Teach** — lesson refreshers, worked examples and live teaching support during the session, not after.
- **Assign** — online worksheets (multiple choice, free response) or print-ready PDFs.
- **Review** — grade question by question, write feedback, and decide exactly what gets published.
- **Revisit** — knowledge maps and mistake review surface what slipped, feeding the next plan.

**The non-negotiable product truth: the tutor is always the decision-maker.** Everything arrives as a draft. Nothing reaches a student, a parent or a grade without a tutor reviewing and publishing it. LessonLoop never sends messages on its own — parent updates are drafts the tutor copies or downloads. This is not just a feature; it is the brand's core emotional promise: *control*.

**Who we serve**

| Audience | What they need from the design |
| --- | --- |
| **Independent tutors** (primary) | Confidence and calm. Fast, legible, workmanlike tools. Clear control over what students see. |
| **Tutoring companies / owners** (growth path) | Seats, rosters, reassignment, billing — an owner console that feels administrative and trustworthy. |
| **Students** (secondary) | A quiet, encouraging workspace: assigned work, hints, feedback, goals. No clutter, no pressure. |
| **Platform operator** (internal) | A separate, plain admin console — deliberately un-glamorous. |

**Stage and business model.** Working MVP / launch candidate, invited release first. Individual tutor workspaces are free during public preview; teams get a 14-day trial with five tutor seats, then per-seat billing (USD/CAD), managed by the company owner.

**Coverage (say this honestly).** Math and English ship with four original starter topics per grade, Grades 1–12 — 96 built-in topics that work with no external setup. Other subjects (Science, CS, History, …) appear only when approved packs are imported. The official-curriculum catalog is partial (mainly Grade 2–3 objectives in Ontario, BC and California). Four topics per grade are **not** a full grade course.

---

## 2. Claims we can and cannot make

This constrains every screen, headline and empty state a designer creates.

**Never claim or imply:**

- ❌ Anything is sent to parents or students automatically — nothing is.
- ❌ AI output is authoritative, correct or final — it is a draft until a tutor reviews it.
- ❌ Official curriculum alignment for books, uploads or full grade coverage — alignment is partial and labelled.
- ❌ Measured learning outcomes, causation, prediction or diagnosis — insights describe **reviewed work only**.
- ❌ Complete curriculum ("everything for Grade 7") or assessment/grading authority.

**Always communicate:**

- ✅ Tutor-reviewed, tutor-published, tutor-in-control.
- ✅ Draft → review → publish, visibly, in the UI.
- ✅ Evidence grounded in work that was actually reviewed.
- ✅ Clear status language: *draft, awaiting review, published, needs work*.

**Privacy posture.** Students never self-register; tutors create student accounts with aliases. Guardian/school authorization is a documented process — UI must never suggest a checkbox replaces it.

---

## 3. Brand personality and voice

**Personality:** *calm competence.* A good co-teacher: organized, plain-spoken, quietly confident, never hypey.

Voice rules:

1. **Short sentences. Verbs.** "Grade each question. Publish when you're ready."
2. **The tutor is "you"; the product is LessonLoop; the company is BoostMyMarks.** Never "we" for product actions ("LessonLoop drafts…" not "we think…").
3. **No hype words:** no *revolutionary, magic, AI-powered, guaranteed, unlock, supercharge*.
4. **Name the loop.** Stage names (Plan / Teach / Assign / Review / Revisit) are the vocabulary of the product and the marketing.
5. **Honesty is the tone.** Where something is a draft, say draft. Where coverage is partial, say partial.

Current lines that set the tone (approved direction):

- "Every lesson picks up where the last one ended." *(homepage H1)*
- "Most tools stop at 'assign'. LessonLoop closes the circle."
- "You decide what gets published."
- "Close the loop on your next lesson." *(closing CTA)*
- "A little progress, every lesson." *(workspace sidebar sign-off)*

---

## 4. Design principles

1. **Control is visible.** Every destructive or outward-facing action shows its state and who sees it. Publishing, drafts and review status are first-class visual citizens.
2. **Evidence, not ornament.** Numbers, statuses and reviewed work are the hero content. No decorative dashboards that imply insight we don't have.
3. **Cut, not float.** Structure comes from a 2px ink outline plus a hard offset shadow (`0 4px 0 0 #111118`) — cards and buttons read as paper cut-outs stuck to the page. No soft, blurred drop shadows anywhere in the system.
4. **One action colour.** Electric iris `#2727e6` owns every filled button, active pill, link and focus ring. The five candy colours (yellow, red, pink, sky, green) exist only as the decorative paper-cut shape layer and small attention fills — never as body text or as borders.
5. **Quiet type, loud shapes.** Headlines are large but never shouty: hierarchy comes from size and tight tracking, not from piling on weight. All the playfulness lives in the shapes floating behind the content, so the copy can stay plain and legible.

---## 5. Design language — Creative Classroom Paper-Cut

### 5.1 Color

A pale-blue classroom wall with paper shapes stuck on it. The interface chrome is almost monochrome — ink text, white cards, chalk-blue canvas — and exactly **one** chromatic action colour. All the brightness lives in the decorative shape layer.

| Token | Value | Job |
| --- | --- | --- |
| Chalk canvas | `#F0F6FF` | Page background on every surface, marketing and app alike |
| Surface / paper | `#FFFFFF` | Cards, elevated panels, text on dark fills |
| Frost | `#E1EDFF` | Hairline borders, input rest fill, tab tracks, section washes |
| Paper (hover fill) | `#EEF4FD` | Hover and soft-panel fills |
| Ink / Night | `#111118` | Headings, body text, **2px card borders, sticker shadows**, dark closing band |
| **Iris (primary)** | `#2727E6` | Every filled button, active pill, link, focus ring, key stat number |
| Iris deep | `#0C00BF` | Primary hover / pressed |
| Danger | `#BA1A1A` | Danger buttons, alert rules, disclosure markers |
| Muted | `#454556` | Secondary text, labels, captions |
| Faint / outline | `#767588` | Tertiary text, ghost-button borders, table rules |
| Outline variant | `#C6C4D9` | Dashed empty states, quiet dividers |
| Candy yellow | `#FFDA00` | Decorative shapes, highlight fills |
| Marker red | `#FF4141` | Decorative shapes |
| Bubblegum | `#FFBAC4` | Decorative shapes |
| Powder sky | `#91D8EC` | Decorative shapes |
| Jelly green | `#16AB59` | Decorative shapes, live / verified dot |
| Error container | `#FFDAD6` | Soft alert fill, "needs work" knowledge-map node |

Contrast (all pass WCAG AA, most pass AAA): ink on chalk ≈ 17:1 · iris on white ≈ 8.3:1 · white on iris ≈ 8.3:1 · muted on white ≈ 9.5:1 · white on danger ≈ 6.5:1 · ink on candy yellow ≈ 13.7:1.

**Color jobs — the rule of thumb:**
- **Iris** = do this (every action, active state, link, focus).
- **Ink** = read this, and the edge that tells you a card is on top of the page.
- **Candy** = decoration and tiny attention fills only — never text, never borders.
- **Danger red** = you are about to destroy or block something.
- **Ink `#111118` bands** = brand moments only (dashboard welcome banner, closing CTA, featured tier). Max one per screen.

### 5.2 Typography

**Three families, self-hosted in `static/fonts/` and linked with `/fonts.css` on every page.** The CSP is same-origin only, so nothing may be fetched from a font CDN — any new face must be dropped into `static/fonts/`, declared in `static/fonts.css` and registered in the `files` route table in `app.py`.

| Family | Role | Weights shipped |
| --- | --- | --- |
| **Space Grotesk** | Display — headings, buttons, tabs, nav labels, big numbers | 400–700 (variable, latin + latin-ext) |
| **Work Sans** | Body — paragraphs, descriptions, list and table copy | 400–600 (variable, latin + latin-ext) |
| **Space Mono** | Meta — eyebrows, badges, timestamps, tickers, code-ish micro-copy | 400 and 700 |

Rules: Space Mono never sets a paragraph. Long-form copy inside a button-shaped tile (quick actions, student chips) stays on Work Sans so the display face is never asked to carry running text. Sentence case everywhere (no ALL-CAPS headlines; tiny uppercase only for structural eyebrows like "TUTOR WORKSPACE"); left-aligned; measure ≤ 66ch for body copy, ≤ 44ch for ledes.

| Role | Family | Size | Weight | Tracking |
| --- | --- | --- | --- | --- |
| Marketing H1 | Grotesk | `clamp(42px, 6.4vw, 84px)` / lh 1.05 | 700 | −0.025em |
| Section H2 (marketing) | Grotesk | `clamp(30px, 3.6vw, 46px)` | 700 | −0.02em |
| App page title | Grotesk | `clamp(32px, 3.3vw, 48px)` | 700 | −0.02em |
| Banner H2 (on ink / iris) | Grotesk | `clamp(36px, 4vw, 56px)` | 700 | −0.02em |
| Card title | Grotesk | 22px / lh 1.25 | 600 | −0.01em |
| Sub-heading / H3 | Grotesk | 18px | 600 | 0 |
| Lede (marketing sub) | Work Sans | 18–20px, muted | 400 | 0 |
| Body | Work Sans | 16px / 1.6 (app 15–16) | 400 | 0 |
| Button / tab / nav label | Grotesk | 13–19px | 600 | −0.005em |
| Field label | Grotesk | 14px | 600 | 0 |
| Eyebrow / badge / meta | Mono | 11.5–13px uppercase | 400 | +0.06em |
| Stat / fact number | Grotesk | 34–46px | 700 | −0.02em |

### 5.3 Spacing, radius, elevation

- **Spacing:** 4px base unit, 8px rhythm (8/16/24/32/40/48/64). Card padding 32 (24 on mobile). Marketing section padding 110 desktop / 72 mobile. Grid gaps 16–24.
- **Radius:** pill `9999px` for buttons, tabs, chips, badges **and inputs** · cards `24px` · hero / dark bands `28–32px` · inner tiles `16px` · **decorative shapes `0`** — paper-cut forms are never rounded.
- **Elevation — hard offset stickers only, never a blur:**
  - Card, stat tile, sign-in card: `border: 2px solid #111118` **plus** `box-shadow: 0 4px 0 0 #111118`.
  - Primary button: `0 4px 0 0 #111118` → hover `0 6px 0 0 #111118` with `translateY(-2px)` → active `0 1px 0 0 #111118`.
  - Dark secondary button: `0 4px 0 0 #2727E6` (the iris shows up in the shadow).
  - Active nav pill: `0 2px 0 0 #111118`.
  - Rows *inside* a card: no shadow — a `1px #E1EDFF` hairline separates them.
- **Borders:** 2px ink is the signature on elevated cards; inside cards use the frost hairline. A soft, blurred shadow (blur > 4px) is a bug.

### 5.4 Components

| Component | Spec |
| --- | --- |
| **Primary button** | Iris `#2727E6`, white Grotesk 600, pill, min-height 48–52, `0 4px 0 0 #111118`, trailing `→` glyph. Hover `#0C00BF` + lift, active presses into the page. Full-width on forms. |
| **Dark secondary button** | Ink `#111118` fill, white text, same pill and arrow, shadow `0 4px 0 0 #2727E6` (marketing `.btn-line`). |
| **Ghost button** | No fill, iris text, Grotesk 600 (app `.quiet` = transparent + `1px #767588`; marketing `.btn-ghost` = underline on hover). |
| **Danger button** | `#BA1A1A` fill, white text, pill; hover `#8C0007`. Destructive actions only — always behind a confirm checkbox. |
| **Card / stat tile** | White, radius 24, **2px ink border, `0 4px 0 0 #111118`**, padding 32 (24 mobile). Nested rows use a frost hairline, never a card-in-card box. |
| **Eyebrow chip** | Frost pill, Mono 11.5px uppercase, preceded by a 7px marker-red / iris dot. |
| **Section tabs** | Frost `#E1EDFF` pill track (padding 6). Tab = pill, muted, Grotesk 600; active = iris fill, white text. Horizontally scrollable on mobile. |
| **Sidebar nav item** | Pill radius, Grotesk 600 14px; idle = transparent with muted text; hover = frost fill; active = **iris fill, white text, `0 2px 0 0 #111118`**. |
| **Input** | Frost `#E1EDFF` fill, transparent border, pill radius, min-height 48. Focus = iris border + `0 0 0 2px rgba(39,39,230,.35)`. Sign-in inputs use the same treatment at 50px. |
| **Notice / callout** | Frost fill, radius 16, **3px danger-red left rule**, ink text. |
| **Badge / tag** | Frost pill, Mono 11px uppercase. Urgent tags invert to danger fill with white text. |
| **Toast (`#status`)** | Iris fill, white text, fixed bottom-center, pill, `0 4px 0 0 #111118`. |
| **Ink band (dark section)** | `#111118` block, radius 28, white Grotesk 700 headline, `rgba(255,255,255,.78)` body, iris or white ghost CTA. One per screen. |
| **Empty state** | Dashed `1px #C6C4D9` outline, muted text, one sentence + one action. |
| **Avatar / monogram** | White fill, iris initial, Grotesk 600, 40px circle with `1px` ink ring (marketing mark uses a 32–48px iris disc). |
| **Disclosure marker** | Danger-red `summary::marker` plus +/− affordances. |
| **Decorative shape layer** | Absolute pentagons, triangles, semicircles, stars and circles, 150–400px, candy fills, **radius 0, no shadow**, rotated ±15°, always clipped by a viewport edge. 6–7 on the hero, 3–5 on any full-bleed section, 0 inside dense app screens. |

### 5.5 Motion

- Transitions 120–200ms, ease, on background/color/transform only.
- Hover lifts are tiny and mechanical: `translateY(-2px)` buttons (the sticker shadow grows to 6px), `-2px` cards. Active states press **down** into the shadow.
- One looping animation exists: the **"live session" green dot pulse** (`#16AB59`). Pulsing means *something is live* — never use it decoratively.
- `prefers-reduced-motion: reduce` disables all animation and transforms (already implemented — keep it).

### 5.6 Accessibility (launch requirement)

- WCAG 2.1 AA minimum for all text and controls; ink on chalk ≈ 17:1 and iris on white ≈ 8.3:1 give generous headroom.
- Focus visible everywhere: **3px iris outline, offset 3–4px**. Never remove.
- 2px ink card borders double as a non-colour structure cue; still never encode status in colour alone — "needs work" always pairs with text or an icon.
- Skip links, landmarks (`header/main/nav/footer`), labelled forms, `aria-live` status regions — all present; preserve them in new designs.
- Touch targets ≥ 44–48px.
- Keyboard-only and screen-reader passes on phone/tablet are required staging checks before any release — designs must specify focus order for custom widgets (tabs, menus).

---

## 6. Surface-by-surface guide

### 6.1 Marketing homepage — `/` (BoostMyMarks)
Structure: sticky translucent header (mark + wordmark + nav + "Team plans" + "Sign in") → hero (H1, lede, two CTAs, fact chips, product window mock) → fact band → the 5-step loop → tabbed demo tour (3 screens in soft frames) → 6 feature cards → teams band → testimonials → pricing (3 tiers, featured tier on Night) → FAQ (accordion) → closing CTA on Night → footer.

Design notes: this is the one page allowed to be big and expressive — it carries the shape layer (7 shapes behind the hero, 3–5 behind each full-bleed band), an ink ticker across the top, and the largest type in the product. Product visuals live inside **white cards with 2px ink edges**. The BoostMyMarks mark here is currently an **SVG placeholder** (rounded iris disc, chevron) — a real BoostMyMarks logo is an open deliverable.

### 6.2 Sign-in — `/app` (LessonLoop entry)
Left-aligned card layout: back link "← BoostMyMarks", eyebrow chip, big Grotesk 700 headline, muted lede, white card (2px ink edge, sticker shadow) with form, then collapsible sections (create workspace, email verification/reset), demo switcher, footer links. Inputs are frost pills; the submit is a full-width iris pill with a `→`. Powder-sky and candy-yellow paper-cut shapes float behind the card, clipped by the viewport.

### 6.3 Tutor/student workspace (the app)
Persistent shell: white header with a frost hairline (logo + tagline + Sign out) → two-column workspace: **left sidebar** (eyebrow, avatar+name, pill nav with an **iris active pill** and ink sticker shadow, mono pull-quote at the bottom) and **page column** (eyebrow + badge row, optional pill tab track, page title, content).

Page anatomy: cards on the chalk canvas — white, 2px ink, `0 4px 0 0 #111118`; forms inside cards with `form-grid`; dense lists as hairline-separated rows *inside* white cards; the dashboard opens with the **iris welcome banner** (2px ink edge, big white Grotesk headline, white pill CTA, rhythm list) followed by white stat cards and the quick-action list. The shape layer stays off the dense working screens — it belongs to marketing and to the sign-in moment.

### 6.4 Company console — `/teams` (marketing) and `/organisation` (app)
`/teams` is a marketing-style page that must inherit the homepage language: white hero card with a 2px ink edge, Grotesk 700 headline, iris pill CTA with arrow, hairline-separated feature rows, ink-bordered pricing card. `/organisation` is an admin workspace: pill tab track, roster cards, seat/invitation states, iris toasts.

### 6.5 Admin console — `/admin`
Plain, dense, same tokens. No hero moments, no motion. Deliberately boring.

### 6.6 Policy pages, PDFs, emails
`/privacy`, `/service-information`, `/help` inherit the app shell. **Worksheet PDFs and any future transactional email are not yet on this system** — they should be restyled to the same palette (iris actions, ink rules, Grotesk headings, candy accents) as a follow-up.

---

## 7. Imagery, icons and assets

- **Logo:** the LessonLoop mark (open book + infinity loop) stays teal-and-crimson artwork — do not recolour it to match the UI, and do not put it on tinted backgrounds without the clear-space rule; keep it ≥ 24px high. The product UI does **not** take its palette from the logo any more: iris, ink and the candy accents are the system. BoostMyMarks' own logo does not exist yet — deliverable.
- **Product visuals:** real screenshots, framed in soft tint frames with white UI inside. No isometric mockups, no gradient blobs, no stock photos of smiling classrooms.
- **Icons:** 1.7px stroke, rounded caps, iris or ink, 24px grid. Icons illustrate; they never replace status text.
- **No external requests are allowed** (CSP: `default-src 'self'`). Fonts are already self-hosted (`static/fonts/` + `/fonts.css`); any illustration, icon set or screenshot must be committed to the repo as well.
- **Decorative shapes** are pure CSS (`clip-path` polygons and plain divs) written inline in `home.html` — no image assets, no SVG library.

---

## 8. Known gaps / open items for the designer

1. **Testimonials on the homepage are placeholders** (written by us). Replace with real quotes or drop the section before public launch.
2. **Pricing numbers are not published** — tiers currently say "Free during public preview" and "Per tutor seat". Design the final tier presentation once real prices exist.
3. **The demo tour uses hand-built mock UI**, not real product screens. Deliver real screenshots (lesson studio, review queue, knowledge map) at the same crops.
4. **No final BoostMyMarks logo.** The homepage mark is a placeholder SVG.
5. **The shape layer is hand-written markup.** Seven shapes in the hero, three to five per band, all inline `clip-path` in `home.html`. Extract a small reusable pattern (or a build-time partial) before more sections are added.
6. **Check density on the heaviest app screens** (timetable, knowledge map, book tables). They inherit the same 2px ink card edge as everything else; if a screen feels too heavy, define a hairline-only variant — but keep the sticker shadow off entirely rather than softening the border.
7. **PDF worksheets / parent-update drafts / future emails** need this system applied.
8. Refresh layer `static/refresh.css` is legacy and fully overridden by `static/experience.css` — a candidate for cleanup so the system lives in one place.

---

## 9. File map (for working with the code)

| Surface | Files |
| --- | --- |
| Design tokens & marketing site | `static/home.html`, `static/home.css` |
| Sign-in + entire product UI | `static/experience.css` (system of record) applied via the bundle `assets/workspace.css` = `workspace.css` → `refresh.css` (legacy) → `experience.css` |
| Company pages | `static/teams.css` |
| Typefaces | `static/fonts.css` (`@font-face`, url `/fonts/…`) + `static/fonts/*.woff2` — route entries live in the `files` table in `app.py` |
| Shell pages | `static/index.html` (workspace), `static/admin.html`, `static/teams.html`, `static/organisation.html`, `static/join.html`, `static/home.html` — each links `/fonts.css` first |
| Server routes | `app.py` (`files` route table: `/` → homepage, `/app` + `/login` → workspace) |

All palette/type/radius values above are CSS custom properties in the `:root` block of `home.css` (marketing) and `experience.css` (product) — `--iris`, `--ink`, `--canvas`, `--frost`, `--display`, `--mono`, `--sticker`. Changing a token re-themes its whole surface; `refresh.css` and `workspace.css` no longer carry hard-coded colour.
