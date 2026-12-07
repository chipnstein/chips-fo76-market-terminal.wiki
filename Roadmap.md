# Market76.trade — Public Roadmap

Welcome to the public roadmap for **[Market76.trade](https://market76.trade)** — an unofficial, free-to-use, community-built Fallout 76 market analytics terminal, structured trade board, and daily utility hub for **PC**, **PlayStation (PS)**, and **Xbox (XB)**.

Have an idea, bug report, or suggestion? Feel free to open an entry on [GitHub Issues](https://github.com/chipnstein/chips-fo76-market-terminal/issues)!

---

## ✅ Completed Milestones (`v1.0.0` – `v1.8.1`)

### 📈 Market Analytics (`Trading`)
- Separate **PC**, **PlayStation (PS)**, and **Xbox (XB)** views combining historical community trade data with live platform listings and verified completed sales.
- Unit-price normalization for bulk quantities, Leader ratios, and Market76 shorthand (`TFJ`, `FCJS`, `BTats`, `LL3`, etc.), while keeping multi-item bundles distinct.
- Clickable `fallout.wiki` links, `Completed Only` & `Source` filters, Active/Completed quantity tracking, Daily Median Price Trend charts, and automatic outlier protection.

### 🏛️ Structured Community Listings (`Listing` — *Closed Beta*)
- Searchable, text-only trade cards pre-filtered against the official tradeable Fallout 76 item catalog, with Platform, WTS/WTB, Currency, and Price Each/Lot sorting.
- **30-second pre-publish grace window** (`Edit | Discard | Post now`) to catch typos before going live.
- **Owner trade lifecycle controls:** Partial Sale / Split (downward-only with verified sale logging), per-item Completion (Unit / Bulk / Mix pricing), Complete Entire Trade, and Cancel Trade.
- **Locked Verified Archive:** Append-only immutable trade history (`COMPLETED`, `PARTIALLY COMPLETE`, `CANCELLED`) with expandable Verified Sale Logs.
- **Price Integrity & Moderation Queue:** Automated sanity checks comparing entered prices against rolling historical trends, routing extreme outliers for moderator review (with Edit & Resubmit or Cancel controls) and preventing spam/flooding.
- **Persistent Discord Sign-In & Direct Contact:** Signed-cookie sessions with Fallout 76 **IGN** and optional **Reddit** profile links connecting traders straight back to Discord/Reddit.

### 🧭 Fallout 76 Utilities & UI
- **Global Utility Bar:** Live weekly **Nuke Codes** (`Alpha`, `Bravo`, `Charlie`) and live **Minerva** location/sale countdown across every page.
- **Minerva Tracker (`Minerva`):** US Eastern DST-aware 210-day rotation engine and full 24-list / Big Sale Gold Bullion catalog (`232` plans with `fallout.wiki` links).
- **Seasons & Community Events (`Events`):** Daily-synced Fallout 76 Season overview and multi-month Community Calendar with live `12:00 PM ET` countdowns and one-click `.ics` calendar invites.
- **Modern Vault-Tec Theme & Mobile Support:** Custom duotone Fallout SVG icon pack, color-coded `PC` / `PS` / `XB` badges, desktop 2K readability scaling, and responsive mobile layouts with collapsible filter drawers.

---

## 🚧 Planned & Exploring Next

### 🎨 Theme Expansion & UI Enhancements
- **Multi-Theme Switcher:** Optional cookie-persisted theme picker built on our duotone icon & CSS variable engine:
  - *Modern Vault-Tec Terminal* (default)
  - *Classic Pip-Boy CRT* (phosphor green)
  - *Wasteland Industrial* (warm copper & weathered steel)
  - *Rotating Seasonal Themes* aligned with the active Fallout 76 Season (e.g., *Season 27: You Are S.P.E.C.I.A.L.*).
- **Header & Event Polish:** Exploring a compact active-event indicator in the global header, optional event artwork, and a scheduled Tuesday maintenance / Bethesda server status link.

### 🏪 Personal "Vendor Shop" & Inventory Tools *(Longer-Term)*
- Evolving from one-off trade posts into optional persistent per-user C.A.M.P.-style storefronts (adjust quantities up/down, duplicate-item detection, and per-quantity bulk pricing).
- **Inventory Mod Export Import:** Supporting `.ini` / JSON / CSV uploads from in-game Fallout 76 inventory mods so players can track stash items and list directly from their inventory.

### 🤝 Deeper Community Integration *(Pending Community & Mod Feedback)*
- **Ephemeral 24-Hour Trade Rooms & Two-Party Confirmation:** Optional temporary listing-linked trade handshake with buyer/seller confirmation.
- **Combined Reputation / Karma & Authorized Discord Bot:** Exploring karma/reputation integration and official Discord notifications in collaboration with community moderators.

---

*Disclaimer: Market76.trade is an independent, unofficial fan project and is not affiliated with Bethesda Softworks, ZeniMax Media, Microsoft, or r/Market76 moderators.*