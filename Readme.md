# The Iron Ledger

A 100% offline, single-file HTML daily reflection and discipline app built around classic masculinity, self-command, honor, craftsmanship, brotherhood, and practical stewardship.

Everything lives inside one self-contained file (`iron_ledger.html`) with no external CDNs, no fonts to fetch, no accounts, and no network requests.

## Features

- **First-Use Personalization:** Prompts for your name on first launch, stores it locally in your browser, displays it in the header and daily greeting, and lets you update it anytime via **Change Name**.
- **4 Switchable Themes:** Persisted locally via `localStorage`:
  - **Forge** — Charcoal, brass & slate *(default)*
  - **Helm** — Deep navy, iron & warm leather
  - **Field** — Olive drab, stone & matte black
  - **Study** — Burgundy, dark walnut & antique silver
- **Hero Call & Copy-to-Clipboard:** Displays the day's focus rotation alongside one-click **Draw Today's Call** and **Copy Entry** buttons.
- **24 Core Pillars:** Grouped into *Mind & Command*, *Honor & Brotherhood*, and *Craft & Legacy*, each with an **Upright Standard** and **Shadow Check** toggle, reflection prompt, manual selector, and searchable archive tab (`Use Today`).
- **36 Primary Wisdom & Maxims:** Curated classics spanning Stoicism (Marcus Aurelius, Seneca, Epictetus, Zeno, Musonius Rufus), Norse *Hávamál* and sagas, Bushido, Chivalry, classical philosophy, exploration, craft, and leadership—with Prev, Next, Random, and jump-to controls.
- **1,000 Unique Study Facts:** Organized across 10 categories (100 entries each) in a no-repeat study deck that tracks seen cards locally:
  1. Stoicism
  2. Norse & Honor Codes
  3. Chivalry & Bushido
  4. Craft & Trades
  5. Exploration & Grit
  6. Fatherhood & Family
  7. Brotherhood & Leadership
  8. Discipline & Strength
  9. Stewardship & Self-Reliance
  10. Wisdom & Mentorship
- **Private Ledger Log:** Write daily reflections anchored by six focus pills (*Discipline*, *Honor*, *Stillness*, *Brotherhood*, *Craft*, *Duty*), search saved entries, delete items, and back up or restore logs via **Export JSON** / **Import JSON**.
- **Evening Review:** A quiet three-question evening examen after Seneca paired with a **7-Day Study & Training Rotation** that highlights today automatically.

## Usage

1. Download or clone this repository.
2. Open `iron_ledger.html` directly in any modern desktop or mobile browser (double-click it—no local server or build step required).
3. Enter your name when prompted on first load, then choose a theme from the top-right dropdown if desired.

## Privacy & Local Storage

All data stays strictly on your device inside browser `localStorage` under these keys:

- `iron_ledger_user_name` — Display name
- `iron_ledger_theme` — Selected theme (`forge`, `helm`, `field`, or `study`)
- `iron_ledger_daily_state` — Current day's pillar, maxim, and fact selection
- `iron_ledger_facts_seen` — Array of seen fact IDs (1–1,000)
- `iron_ledger_journal_logs` — Saved Ledger Log entries

Because storage is local to each browser and device, use **Export JSON** in the **Ledger Log** tab to back up your entries or move them to another device.

## File Details

- **Single file:** `iron_ledger.html` (~1.09 MB, includes embedded base64 mountain dawn artwork and inline SVG crest)
- **Dependencies:** None (pure HTML, inline CSS, vanilla JavaScript, system serif/sans font stacks)
- **Network calls:** Zero

## License & Rights

All Rights Reserved Gothi Hjortarvé Eikvarðr 2026
