## 2026-05-29 - [README Link & Asset Optimization]
**Learning:** Updating redirected external URLs in the README (e.g., .in to .com) significantly reduces latency. For one specific link (projectworlds.in), the redirect overhead was measured at ~0.78s. Additionally, using relative paths for internal assets in README.md is more efficient than absolute raw.githubusercontent.com URLs.
**Action:** Always prefer relative paths for local assets in documentation and proactively check for 301/302 redirects in external links to minimize RTT.

## 2026-06-24 - [LCP & CLS Optimization in README]
**Learning:** Explicitly setting width and height on HTML <img> tags in Markdown (especially for large GIFs) prevents Cumulative Layout Shift (CLS). Adding fetchpriority="high" to the Largest Contentful Paint (LCP) asset further optimizes perceived load time.
**Action:** Replace Markdown image syntax with HTML <img> tags for key assets to control layout and prioritization.
