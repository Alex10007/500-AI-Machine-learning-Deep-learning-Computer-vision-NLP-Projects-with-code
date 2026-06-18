## 2026-05-29 - [README Link & Asset Optimization]
**Learning:** Updating redirected external URLs in the README (e.g., .in to .com) significantly reduces latency. For one specific link (projectworlds.in), the redirect overhead was measured at ~0.78s. Additionally, using relative paths for internal assets in README.md is more efficient than absolute raw.githubusercontent.com URLs.
**Action:** Always prefer relative paths for local assets in documentation and proactively check for 301/302 redirects in external links to minimize RTT.

## 2026-06-18 - [README CLS & LCP Optimization]
**Learning:** Using HTML <img> tags instead of Markdown syntax in README.md allows for explicit width/height attributes and fetchpriority="high". This prevents Cumulative Layout Shift (CLS) and improves Largest Contentful Paint (LCP) for the main header assets.
**Action:** Use HTML <img> tags with explicit dimensions and performance hints for critical above-the-fold assets in documentation.
