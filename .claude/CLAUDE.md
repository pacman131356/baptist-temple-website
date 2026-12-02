# Baptist Temple — concept preview site

This repo is the Holden Creative concept preview for **Baptist Temple**. It was made for Patrick Holden
(Holden Creative Co.), a pastor who builds church websites. He is not a developer: explain things in
plain words and don't ask him technical questions you can answer from the code.

## The church
- Name: Baptist Temple
- Dashboard slug: `baptist-temple`
- Their current website: https://www.baptist-temple.com/
- Preview (this repo, live): https://baptist-temple-website.netlify.app
- Patrick's church page: https://holdencreative.co/dashboard/#church/baptist-temple
- Notes written: 2026-12-02

## Confirm with them
Things the sources disagreed on. Don't treat either version as settled; Patrick confirms with the church:

- Pastor's surname: the staff heading says "Ferriera"; his bio and the Sunday School page say "Ferreira". The preview uses Ferreira.
- Kids ages: the kids page says birth to 6th grade, its meta description says 5th. The preview uses 6th.
- Sunday School time: the Watch page says 9:00; every other page says 9:30. The preview uses 9:30.
- Staff bios are shortened.
- Photos load from the church's own Squarespace image host (images.squarespace-cdn.com); nothing has been copied into the site yet (see IMAGE-SOURCES.md).

## How the site is built
- `build.py` generates every page. **Edit `build.py`, then run `python3 build.py`** from the repo root.
  Don't hand-edit the generated `.html` files; the next build overwrites them.
- Photos live in `img/`. The `FOCUS` map in `build.py` sets where faces are for every crop.
- `netlify.toml` sends `X-Robots-Tag: noindex` for every page; `robots.txt` disallows everything.
- Patrick's full playbook is the `church-preview-site` skill in `.claude/skills/` — follow it.

## Rules (always)
- **Never invent facts** about the church (staff, service times, beliefs, events, numbers). Use only what's
  on their own site or what Patrick tells you. If something is unclear, ask Patrick or list it under
  "Confirm with them".
- **Faces first** in every image: prefer photos with people's faces, and keep faces in frame on every crop
  (desktop and phone). Check screenshots for cut-off heads.
- Keep the **preview banner and noindex** until Patrick says the site is launching.
- **Pushing to `main` republishes the preview** at https://baptist-temple-website.netlify.app in about a minute (Netlify deploys it from `main`).
  After pushing, open the preview and check the page you changed on desktop and on a phone-width screen.
- Never force-push, rewrite history or delete branches.
- **Ask Patrick first** before anything that costs money, adds a paid service, sends an email or message,
  changes GitHub/Netlify settings, or touches any other church's site or repo.
- **Reading their website:** this chat's network can reach only this church's own website (set by Patrick's HQ chat).
  If their site, or a host their photos live on, is blocked, don't work around it or change network settings yourself:
  tell Patrick the exact host names in one plain sentence and ask him to pass them to the HQ chat.
