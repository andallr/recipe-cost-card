# Recipe Cost Card

A single-file HTML tool for restaurant operators to calculate exact food costs for any menu item. No backend, no build step — just open the file.

## What It Does

- **Recipe builder** — add ingredients with name, unit, unit cost, and quantity used
- **Auto-calculations** — total batch cost, cost per portion, food cost %, gross margin
- **Suggested pricing** — menu price targets at 28%, 30%, and 32% food cost
- **Multiple recipes** — save any number of recipes, switch between them in the sidebar
- **Summary view** — quick-glance table of all recipes with cost/portion, menu price, food cost % badge
- **Import/Export** — JSON backup so recipes can be shared or transferred
- **Print-ready** — clean print layout with UI chrome hidden

## How to Run

Just open `index.html` in any browser. No server needed.

```bash
open index.html
```

Data persists in `localStorage` — nothing leaves the browser.

## Tech Stack

- Vanilla HTML + CSS + JS
- Google Fonts CDN (DM Serif Display + JetBrains Mono)
- localStorage for persistence
- Deployed on Cloudflare Pages

## Design System

| Token | Value |
|-------|-------|
| Background | `#0a0a0a` (void black) |
| Accent | `#D4B578` (gold) |
| Header font | DM Serif Display |
| Data font | JetBrains Mono |

## What to Change Next

- [ ] **Waste factor** — add a % waste field per ingredient (inflate unit qty automatically)
- [ ] **Recipe scaling** — multiply all ingredients by batch multiplier
- [ ] **Category tagging** — tag recipes (appetizer, entrée, dessert) and filter summary
- [ ] **Labor cost layer** — add labor cost per batch for fully-loaded cost/portion
- [ ] **CSV export** — export summary table as CSV for spreadsheet workflows
- [ ] **Cloud sync** — replace localStorage with Turso or Cloudflare D1 for multi-device

## Folder

`~/Documents/Ai projects/Personal/recipe-cost-card/`

## Arena

Personal → Restaurant Systems Platform
