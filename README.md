# iVAS - X

> **v1.7.0** · Chrome Extension (Manifest V3)

A premium full-screen dashboard Chrome extension for capturing and analyzing live SMS data from the [IVASMS](https://www.ivasms.com) portal. Built for high-volume monitoring with real-time filtering, analytics, and export — designed to work across desktop, laptop, tablet, and Android extension browsers.

---

## Features

### Live SMS Capture
- Monitors `https://www.ivasms.com/portal/live/*` in real time
- Hooks into both DOM mutations and network-level `fetch` / `XHR` calls to `test_sms`
- Stores up to **10,000 messages** in `chrome.storage.local`
- Batched writes and duplicate filtering for smooth high-volume performance

### Full-Screen Dashboard
- Extension icon opens **iVAS - X** as a normal full-page tab — not a cramped popup
- Start/Stop automatically finds the open IVASMS live tab
- Paginated rendering (chunks of 150) keeps the UI responsive with thousands of records
- Works on desktop browsers and Android extension-capable browsers

### Filters
- Dedicated **Filter On/Off switch** — save your filter values and toggle without losing them
- Filter by **Country**, **Termination ID**, and/or **From/SID**
- Country auto-derived from Termination ID (e.g. `IVORY COAST 13658` → `IVORY COAST`)
- Three modes: capture all · capture matching · warn when filter is on but empty

### Reports Tab
- Total SMS captured
- Unique country, termination ID, and From/SID counts
- **Top 10** countries, termination IDs, and From/SID values by volume
- Recent hourly activity buckets
- One-click copy of the full plain-text report summary

### Message Cards
- Debounced search across all captured messages
- One-click copy buttons per card for **Termination ID**, **Test Number**, and **From/SID**
- Clean card layout with neon signal accents and premium dark glass UI

### Exports
- **CSV** — ready for spreadsheets
- **JSON** — full message list plus report data

### UX Polish
- Toast notifications from **top-right** on desktop, full-width on mobile
- Stacking toasts, no overlap
- Custom in-extension confirmation modal for Clear Data
- Inline SVG icons, upgraded typography, smooth spacing
- Improved mouse-wheel scrolling and touch/page scrolling

---

## Installation

1. Download and unzip the release archive.
2. Open Chrome and navigate to `chrome://extensions/`
3. Enable **Developer mode** (top-right toggle).
4. Click **Load unpacked** and select the unzipped folder.
5. Open `https://www.ivasms.com/portal/live/` in any tab.
6. Click the **iVAS - X** extension icon — the dashboard opens as a new tab.
7. Press **Start** in the dashboard to begin capturing.

---

## File Structure

```
iVAS-X-v1_7_0/
├── manifest.json       # MV3 manifest
├── background.js       # Service worker — opens dashboard tab, relays messages
├── content.js          # DOM observer injected into the live portal page
├── pageHook.js         # MAIN-world script — hooks fetch & XHR at page level
├── popup.html          # Full-screen dashboard markup
├── popup.js            # Dashboard logic (capture, filter, reports, export)
├── popup.css           # Dark glass UI styles
└── icons/
    ├── icon16.png
    ├── icon48.png
    └── icon128.png
```

---

## Permissions

| Permission | Reason |
|---|---|
| `storage` | Persist captured SMS and filter settings locally |
| `activeTab` | Read the current IVASMS tab URL |
| `scripting` | Inject content scripts programmatically |
| `tabs` | Find and communicate with the open IVASMS live tab |
| `host_permissions: https://www.ivasms.com/*` | Scope all access to IVASMS only |

---

## Changelog

### v1.7.0
- Fixed Reports info text overlay appearing under nearby cards
- Smaller, cleaner info button (lowercase `i`)
- Outside-click and `Escape` key close behavior for all info popovers
- Bumped version to 1.7.0

### v1.6.2
- Extension button opens a full-screen dashboard tab instead of a popup
- Larger message workspace for live monitoring
- Improved mouse-wheel scrolling, hover states, and focus outlines
- Improved touch scrolling and mobile browser layout
- Toast notifications moved to top-side
- Compact report and filter headers with info popovers
- Removed bottom build footer text

### Earlier
- Premium dark glass UI redesign, renamed to **iVAS - X**
- Filter on/off switch with persistent values
- Reports tab with top-10 analytics and hourly buckets
- One-click copy per message card
- Batched storage writes, deduplication, paginated rendering, debounced search

---

## Notes

- Requires a Chromium-based browser with extension support (Chrome, Edge, Brave, Kiwi on Android, etc.)
- All data is stored **locally** in your browser via `chrome.storage.local` — nothing is sent externally
- The extension only activates on `https://www.ivasms.com/portal/live/*`
