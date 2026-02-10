# Hide Favicons (Chrome Extension)

This extension replaces the favicon on visited pages with a transparent icon, effectively hiding site icons in browser tabs.

## Installation

1. Open `chrome://extensions` in Chrome.
2. Enable **Developer mode** in the top-right corner.
3. Click **Load unpacked**.
4. Select this folder:
   - `tools/chrome-hide-favicon-extension`

## Notes

- On some pages the favicon may appear briefly and then disappear (if the page sets the icon very early).
- Content scripts do not run on internal Chrome pages (`chrome://...`).
- When the extension is removed, the favicon behavior returns to normal.
