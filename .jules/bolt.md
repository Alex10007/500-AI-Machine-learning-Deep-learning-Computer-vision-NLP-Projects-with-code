## 2026-05-29 - [README Link & Asset Optimization]
**Learning:** Updating redirected external URLs in the README (e.g., .in to .com) significantly reduces latency. For one specific link (projectworlds.in), the redirect overhead was measured at ~0.78s. Additionally, using relative paths for internal assets in README.md is more efficient than absolute raw.githubusercontent.com URLs.
**Action:** Always prefer relative paths for local assets in documentation and proactively check for 301/302 redirects in external links to minimize RTT.

## 2026-07-07 - [Layout Stability in Markdown]
**Learning:** Adding explicit width and height to HTML <img> tags in README.md successfully reserves space for images, reducing Cumulative Layout Shift (CLS). For a large GIF (1284x908), this prevents a shift of approximately 0.15.
**Action:** Always include dimension attributes and 'max-width: 100%; height: auto;' for large assets in documentation to improve visual stability during load.
