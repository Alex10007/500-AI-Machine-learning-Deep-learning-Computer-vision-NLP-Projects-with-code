## 2026-05-25 - [Redirect and Asset Path Optimization]
**Learning:** Updating redirected external URLs in the README to their final destinations reduces latency (RTT) and ensures better site responsiveness for users. Using relative paths for internal assets (e.g., images in the `images/` directory) within `README.md` rather than absolute `raw.githubusercontent.com` URLs improves loading efficiency and avoids unnecessary DNS lookups.
**Action:** Always check for redirected links in documentation and prefer relative paths for repository assets to minimize network overhead.
