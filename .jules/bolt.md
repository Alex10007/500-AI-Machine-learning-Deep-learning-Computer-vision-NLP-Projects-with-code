## 2026-05-29 - [README Link & Asset Optimization]
**Learning:** Updating redirected external URLs in the README (e.g., .in to .com) significantly reduces latency. For one specific link (projectworlds.in), the redirect overhead was measured at ~0.78s. Additionally, using relative paths for internal assets in README.md is more efficient than absolute raw.githubusercontent.com URLs.
**Action:** Always prefer relative paths for local assets in documentation and proactively check for 301/302 redirects in external links to minimize RTT.
## 2026-06-27 - [README CLS/LCP Optimization with HTML Tags]
**Learning:** In Markdown-based repositories, replacing standard image syntax with HTML <img> tags allows specifying 'width', 'height', and 'fetchpriority' attributes. This is critical for eliminating Cumulative Layout Shift (CLS) and improving Largest Contentful Paint (LCP) as browsers can reserve space for images before they load.
**Action:** Use HTML <img> tags with explicit dimensions and 'fetchpriority="high"' for above-the-fold assets in README files.
