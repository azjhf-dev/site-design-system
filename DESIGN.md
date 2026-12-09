# DESIGN.md - design system for Ash's static sites

Every new site build (surge.sh study sites, content sites, tools, portfolios) starts from this file and `tokens.css`. If a build has no design constraints it comes out generic. This file is the constraint.

Adapted from the MIT-licensed `joy-dashboards` skill by Masudur Rahman (https://github.com/masudurui/joy-dashboards-skill, commit state as read 2026-12-09). The stack-agnostic discipline is kept; the dashboard-specific layout patterns and the broken skill wrapper are dropped. Licence text: `LICENSE.joy-dashboards-skill`.

## 0. SITE CONFIG (edit per site, nothing else is hardcoded)

```yaml
accent: forest          # forest | indigo | blue | custom   (one hue, four steps)
pairing: A              # A Newsreader+Inter | B Fraunces+Inter | C Source Serif 4+Geist | D Libre Baskerville+Inter
header: title           # title | editorial | compact | topnav   (see section 6)
icons: inline-svg-stroke-1.5   # HugeIcons-style stroke icons, inlined as SVG (no npm on static sites)
arabic: false           # true adds Amiri for Arabic text, RTL blocks, see section 9
gated: false            # true for passcode/private sites: add noindex + crawler block
```

Apply as `<html data-accent="forest" data-pairing="A">` and link `tokens.css`. Mood guide for accent: forest = health, study, calm; indigo = productivity, learning; blue = commerce, analytics. Custom: pick one deep, slightly muted hue and write the four steps (900 deep flat surfaces, 600 buttons/active/chart line, 100 soft fills, 50 washes).

Fonts (all free). Default pairing A:
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,400..600&family=Newsreader:ital,opsz,wght@0,6..72,400;1,6..72,400&display=swap" rel="stylesheet">
```
B: Fraunces (weight 350-400, `"SOFT" 50`). C: Source Serif 4 + Geist. D: Libre Baskerville (40px and up only). Pick one pairing per site, never mix. Never ship default system fonts as the visible font; fallbacks are only for the load moment.

## 1. Quality bar (a page is not done until all pass)

1. **Restraint.** Neutrals + one accent hue (few lightness steps) + at most one muted warning colour as a dot or short text. More than 2 hues on screen outside photos: remove colour.
2. **One idea per page.** The top states the single most important thing. Everything below supports it.
3. **Balanced air.** Use the spacing table. Premium is consistent comfortable space, not maximum gaps.
4. **Fewer things.** Before finishing, remove at least one element (badge, divider, icon, label, section) and keep the removal if the page improves.
5. **Words with numbers.** Every number has a label, and the meaning is said in words near the top.
6. **Exact details.** Tabular figures, one radius family, text measure under 65ch, no orphan words in headlines, no truncated labels, no placeholder copy.

**Never ship (signs of AI-generated UI):** four equal gradient cards in a row; rainbow avatars or status pills; green arrow beside every number; "Welcome back!" or "Dashboard" as headline; badges on most nav items; every section in its own identically shadowed card; shadows or glows under dark/saturated cards and buttons; everything the same weight and size; bright icon in a bright circle as empty state; gradient text, glass effects, glows, emoji, decorative blobs; default system fonts; overused pairings (Poppins, Montserrat, Roboto, Open Sans, Lato, Raleway, Playfair Display).

## 2. Principles

1. One accent, used sparingly: active nav, primary button, key chart line, single hero surface. Everything else neutral.
2. Whitespace is the structure. Separate with space first, tint second, a hairline last. Most lists and charts need no card.
3. A confident top of screen: at most three key numbers, the primary clearly dominant.
4. Serif headlines, sans for everything else. The calm-serif vs precise-sans contrast is the character.
5. Soft depth on light surfaces only. Deep coloured surfaces are flat.
6. Calm motion: short, ease-out, small distances.
7. Real content: realistic names, specific numbers with decimals, plausible dates.
8. Show there is more: long rows bleed past the edge, long lists end with a quiet "View all" text action.

## 3. Typography

| Role | Font | Size | Weight | Tracking | Line height |
|---|---|---|---|---|---|
| Editorial headline | Serif | 56-64px | 400 (Fraunces 350) | -0.02em | 1.08 |
| Page title | Serif | 36-44px | 400 | -0.015em | 1.12 |
| Compact title | Serif | 28-32px | 400 | -0.01em | 1.2 |
| Section title | Serif | 28-30px | 400 | -0.01em | 1.2 |
| Drawer / empty-state title | Serif | 22-28px | 400 | -0.01em | 1.25 |
| Hero number | Sans | 64-72px | 400 | -0.04em | 1.0 |
| Secondary number | Sans | 36-44px | 400 | -0.03em | 1.05 |
| Card title / list primary | Sans | 15-16px | 500 | -0.005em | 1.4 |
| Body | Sans | 15px | 400 | 0 | 1.55 |
| Label / meta | Sans | 13px | 400 | 0 | 1.45 |
| Overline | Sans | 12px | 500 UPPERCASE | +0.08em | 1.3 |

- Serif only at 22px and up: hero headline, page/section/drawer/modal/empty-state titles. Sans for body, nav, labels, buttons, inputs, tables, chart labels, card titles and **all numbers**, including the biggest.
- Sans weights 400 and 500 only (600 for one or two tiny emphasis cases). Never 700+. Serif 400 only, never bold.
- `font-optical-sizing: auto`. All numbers `font-variant-numeric: tabular-nums`. Currency/units sit next to the number at about 45% size in `--ink-3`.
- Three text colours only: `--ink` (headlines, numbers, primary), `--ink-2` (body), `--ink-3` (labels, meta).
- Headlines max 20ch, `text-wrap: balance`; paragraphs `text-wrap: pretty`.
- One italic moment per page at most: 1-3 words of the serif italic in a headline.

## 4. Colour

Neutrals live in `tokens.css` (`--ink #15181F`, `--ink-2 #4A505C`, `--ink-3 #8A909C`, `--canvas #FFFFFF`, `--subtle #F5F6F8`, `--sidebar #F7F8FA`, `--backdrop #ECEEF2`, `--hairline rgba(16,24,40,.07)`). Never pure black or pure grey.

Accent presets (900 / 600 / 100 / 50):
- forest: #0F3D2E / #1F7A5A / #E6F2EC / #F3F8F5
- indigo: #1E1B4B / #4F46E5 / #ECECFD / #F6F6FE
- blue: #0F2A5F / #2563EB / #E8F0FE / #F4F8FF

Rules: positive changes use the accent (no separate green). `--warn #B5553A` only as a 6px dot or short text for things needing attention. Gradients stay inside the accent family. Avatars are photos or initials on `--subtle`/`--accent-100`. Status = 6px dot + neutral label; a filled tinted pill only for the single most important status. No pastel cards in other hues, no colourful icon squares.

## 5. Spacing, depth, surfaces

Use only: 4, 8, 12, 16, 20, 24, 32, 40, 48, 56, 64, 72, 80px.

| Where | Value |
|---|---|
| Page padding left/right, top | 56px / 40px (desktop); 20-24px on mobile |
| Top bar to headline | 56px editorial, 40px title headers |
| Headline block to first content | 40px editorial, 24-32px title/compact |
| Between sections | 72px |
| Section header to its content | 24px |
| Gutters between cards | 24px |
| Card padding | 32px (large hero cards 40px) |
| Card title to content | 24-32px |
| List row height | 64px |

Ratios: card padding about 1.3x the gutter, section gap about 3x the gutter, space between groups at least 2x the space inside a group. If a gap is the largest thing on screen, it is too big. No card with dead space at the bottom. Cards in a row share height and top line. At most 2 supporting sections under the hero.

Radius family: window 28, card 20, control 12, pills fully round. Light cards are white (or soft accent tint) with `--shadow-1`, no border. Inside an already-white area prefer no card: space and hairlines. Hairlines: 1px `--hairline`, for list rows and vertical splits only.

**Shadow rule (strict).** Light/white/soft-tint surfaces: soft outer shadow (`--shadow-1`, `--shadow-2` on hover). Deep/dark/solid surfaces (accent-600 or darker, anything with white text: dark cards, statement panels, primary buttons, tooltips, badges, photo cards): **no outer shadow, no coloured glow**; flat, or at most `--highlight-inset`. Test: needs white text means deep means flat. Never border plus shadow on one element.

## 6. Headers (pick one per site; do not default to editorial)

| Variation | Use when |
|---|---|
| title: serif 36-44px specific noun, optional 14px meta line | Simple tools, lists, catalogues, study pages where the content speaks for itself |
| editorial: overline, serif sentence 56-64px (max 2 lines, one italic moment), 16px paragraph on the right | The reader comes to understand a story: reviews, summaries, personal overviews |
| title + metrics: title then up to 3 numbers in a hairline row | Numbers are the point |
| compact: one row 56-64px with 28-32px serif title, status, filters, 1-2 actions | Used minute to minute |
| topnav: horizontal nav with active underline, minimal title | Few sections, content needs full width |

Editorial headlines are real sentences ("November is your strongest month yet"), titles are specific ("Nahw, lesson 7", not "Dashboard").

## 7. Components and motion

- **Lists:** on white, no card container; 64px rows, hairlines, 16px horizontal padding; right-align numbers and status; row actions on hover only; end with a quiet "View all" text action.
- **Charts:** monochrome, one 2px accent line with 16%-to-0% area fill, no or very faint gridlines, 12px `--ink-3` axis labels, at most 12 points.
- **Progress:** 4px track in `--subtle`, accent fill, round ends, percentage in `--ink-3`.
- **Status:** 6px dot + 13px label. Dot: accent good, ink-3 neutral, warn attention.
- **Tabs:** text tabs 40px apart, 15px sans; active in ink 500 with 2px accent underline.
- **Buttons:** primary accent-600 fill, white text, 44-48px, radius 12, flat; hover darkens one step. Secondary `--subtle` fill. Text action 13px 500 accent with a small arrow moving 2px on hover.
- **Icons:** one stroke set only, 1.5px stroke (1-2px max), never filled/duotone, 20px nav, 18px in buttons, 14-16px inline; colour ink-3, ink on hover, accent when active. Inline as SVG `<symbol>` with `stroke="currentColor"` on a 24x24 grid.
- **Images:** real photos only where the content is visual; every image block must read correctly if the image fails (gradient or `--subtle` behind it).
- **Motion tokens** are in `tokens.css`. Animate only transform, opacity, box-shadow, color, background-color. Hover lift 2px (4px max) with a `--shadow-2` layer faded in; deep cards: no lift, no shadow, faint white overlay 4-6%. 150-300ms, ease-out. No bounce, overshoot, parallax or loops (skeleton shimmer is the only loop). First load: sections fade and rise 8px, 300ms, 60ms stagger.
- **Every state:** hover, press, focus (2px accent ring at 35%, 2px offset), loading skeleton, empty (48px circle, 22px serif title, one sentence under 44ch, one secondary button), completed.
- **Reduced motion:** under `prefers-reduced-motion: reduce` remove movement, keep opacity/colour changes of 150ms or less, show final numbers immediately.

## 8. Content-first (answer before building, in writing, one line each)

1. What is the main job of this site/page?
2. What must the reader understand in the first 3 seconds?
3. Which components best support that job?
4. What structure fits those components?

The lead component gets the most area. Components follow content, never a template: a chart only if a trend answers a question, a table only if rows need comparing, photos only if the content is visual. Two sites for different needs must differ in at least three of: navigation form, header/hero form, lead component, where content lives (cards vs canvas vs one panel), density, reading direction. Changing only colour and copy does not count.

## 9. Additions for Ash's sites (not from the source skill)

These adapt the dashboard-derived rules to static study and content pages. They are this repo's own additions.
- **Reading pages:** body 17-18px at 1.65 line height, measure 60-65ch, serif headings, one accent for links and the active section. Notes, flashcards and quizzes sit directly on the canvas with hairlines; cards only for the thing being tested.
- **Arabic (`arabic: true`):** load Amiri (or Noto Naskh Arabic) via Google Fonts, set Arabic runs in `.ar` (RTL, line height 2, a size step above the Latin body), keep tashkeel intact, never put Arabic in the serif/sans pair. Mixed lines: wrap each Arabic run in `<span class="ar" lang="ar">`.
- **Gated/private sites (`gated: true`):** add `<meta name="robots" content="noindex,nofollow">` and a restrictive `robots.txt`; this is the existing practice on the passcode study sites.
- **Static delivery:** single HTML + `tokens.css` is enough; no build step. Test on a phone-width viewport. Fonts must actually load (check the network tab), not fall back to system fonts.
- **Playlist/media sites:** media grid or list-led page, persistent player or detail panel, accent only on the active item.

## 10. Build steps

1. Fill SITE CONFIG (section 0) and answer the four content-first questions.
2. Find the one sentence: what does the reader check, what is today's story. Choose the header.
3. Choose structure, pairing, accent; write out the four accent steps if custom.
4. Copy `tokens.css`, set `data-accent` / `data-pairing`, link the fonts.
5. Build header, lead component (most area), then 1-2 supporting sections 72px apart.
6. Fill with realistic content.
7. Add every state (section 7).
8. Run the Senior Review. Do not publish before it passes.

## 11. Senior review (15 checks)

1. **Squint test:** exactly one dominant area, then a clear second and third read?
2. **Colour count:** neutrals + one accent family + at most one warning dot?
3. **UX:** one primary focus per section, nothing that could move behind a click, readable contrast?
4. **Industry/purpose:** do energy, density and components match what the site is for?
5. **Type:** serif only for 22px+ headings, sans elsewhere, weights 400/500, tabular numbers, balanced wraps?
6. **Space:** matches the table, groups at least 2x further apart than contents, no holes, no dead card space?
7. **Icons:** one set, 1.5px stroke, consistent sizes?
8. **Content-first:** can you state the main job and the 3-second answer, and does the lead component carry it with the most area?
9. **Header:** does the variation match the job; did the last sites already use editorial?
10. **Layout:** differs from the last sites in at least three structural dimensions?
11. **Remove one thing:** tried deleting an element and kept it if the page improved?
12. **Depth:** any shadow edge too visible? Any deep surface with an outer shadow (remove it)?
13. **States:** hover, press, focus on everything clickable; skeleton and empty states; 150-300ms ease-out; reduced-motion fallback?
14. **Copy:** real names, specific numbers, correct spelling, no placeholder text, no "Dashboard" or "Welcome back"?
15. **Code:** all tokens as CSS variables, fonts actually loading, single HTML file unless asked otherwise?

## Attribution

Sections 1-8, 10 and 11 are adapted from `joy-dashboards` SKILL.md, (c) 2026 Masudur Rahman, MIT licence, https://github.com/masudurui/joy-dashboards-skill . Section 9 is original to this repo.
