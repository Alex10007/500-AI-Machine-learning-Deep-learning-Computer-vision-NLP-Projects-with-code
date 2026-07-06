## 2026-05-29 - [README Link & Asset Optimization]
**Learning:** Updating redirected external URLs in the README (e.g., .in to .com) significantly reduces latency. For one specific link (projectworlds.in), the redirect overhead was measured at ~0.78s. Additionally, using relative paths for internal assets in README.md is more efficient than absolute raw.githubusercontent.com URLs.
**Action:** Always prefer relative paths for local assets in documentation and proactively check for 301/302 redirects in external links to minimize RTT.

## 2026-07-06 - [Optimizing README Assets for CLS and LCP]
**Learning:** Replacing Markdown image syntax with HTML <img> tags in README.md allows for specifying width and height attributes, which eliminates Cumulative Layout Shift (CLS). Additionally, applying fetchpriority="high" to the header image (LCP element) improves the initial render performance by hinting priority to the browser.
**Action:** For repositories where the README is the primary entry point, use HTML <img> tags for above-the-fold assets to define dimensions and loading priority.
