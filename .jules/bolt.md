## 2026-05-29 - [README Link & Asset Optimization]
**Learning:** Updating redirected external URLs in the README (e.g., .in to .com) significantly reduces latency. For one specific link (projectworlds.in), the redirect overhead was measured at ~0.78s. Additionally, using relative paths for internal assets in README.md is more efficient than absolute raw.githubusercontent.com URLs.
**Action:** Always prefer relative paths for local assets in documentation and proactively check for 301/302 redirects in external links to minimize RTT.

## 2026-06-20 - [README Web Vitals Optimization]
**Learning:** README performance can be improved by replacing Markdown image syntax with HTML <img> tags to specify explicit dimensions (width/height) and fetchpriority="high". This prevents Cumulative Layout Shift (CLS) and improves Largest Contentful Paint (LCP) by allowing the browser to reserve space and prioritize critical hero assets.
**Action:** Use HTML <img> tags for above-the-fold assets in README.md to specify dimensions and priority.