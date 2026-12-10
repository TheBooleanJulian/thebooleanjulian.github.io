# AGENTS.md — thebooleanjulian.github.io

Repository-level overrides of the global `AGENTS.md`. Everything not listed here follows the global file.

## Layout

- `/` (`index.html`, `assets/`) is the live homepage: a Windows Vista / Aero-inspired glass design ("v3").
- `/aperturexd/` is the archived Windows XP site ("JulianOS" / "Migusoft Aperture XD", v2.1.0). It is self-contained
  and uses only relative paths. Keep it working, but treat it as frozen: fixes only, no new features.

## Design: homepage (overrides Julian Unified UI in part)

Approved by Julian on 2026-12-01 for this repository only:

- Glass panels, aurora backdrop and Adobe-style two-letter app tiles, as in the Vista mockup.
- A five-colour **category palette** on top of the Unified UI tokens, defined as `--cat-*` in `index.html`:
  media `#13c6e6`, education `#2f7bff`, creative `#9b4dff`, community `#23b45a`, tools `#ff9a1f`.
  App tiles use their category colour with a small per-app hue shift. Do not add more colours.
- Fonts stay Julian Unified UI: Chakra Petch, IBM Plex Sans, JetBrains Mono. Dark default, light mode via `data-theme`.
- No known characters or real-person imagery in the artwork; the hero uses an abstract orb.

Project tiles come only from the live GitHub API (public, non-fork, non-archived repos), categorised by a `tbj-<id>`
GitHub topic if the repo has one (`tbj-media`, `tbj-education`, `tbj-community`, `tbj-creative`, `tbj-tools`), otherwise
by keywords in `CATEGORIES`. To move a misfiled repo, add the topic on GitHub; no code change needed.

## Design: /aperturexd/ (XP look is intentional)

The archive deliberately uses a Windows XP-style look: XP.css window chrome, the Bliss-style wallpaper, Tahoma / MS
Sans Serif-style type and the XP blue/silver palette. Do not restyle it, and do not swap XP.css for another framework.

- Keep the parody branding (Migusoft, Aperture XD). Do not reintroduce Microsoft or Windows names or logos.
- `aperturexd/assets/xp.css` is vendored XP.css v0.2.6. Its three `@font-face` rules were removed because the font
  files were never shipped.

## Hosting

GitHub Pages from `main`, custom domain in `CNAME`, proxied by Cloudflare. It was never on Zeabur, so it is not part of
the Zeabur migration. Moving it to Workers would be a deployment change and needs approval.

## Branches

`feature/*` → `dev` → PR → `main` (Pages publishes `main`).
