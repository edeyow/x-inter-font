# X Inter Font

Ultra-light, pure-CSS Manifest V3 extension for Brave / Chrome that replaces all fonts on X (`x.com` / `twitter.com`) with **Inter Variable**.

## Highlights
- **Zero JavaScript** — no content script JS, no background worker, no permissions beyond injecting CSS on X.
- **Zero external requests** — bundles Inter Variable v4.1 (normal & italic, weights 100–900) locally so it works under X's strict `font-src` CSP with zero network latency.
- **Clean overrides** — replaces timeline, UI, article, modal, and input fonts (including `TwitterChirp` and `TwitterChirpExtendedHeavy`) while keeping `code`/`pre` blocks monospace and preserving emoji fallbacks.

## Install (Brave / Chrome)
1. Clone or download this repository.
2. Open `brave://extensions` (or `chrome://extensions`) and enable **Developer mode**.
3. Click **Load unpacked** and select this folder.
4. Refresh `https://x.com/home`.

## Credits
Bundles [Inter](https://rsms.me/inter/) (SIL Open Font License 1.1) by Rasmus Andersson.
