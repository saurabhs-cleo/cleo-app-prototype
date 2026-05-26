# Cleo · Spend / Plan / Save / Request / Ask Cleo

Interactive HTML prototype of the Cleo app — built to share design directions with the team.

## Live preview

→ <https://cleo.vercel.app> *(update once Vercel domain is configured)*

## Run locally

It's a single static HTML file with no build step.

```bash
npx --yes http-server . -p 5173 -c-1
# then open http://localhost:5173
```

Or just open `index.html` in a browser.

## What's in here

- `index.html` — the full prototype (top-bar, bottom nav, all five tabs)
- `assets/cleo-logo.svg` — the Cleo logomark used on the hero cards
- `.claude/launch.json` — Claude Code preview config (lets the team open it inside Claude with one click)

## Tabs

- **Spend** — Overview (hero carousel, action row, Cleo Mobile promo, boosts, card status, transactions) + Debt (total debt hero with chart, refinancing tiles, balances list, FAQs)
- **Plan** — Goal card + sticky segmented control over three views (Left to spend gauge, Bills calendar, Progress dots & cashflow table)
- **Ask Cleo** — chat layout with peach gradient, suggestion pills, and a frosted dock that merges with the bottom nav
- **Save** — Savings hero with progress, save hacks list, featured challenge card, APY tiles, activity feed
- **Request** — Cash Advance hero, invite-a-friend card, eligibility accordions, advance timeline, "Need help?" Q&A, feedback row

## Design system

Colors and spacing follow the Figma design system (see `:root` in `index.html`):
- `--brand: #47201C` (primary brown)
- `--cream: #F8F6F2` (page bg)
- `--ink: #2A1A0E` / `--ink-2: #6F514E` / `--ink-3: #8A7464` (text)

Bottom-nav icons are traced from the Figma SVG paths for exact parity.
