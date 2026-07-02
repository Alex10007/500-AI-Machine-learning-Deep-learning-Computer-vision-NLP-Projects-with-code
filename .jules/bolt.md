## 2026-05-29 - [README Link & Asset Optimization]
**Learning:** Updating redirected external URLs in the README (e.g., .in to .com) significantly reduces latency. For one specific link (projectworlds.in), the redirect overhead was measured at ~0.78s. Additionally, using relative paths for internal assets in README.md is more efficient than absolute raw.githubusercontent.com URLs.
**Action:** Always prefer relative paths for local assets in documentation and proactively check for 301/302 redirects in external links to minimize RTT.

## 2026-07-02 - [README CLS & Asset Optimization]
**Learning:** Replacing Markdown image syntax with HTML `<img>` tags containing explicit `width` and `height` (plus `fetchpriority="high"` for LCP) is an effective way to eliminate Cumulative Layout Shift (CLS) in project READMEs, which often host large GIFs.
**Action:** Use HTML tags for primary assets in documentation to improve Core Web Vitals, and ensure all temporary verification artifacts (like Playwright scripts or rendered HTML) are removed before PR submission.
