---
name: church-preview-site
description: Build a Holden Creative concept preview website for a prospect church or business from their current site, plus a labeled kit of their images, logos, fonts and copy for Google Drive.
---

# Holden Creative preview site

Patrick Holden (Holden Creative) builds unofficial "concept preview" redesigns of a prospect's website to pitch them. Reference build: Baptist Temple, Connersville (live at https://baptist-temple-website.netlify.app/). Its source is in `reference/baptist-temple/` in this repo: `build.py`, `styles.css`, `site.js`, `netlify.toml`, `robots.txt`, `README.md`. Start every new preview from it, then replace the content, colors and images.

## Standing permissions (never ask about these)
- Using any image, logo or text from the prospect's own website in the preview and in the asset kit. Never ask per image.
- Choosing pages, sections, layout, copy edits and design direction.

## Never do
- Send any email or message, post anything, or spend money.
- Create repos, deploy, or touch any existing website. (In the automated pipeline, separate guarded steps publish the result; you only produce files in `out/`.)
- Invent staff, bios, service times, addresses, events, testimonials, beliefs or ministries. Use only what the prospect's site or official pages say.
- Scrape Facebook.

## Content rules
- When sources disagree (spellings, grade ranges, times), pick the most likely one and list every discrepancy in `report.json` and in the site's `README.md` so Patrick can confirm with the prospect.
- Light copy-editing is fine (tighten, fix grammar, make it warmer); changing facts is not.

## Preview safeguards
- Thin banner on every page: "Concept preview prepared by Holden Creative. Not the official [Name] website." linking to https://holdencreative.co.
- `netlify.toml` sends `X-Robots-Tag: noindex, nofollow` for `/*`; `robots.txt` disallows everything.
- Forms are preview-only (no real submissions).
- Add redirects from the prospect's old URL paths to the new pages where they differ.

## Design direction (Patrick's notes)
- It must NOT look like a re-skin of their current site. Make it clearly better: modern, interesting, engaging, with flair. Don't recreate their site; don't copy nuvochurch.org's colors either.
- Use the prospect's brand colors and logo, refined.
- Nav: centered glass pill nav (like nuvochurch.org) that, on scroll, folds down into just the church's round logo mark. When folded, show ONLY the circle logo: no oval/pill, background, border, blur or shadow behind it. Hover/focus/tap expands it again. (See `.nav.collapsed` in the reference CSS.)
- **Never clip letters in headings.** Any heading line inside an `overflow:hidden` wrapper (e.g. the hero's rise-in `.line` spans) needs bottom padding of at least `.24em` (offset with a matching negative margin) so descenders on g, y, p, q, j show in full. The same goes for **every big word**: the oversized church name in the footer, big section words and display headings. Check the hero and the footer on desktop and phone screenshots for cut-off letters before finishing; `scripts/check_site.py` flags "letters may be cut off". (Patrick's rule, Nov 29; footer and big words added Dec 1.)
- Nav text is **bold**: menu links, dropdown buttons and dropdown items at font-weight 700 (never regular or light), on desktop and in the phone menu. (Patrick's rule, Nov 29.)
- Favicon and apple-touch-icon: the round logo mark. Cut a clean circle from their logo (or make a clean circular monogram if they have no round mark) and generate `favicon.ico` (16/32/48), `favicon-32.png`, `apple-touch-icon.png` (180) and `img/<slug>-mark.png` (192) for the nav.
- Tasteful motion throughout: scroll reveals with staggered children, a rotating word in the hero, marquee, scroll-lit statement text, light parallax, hover lifts. Nothing gimmicky.
- Type: a wide display face (Archivo stretched), an italic serif accent (Fraunces) for `<em>` words, a clean body face (Manrope) — or a pairing that fits the brand equally well.
- Home page shape that worked: hero with rotator → marquee → Sunday timeline → dark statement → bento tiles → watch section with parallax → plan-a-visit → three-up next steps → big footer with oversized name. Businesses get an equivalent shape suited to them.
- **Faces first, in every image.** Look at every photo before using it. Prefer photos where people's faces are visible and facing the camera, especially for heroes, tiles and cards; avoid backs of heads and empty rooms when a photo with people exists. For every photo, record where the faces are and set `object-position` so every crop (hero, tile, card, split photo, phone size) keeps the faces in frame — the reference uses a `FOCUS` map in `build.py` applied to every `<img>`. If a headline would cover a face in a full-width hero, use the photo-on-the-right hero (`page_hero(..., side=True)`). Check the screenshots for cut-off heads before finishing.
- **Use their own photos on every ministry page.** If their site lists programs with pictures (kids, students, groups…), rebuild that list with the same pictures as photo cards: photo with a time chip, name, description (see `programs()` in the reference). Never replace a photo list with a plain table.
- Value statements (Safe / Fun / Gospel-focused…): use the icon "pillars" (icon, number, title, text, divided by thin lines), not boxed cards. Plain `.card` boxes are the soft gradient style with the hover bar; never outlined white boxes with pill labels.
- Lists of ministries/groups/services: grouped, numbered editorial list (sticky group heading on the left, rows of number / name + meeting time / description, hover tint). Never grids of equal white cards with mismatched pills, never a lone card on its own row.
- **Staff pages: everyone equal.** Show the whole staff (pastors included) as one grid of equal cards: same card size, same photo size and crop, same type, in their site's order. Don't give the senior/lead pastor a bigger featured card or a separate row above the rest, even when their current site does. Group headings are fine only if their site groups the staff (e.g. Pastors / Ministry staff / Elders), and each group still uses the same equal cards. (Patrick's rule, Dec 1.)
- Phones: nothing overflows horizontally (hero rotator, big footer word). Keep the big footer word around `clamp(2.4rem,9.4vw,7.6rem)`.

## Asset kit (always, in every mode)
Everything goes in `out/assets/`. The job saves it as a downloadable zip on the dashboard card ("Download image kit") for Patrick to drop into the prospect's Drive folder ("Files for Website - <Name>"). Organize and name it so it's ready to drop in as-is.
- `Images/` — every meaningful photo/graphic used on their current site (skip tracking pixels, icons, duplicates), downloaded at the largest available size (for Squarespace add `?format=2500w`). Name each file for what it shows, kebab-case, e.g. `sunday-worship-band-on-stage.jpg`, `kids-ministry-classroom-craft.jpg`, `building-front-entrance-sign.jpg`. Look at each image (Read it) before naming. Also `_image-list.csv` with columns: file, description, source page, original URL, used in preview (page/section or "no").
- `Logos/` — every logo version found (full, mark, light/dark), named e.g. `logo-full-color.png`, `logo-mark-round.png`, plus the generated round mark and favicon set.
- `Fonts/` — fonts the current site uses and fonts the preview uses. Download font files only when the license allows (Google Fonts/OFL: get the files from github.com/google/fonts, include `OFL.txt`). For Adobe Fonts/Typekit or other commercial fonts, don't download; list them. Always write `_fonts.md`: font name, where it's used (current site / preview), license, source link.
- `Copy/` — `site-content.md` (all text collected from their site, organized by page, with page URLs) and `things-to-confirm.md` (the discrepancies list).
- `Brand/` — `brand-notes.md`: brand colors (hex) found on their site and the preview palette, plus contact info, giving/app/livestream/social links.

## Proposal page (full mode)
Patrick's pitch has two links: the preview site and a proposal page on holdencreative.co. Build the proposal from the matching template in `reference/proposals/`: `church.html` (The Ark Church) for churches, `business.html` (Dublin Family Chiropractic) for businesses.
- Replace every mention of the template's client (The Ark / Dublin, or Dublin Family Chiropractic) with the prospect — search the whole page for it. Change ONLY what is about the prospect: `<title>` and meta description; logo; name and city/state; the opening pitch line; the lede sentence describing what they do; the marquee phrases; the closing paragraph and heading; the "Prepared for" footer; alt text; and for businesses the form's `name`, `form-name` and hidden business value (use `<slug>`). Write these in their own language, from their site.
- Copy everything else exactly: prices, price badge, packages, what's included, steps, add-ons, FAQ, Patrick's bio and photo, scripts, styles. Never change a price or a promise.
- Preview link: use the literal placeholders `__PREVIEW_URL__` (e.g. in `href`) and `__PREVIEW_HOST__` (the text in the browser bar). A later step fills them in after the preview is published.
- Screenshot: point the `<picture>` at `/images/<slug>/site.webp` and `/images/<slug>/site.jpg` (1800×1125). A later step makes these from the live preview.
- Logo: if it's round, add `style="border-radius:50%"` to the cover logo `<img>`. Save it as `out/proposal/images/<slug>/logo.<svg|png>` and point the page at `/images/<slug>/logo.<ext>`.
- Point every "Download PDF" link/button at `/<slug>/Holden-Creative-<Name-With-Dashes>-Proposal.pdf` (with `download`). A later step makes that PDF from your page with `scripts/make_proposal_pdf.py` (churches).
- Add `<meta name="robots" content="noindex, nofollow">` in the `<head>`.
- Output: `out/proposal/<slug>/index.html` and `out/proposal/images/<slug>/`. Nothing else.

## Output contract (automated pipeline)
Read `job.json` (`name`, `website`, `slug`, `type`: church|business, `mode`: full|assets).
- `out/assets/` — the asset kit (both modes).
- `out/site/` — the finished static site, ready to deploy as-is (full mode only). Copy the images it uses into `out/site/img/` (resize to ≤2000px wide, keep quality) instead of hotlinking. Run `python3 build.py` from inside `out/site/` if you use the generator, and keep `build.py` in the site so future edits are easy.
- `out/proposal/` — the proposal page (full mode only; see Proposal page).
- `out/report.json` — `{"summary": "...", "pages": ["/", ...], "discrepancies": ["..."], "notes": ["..."]}`.

## Process
1. Read the prospect's whole site (every page in its nav and footer) and collect facts, times, staff, ministries, links (giving, app, YouTube/Facebook live, maps, phone, email), colors, fonts and images.
2. Build the asset kit.
3. (full mode) Build the site from the reference, following the design direction.
4. (full mode) Check it: `python3 scripts/check_site.py out/site` serves it locally and reports horizontal overflow at 390px and 1400px, console errors and broken images, and saves screenshots to `out/check/` — Read the screenshots and fix problems, then re-run until clean.
5. Write `out/report.json`.

## Pitfalls seen before
- A `padding:` shorthand on the hero grid wiped the side padding; set top/bottom only.
- Inline SVG arrows need explicit width/height or they render huge.
- Logo PNGs may contain text; crop the round mark out of the full logo instead.
- Screenshots of pages with CSS animations can look broken until animations finish; the check script handles that.
