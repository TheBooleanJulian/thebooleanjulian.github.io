# Vista homepage rebuild and Aperture XD archive (2026-12-01)

## Decisions (Julian, 2026-12-01)

- Archive the XP site at `thebooleanjulian.dev/aperturexd` as a folder in this repo. No DNS or hosting change.
- Rebuild the homepage from the Vista-inspired mockup ("Project Suite" app tiles, About, Recent Activity, Quick Links, featured cards).
- Approve the mockup's category palette as a site-level override (recorded in `AGENTS.md`). Fonts stay Julian Unified UI.
- Project tiles come from the live GitHub API only. No hand-maintained list.

## What was built

- `aperturexd/`: the v2.1.0 site moved as-is (`git mv`), with canonical, Open Graph and title updated. Saved state carries over because the origin is unchanged.
- `index.html`: single file, no dependencies or build step. Categories are keyword-matched from repo name, description and topics.
- Mockup items deliberately left out: Blog, Gallery and Resources nav (pages don't exist yet), the notification bell, the YouTube, Drive and Calendar quick links (no public URLs known), and the character silhouette (replaced with an abstract orb).

## Open follow-ups

- Mockup tiles with no public repo yet (Scandium, Platinum, LumaMeter, StationMasta, VN Pipeline, Julian Day, MikuFanBaseSG, MC Tools, Upteach) will appear once their repos are public.
- Add GitHub topics to repos to steer categories, where keyword matching is wrong.
