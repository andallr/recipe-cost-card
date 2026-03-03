# Recipe Cost Card — Build Report

**Date:** 2026-03-03  
**Builder:** Overnight subagent  
**Status:** ✅ Deployed

---

## What Was Built

A single-file HTML food cost calculator for restaurant operators.

**Features shipped:**
- Ingredient builder — name, unit, unit cost, qty used per ingredient
- Auto-calculations: total batch cost, cost per portion, food cost %, gross margin
- Suggested menu prices at 28%, 30%, 32% food cost targets
- Multiple recipe management with sidebar — create, select, duplicate, delete
- localStorage persistence — data survives browser refresh
- Quick summary view — all recipes in a table with green/amber/red food cost % badges
- JSON export (download file) + JSON import (paste and load)
- Print-ready layout — UI chrome hidden in print mode
- Demo recipe pre-loaded (Shrimp & Grits) so calcs are visible immediately
- Mobile-responsive grid layout

**Design:** Exact match to restaurant tools aesthetic — `#0a0a0a` background, `#D4B578` gold accent, DM Serif Display + JetBrains Mono from Google Fonts.

---

## Live URL

**https://recipe-cost-card.pages.dev**

(Deployment URL: https://90c3c07c.recipe-cost-card.pages.dev)

---

## GitHub Repo

**https://github.com/andallr/recipe-cost-card**

---

## YOLO Dashboard

Logged to Turso `yolo_projects` table — row ID 10.

---

## Slack

⚠️ Cross-context restriction blocked Slack messaging from the subagent.  
**Main agent needs to:** Create `#proj-recipe-cost-card`, invite U0AGUER1X1P (Randall), and post the summary there + in #planning (C0AG99KKE4T).

**Message to post:**
```
🍽️ Recipe Cost Card — overnight build shipped

Built a food cost calculator for restaurant operators. Single HTML file, zero deps, live on Cloudflare.

Features:
• Ingredient builder with unit cost + qty → batch cost, cost/portion, food cost %
• Suggested menu prices at 28% / 30% / 32% food cost targets
• Multiple recipes, localStorage persistence
• Summary table with green/amber/red food cost % badges
• JSON import/export + print-ready layout

Live: https://recipe-cost-card.pages.dev
GitHub: https://github.com/andallr/recipe-cost-card

Seeded with a Shrimp & Grits demo so calcs are visible immediately. What do you want to do with this one?
```

---

## Assumptions Made

1. **Demo recipe** — seeded Shrimp & Grits so the tool isn't blank on first load
2. **Food cost color thresholds** — ≤29% = green, 30–33% = amber, >33% = red (standard industry benchmarks)
3. **Gross margin** = menu price − cost per portion (not batch margin)
4. **No waste factor** — left for next iteration (common but adds complexity)
5. **Cloudflare project** — created fresh project `recipe-cost-card` (didn't exist yet)

---

## What to Build Next

1. **Waste/yield factor** per ingredient — e.g., 15% trim loss on proteins
2. **Recipe scaling** — enter target portions, auto-scale all quantities
3. **Labor cost layer** — add prep time + labor rate → fully-loaded cost/portion
4. **Category tagging** — tag by course (app/entrée/dessert), filter summary
5. **CSV export** — summary table to spreadsheet
6. **Cloud sync** — swap localStorage for Turso/D1 for multi-device, multi-user
7. **Costing templates** — pre-built unit cost libraries (COGS by category)

---

## Files

```
recipe-cost-card/
├── index.html      ← full app, single file, ~1,300 lines
├── README.md       ← what it does, how to run, what's next
└── BUILD_REPORT.md ← this file
```
