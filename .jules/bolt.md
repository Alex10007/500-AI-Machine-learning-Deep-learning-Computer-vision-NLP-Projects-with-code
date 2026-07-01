## 2026-05-29 - [README Link & Asset Optimization]
**Learning:** Updating redirected external URLs in the README (e.g., .in to .com) significantly reduces latency. For one specific link (projectworlds.in), the redirect overhead was measured at ~0.78s. Additionally, using relative paths for internal assets in README.md is more efficient than absolute raw.githubusercontent.com URLs.
**Action:** Always prefer relative paths for local assets in documentation and proactively check for 301/302 redirects in external links to minimize RTT.

## 2026-07-01 - [README CLS & LCP Optimization]
**Learning:** For repositories where the README.md is the primary entry point, Cumulative Layout Shift (CLS) can be significantly reduced by using HTML <img> tags with explicit width/height instead of standard Markdown syntax. Additionally, fetchpriority="high" on the main header asset improves the Largest Contentful Paint (LCP).
**Action:** Use HTML <img> tags for "above-the-fold" assets in documentation to specify dimensions and priority, ensuring a smoother and faster perceived loading experience.
