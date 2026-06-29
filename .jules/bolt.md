## 2026-05-29 - [README Link & Asset Optimization]
**Learning:** Updating redirected external URLs in the README (e.g., .in to .com) significantly reduces latency. For one specific link (projectworlds.in), the redirect overhead was measured at ~0.78s. Additionally, using relative paths for internal assets in README.md is more efficient than absolute raw.githubusercontent.com URLs.
**Action:** Always prefer relative paths for local assets in documentation and proactively check for 301/302 redirects in external links to minimize RTT.

## 2026-06-29 - [README Asset Optimization for CLS/LCP]
**Learning:** Using HTML <img> tags in GitHub READMEs allows for explicit width/height and fetchpriority attributes which Markdown doesn't support. This effectively eliminates Cumulative Layout Shift (CLS) for the header and improves Largest Contentful Paint (LCP) via fetchpriority="high".
**Action:** Replace key Markdown images (hero/badges) with HTML <img> tags using intrinsic dimensions and responsive CSS (max-width: 100%) for better Core Web Vitals.
