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

## Branding — PlutosJT brand palette

| Token | Value | Use |
|---|---|---|
| `--bg` | `#F7F1E8` | Warm cream page background |
| `--fg` | `#2A2420` | Body text |
| `--primary` | `#4A5D3F` | Deep Olive — links, icon strokes |
| `--primary-hover` | `#3A4A32` | Olive Deep — hover state |
| `--accent` | `#C67B5C` | Terracotta — accent colour |
| `--accent-hover` | `#A8624A` | Terracotta Deep — hover state |
| `--stardust` | `#B5651D` | Warm Clay — CTAs, highlights, dots |
| `--stardust-hover` | `#92511A` | Clay Deep — hover state |
| `--muted-fg` | `#7A6A5E` | Secondary text |
| `--border` | `rgba(120,95,70,0.2)` | Subtle warm border |
| Panel | `rgba(255,250,243,0.85)` + `backdrop-filter: blur(12px)` + warm border | Cards |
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
