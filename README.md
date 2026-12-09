# site-design-system

Design constraints for Ash's static site builds (surge.sh study sites, content sites, tools). Cures generic-looking output by giving every build a concrete design-system doc.

- `DESIGN.md` - the rules. Section 0 is the per-site config (accent hue, font pairing, header style, Arabic, gated). Section 11 is the 15-point senior review.
- `tokens.css` - CSS variables, accent/pairing presets, base styles. Per-site config is two attributes: `<html data-accent="forest" data-pairing="A">`.
- `LICENSE.joy-dashboards-skill` - MIT licence of the source the rules are adapted from.

## How a site build consumes it

1. `git clone https://github.com/azjhf-dev/site-design-system /tmp/sds` (or fetch the two files raw from `main`).
2. Read `DESIGN.md` in full before writing any HTML. Fill Section 0 for the site (accent, pairing, header, arabic, gated) and write the four content-first answers.
3. Copy `tokens.css` into the site folder, link it, set `data-accent` / `data-pairing` on `<html>`, add the Google Fonts link for the chosen pairing.
4. Build to the spacing, type and shadow rules. Run the Section 11 review before `surge`. Say in the hand-off which config values were used.
5. Per-site changes go in the site's own CSS or config, never by editing the shared files. Improvements to the system itself go in this repo.

Pinned source: joy-dashboards-skill (MIT, Masudur Rahman), read 2026-12-09. Not a dependency; nothing here is fetched at build time except this repo.
