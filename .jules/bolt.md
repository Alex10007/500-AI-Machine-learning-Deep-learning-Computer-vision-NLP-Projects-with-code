## 2026-05-29 - [README Link & Asset Optimization]
**Learning:** Updating redirected external URLs in the README (e.g., .in to .com) significantly reduces latency. For one specific link (projectworlds.in), the redirect overhead was measured at ~0.78s. Additionally, using relative paths for internal assets in README.md is more efficient than absolute raw.githubusercontent.com URLs.
**Action:** Always prefer relative paths for local assets in documentation and proactively check for 301/302 redirects in external links to minimize RTT.

## 2026-05-29 - [Optimizing README for Core Web Vitals]
**Learning:** Standard Markdown image syntax lacks support for `width`, `height`, and `fetchpriority` attributes, which are critical for preventing Cumulative Layout Shift (CLS) and improving Largest Contentful Paint (LCP) on the GitHub repository page. Switching to HTML `<img>` tags allows for these optimizations.
**Action:** Use HTML `<img>` tags with explicit dimensions and appropriate fetch priorities for critical above-the-fold assets in README files.
