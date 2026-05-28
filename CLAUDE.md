# CLAUDE.md — plutosjt support site

## What this project is

Static customer support website for **Quiblo** (App ID: `app.quiblo`), deployed at **plutosjt.com**.
Built to satisfy Apple App Store Connect's support URL and privacy policy URL requirements.

## Commands

```bash
python3 -m http.server 4200   # local dev server (or use the launch config)
```

No build step — pure HTML/CSS/JS. Edit and reload.

## File map

| File | Purpose |
|---|---|
| `index.html` | Main support page — hero, topic cards, FAQ accordion, contact |
| `privacy.html` | Privacy policy (COPPA + GDPR-K compliant) |
| `terms.html` | Terms of use |
| `style.css` | All shared styles |
| `.claude/launch.json` | Preview server config (python3 http.server port 4200) |

## Apple App Store Connect URLs

- **Support URL** → `https://plutosjt.com`
- **Privacy Policy URL** → `https://plutosjt.com/privacy.html`

## Branding — must match the Quiblo app

Source of truth is `/Users/jodourouschrader/Developer/quiblo/src/styles.css`.

| Token | Value | Use |
|---|---|---|
| Background | `oklch(0.16 0.04 200)` | Page background |
| Foreground | `oklch(0.98 0.02 140)` | Body text |
| `--stardust` | `oklch(0.82 0.17 50)` | Warm coral/gold — CTAs, accents |
| `--accent` | `oklch(0.80 0.18 165)` | Sea green — links, icon strokes |
| `--muted-fg` | `oklch(0.78 0.04 160)` | Secondary text |
| Panel | semi-transparent dark + `backdrop-filter: blur(12px)` + purple-tinted border | Cards |
| Radius | `0.875rem` | All rounded corners |

Fonts (Google Fonts CDN):
- **Space Grotesk** — headings (`h1`–`h4`, `.logo`, `.btn`, section labels)
- **DM Sans** — body text

## Icons

Use **Lucide** (CDN: `https://unpkg.com/lucide@latest/dist/umd/lucide.min.js`).
Call `lucide.createIcons()` after the DOM loads.

**No emojis** — use Lucide icons or plain text instead.

## Contact

Support email: **plutosjt@gmail.com**

## About Quiblo (context for support content)

- Weekly ecological jigsaw puzzle game, iOS (also web)
- Players pick a world (Coral Reefs, Ancient Forests, Frozen Tundra, Golden Savanna), solve an 8×6 jigsaw weekly
- Challenge pieces shatter into mini-puzzles that unlock ecology fact cards
- Leaderboards rank by fastest time; only best time per user per puzzle counts
- New puzzles every Monday midnight UTC
- Pricing: $4.99 one-time per world, $1.99/month unlimited
- $1 of every purchase plants a tree
- Kid-safe: no chat, no ads, parental gate on purchases/external links
- Complies with COPPA (US) and GDPR-K (UK/EU)
- Developer: Plutosjt — plutosjt@gmail.com
