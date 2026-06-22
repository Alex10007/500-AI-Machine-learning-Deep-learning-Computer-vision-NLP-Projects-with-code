## 2026-05-29 - [README Link & Asset Optimization]
**Learning:** Updating redirected external URLs in the README (e.g., .in to .com) significantly reduces latency. For one specific link (projectworlds.in), the redirect overhead was measured at ~0.78s. Additionally, using relative paths for internal assets in README.md is more efficient than absolute raw.githubusercontent.com URLs.
**Action:** Always prefer relative paths for local assets in documentation and proactively check for 301/302 redirects in external links to minimize RTT.

## 2026-06-22 - [LCP and CLS Optimization in Documentation]
**Learning:** Using HTML <img> tags with explicit dimensions and fetchpriority='high' in README.md files effectively addresses Cumulative Layout Shift (CLS) and Largest Contentful Paint (LCP) issues, especially for prominent header assets like GIFs. GitHub's renderer respects these attributes, allowing for better perceived performance even in static documentation.
**Action:** When optimizing documentation-heavy repositories, prioritize converting Markdown images to HTML tags with explicit width, height, and fetchpriority attributes for critical-path assets.
