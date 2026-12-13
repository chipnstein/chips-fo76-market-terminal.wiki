# Terminal76.trade - Public Roadmap

Welcome to the public roadmap for **[Terminal76.trade](https://terminal76.trade)**, an unofficial, free-to-use, community-built Fallout 76 market analytics terminal, personal stash & trade tracker, and daily utility hub for **PC**, **PlayStation (PS)**, and **Xbox (XB)**.

Have an idea, bug report, or suggestion? Feel free to open an entry on [GitHub Issues](https://github.com/chipnstein/chips-fo76-market-terminal/issues)!

---

## ✅ Completed Milestones (`v1.0.0` - `v1.12.0`)

### 📈 Market Analytics (`Trading`)
- Separate **PC**, **PlayStation (PS)**, and **Xbox (XB)** 90-day live market views powered by public r/Market76 trade posts, with debounced live search (`300ms`).
- Smart unit-price normalization for bulk quantities, Leader ratios, and Market76 shorthand (`TFJ`, `FCJS`, `BTats`, `LL3`, etc.), while keeping multi-item bundles distinct.
- Clickable `fallout.wiki` links, `Completed Only`, Sell Ratio, Daily Median Price Trend charts, Recent Listings feed, and vectorized Tukey `1.5 × IQR` outlier protection.

### 🧰 Personal Stash & Trade Tracker (`My Stash`)
- **100% Local Guest Mode or Optional Discord Sync:** Use My Stash with zero sign-in (all data stays strictly local in your browser's `localStorage`, with JSON Backup/Restore anytime), or sign in with Discord to sync privately across devices in an isolated database that never touches public Trading data.
- **Multi-Account & Multi-Character Inventory:** Manage gear across **PC / PS / XB**, up to **3 Game Accounts**, and **5 Character Tabs** per account (with inline character renaming), live read-only 90-day **Median / Max** unit values, and **Potential Value Totals**.
- **My Price + Currency & 1-Click WTS Export:** Set expected asking prices (`0-40,000`) with a single-click **`Leaders` / `Caps`** toggle and generate ready-to-paste **Discord (`WTS`)** or **Reddit** trade lists (`- xxxL ea` / `- xxxc ea`) with private mule names stripped and stacks consolidated.
- **Linked Trade Tracker:** Log sales directly from Inventory to update stock and track profits automatically, export CSVs, and optionally enable **Reddit Auto-Match** for completed r/Market76 posts.
- **Fast Import Hub (PC Mod Exports & Screenshot OCR Beta):**
  - **PC Inventory Export Import:** Auto-detecting `JSON`, `CSV`, and `INI` importer for PC inventory extraction mods such as *Invent-O-Matic-Stash (Unofficial)* (Merge or Sync modes, 1★-4★ detection, custom-name resolver).
  - **Console & PC Screenshot OCR (Beta):** Lightweight Tesseract + RapidFuzz scanner supporting single captures, multi-column collages, dual-panel 16:9 captures, 1★ legendary prefix stripping, per-image crop previews, and a photo-friendly default for console TV pictures. Uploaded images are processed strictly in memory and never stored.
- **Expanded `10,600+` Item Catalog:** Combines curated tradeable items from `fallout.wiki` (`CC BY-SA 3.0`) with automated supplemental extracts from **FWDekker/fo76-dumps** so newly added mods, masks, armor limbs, and plans resolve cleanly.

### 🧭 Fallout 76 Daily Utilities, Themes & Onboarding
- **Global Utility Bar:** Live weekly **Nuke Codes** (`Alpha`, `Bravo`, `Charlie`), live **Minerva** location/countdown, active **Community Events** strip, and conditional **Server Maintenance / Outage** banners across every page.
- **Minerva Tracker (`Minerva`):** US Eastern DST-aware 210-day rotation engine and searchable 24-list / Big Sale Gold Bullion catalog (`232` plans with pricing, locations, next dates, and `fallout.wiki` links).
- **Seasons & Community Events (`Events`):** Daily-synced Fallout 76 Season overview and multi-month Community Calendar with live `12:00 PM ET` countdowns and one-click `.ics` calendar reminder downloads.
- **Atomic Shop Tracker (`Atomic Shop`):** Daily-synced active discounts, daily deals, featured bundles, and searchable monthly schedules.
- **Server & Feed Status (`Info ▾ → Server Status`):** Live feed health cards alongside official Bethesda Server Status links, plus a streamlined staff **Moderation Console** (Site Banner controls, Audit Log, Manage Moderators).
- **4 Switchable Fallout Themes & Custom Duotone SVGs:** Cookie-persisted **Modern Vault-Tec**, **Classic Pip-Boy CRT**, **Wasteland Industrial**, and auto-rotating **Seasonal** themes recoloring 25 custom Fallout duotone SVGs, with 2K desktop readability scaling and responsive mobile support.
- **Interactive Quick Guide:** Floating dismissible **Quick Guide** pill launching a 9-step cross-page Spotlight Tour (always re-openable from the footer).

---

## 🚧 Planned Next (Near-Term)

- **Interactive Maps & Daily/Weekly Challenges *(Inspired by `fo76challenges.com`)*:**
  - **Mappalachia Integration:** Link interactive Fallout 76 maps directly from Minerva's active sale locations and future utility pages to highlight exact spawn spots for vendors, items, and enemies.
  - **Daily & Weekly Challenges Tracker:** Surface community Daily & Weekly S.C.O.R.E. challenge guides (powered by *snooptodd*) paired with map spawn lookups.
- **Atomic Shop Daily Freebies Tracking:** Dedicated spotlight for today's free Atomic Shop items alongside active discounts.
- **WTB Wishlist & Automated Match Alerts:** Save desired "Want To Buy" items, rolls, and budgets to get alerted when matching community posts appear.
- **Beginner-Friendly PC Game Mods Guide:** Practical walkthrough covering popular Fallout 76 QoL and inventory extraction mods (including *Invent-O-Matic-Stash (Unofficial)*).
- **Client-Side Browser OCR *(In Exploration)*:** Optional browser-side JS/WebAssembly OCR to handle screenshot scanning completely on-device.

---

## 🔭 Longer-Term Ideas

- **Terminal76 Discord User-Installable App *(100% ToS-Compliant, No Server-Admin Setup Needed)*:**
  - Personal-account Discord User App installable by any player across any FO76 server or DM:
    - `/price <item> [PC|PS|XB]` for instant 90-day Median / Min-Max / Sell Ratio cards.
    - Right-click Message Context Menu (`Apps → Log to My Stash Tracker`) to log completed Discord trades straight into your personal Trade Tracker.
- **Fallout 76 Builds & Synergy Generator:**
  - Interactive loadout builder covering weapons, armor, power armor, 1★-4★ legendary mods, perk cards, and mutations that recommends optimized synergies and explains *why* each piece works together.

---

*Disclaimer: Terminal76.trade is an independent, unofficial fan project licensed under the [MIT License](https://github.com/chipnstein/chips-fo76-market-terminal/blob/main/LICENSE) and is not affiliated with Bethesda Softworks, ZeniMax Media, Microsoft, or r/Market76 moderators. Extracted Fallout Wiki data retains its [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) license.*