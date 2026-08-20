PREP//MATH 0.17 — EXACT MOCKUP FIXED

This fixes the two problems in 0.16:
1. The fake generated phone status bar/time has been cropped out.
2. The mockup is no longer stretched to the browser viewport.

The approved artwork keeps its original aspect ratio and is centered on
wide Casta/desktop screens. On phone it scales proportionally.

The home screen is still interactive through transparent touch zones.
The existing calculator pages and calculator logic are preserved.

Upload:
- index.html
- service-worker.js
- manifest.json
- home-mockup-clean.png
- icon-192.png
- icon-512.png

Service worker cache: prepmath-v8
