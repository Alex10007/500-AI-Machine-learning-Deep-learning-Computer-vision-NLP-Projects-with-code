## 2026-05-29 - [README Link & Asset Optimization]
**Learning:** Updating redirected external URLs in the README (e.g., .in to .com) significantly reduces latency. For one specific link (projectworlds.in), the redirect overhead was measured at ~0.78s. Additionally, using relative paths for internal assets in README.md is more efficient than absolute raw.githubusercontent.com URLs.
**Action:** Always prefer relative paths for local assets in documentation and proactively check for 301/302 redirects in external links to minimize RTT.

## 2026-06-23 - [README Image & URL Optimization]
**Learning:** Specifying explicit dimensions for images in README.md using HTML <img> tags prevents Cumulative Layout Shift (CLS). Additionally, correcting malformed URLs (like encoded spaces in Medium links) avoids 404/403 errors and unnecessary redirects.
**Action:** Use HTML <img> tags with width and height for all key assets in documentation and verify URL integrity for external links.
