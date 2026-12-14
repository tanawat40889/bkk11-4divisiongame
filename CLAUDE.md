## Project context

- Purpose: monthly browser games for BKK11 สนทนาธรรม 4 ฝ่าย groups. One projected screen; the leader runs it from a phone. Audience: mixed ages, 10-30 people, participants do not use phones. Play time 10-20 min.
- Stack: static HTML/CSS/JS. No build, no package.json, no linter, no tests in repo. Google Fonts (Prompt). PeerJS 1.5.4 from jsDelivr for the phone remote (`new Peer()` = PeerJS default cloud signalling). Fluent Emoji 3D PNGs (MIT) bundled in `2026-12/assets/`.
- Live: GitHub Pages from repo root. Deploy = `git push origin main`. No workflow file in repo.
- Run locally: `python3 -m http.server 5188` in repo root (same command as local `.claude/launch.json`).

Layout
- `index.html`: landing page. `const GAMES = [...]` is the registry (ym, icon, title, art colour, desc, steps), sorted by `ym`. Filter rail, sort, game strip.
- `2026-09/` XO พลเมืองโลก. `2026-10/` ใครทำก็ได้ (from SDGs activity brief). `2026-11/` ทางแยก (two-episode branching story). `2026-12/` ครอบครัวมาใหม่.
- Each month folder: `index.html` = screen view; `control.html` = phone remote (PeerJS + QR), has reset-all.
- `2026-12/`: PeerJS ids prefixed `bkk11-nf-`. `assets/CREDITS.md` lists image sources. Credit line `ภาพประกอบ: Fluent Emoji © Microsoft (MIT)` stays on the last screen.
- `special-triamudom/index.html`: one-off variant of XO for the เตรียมอุดม group (teen theme). Not in GAMES.
- `icons/`: favicon, apple-touch-icon, BKK11 logo (landing header).

Conventions
- New month = new `YYYY-MM/` folder (never add to an old month), then add its entry to `GAMES` in root `index.html`.
- Thai UI, simple wording. Do not use the word คำสอน (owner removed it 10 Dec 2026).
- Activities must not be plain Q&A or reflection-only, and must not repeat (owner, 10 Dec 2026).
- Each month's game is built from that month's Reflect guide document (PDF from owner).
- Owner's "deploy" = `git push` to `main`.

Status (2026-12-14)
- HEAD `1c6c5b3` (2026-12-11): ครอบครัวมาใหม่ live. Working tree clean.
- Dec QA lives in `.agentic/20261211-0100-newfamily-polish/` (gitignored, local only): reviewer approved round 2; E2E 87 checks pass in Chromium and WebKit.
- Open issues from that run: kids share one shirt colour (emoji set limit); houses cropped at 4:3; Enter/Space no longer press a Tab-focused button on screens without "ต่อไป" (accepted); optional: let Cmd/Ctrl shortcuts through while the remote modal is open.
- Rerun E2E (local only, ~12 min) from repo root: `node .agentic/20261211-0100-newfamily-polish/e2e/run.mjs`.

External services
- GitHub Pages, jsDelivr (PeerJS), Google Fonts. Fluent Emoji is bundled, not fetched.
