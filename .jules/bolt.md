## 2026-05-29 - [README Link & Asset Optimization]
**Learning:** Updating redirected external URLs in the README (e.g., .in to .com) significantly reduces latency. For one specific link (projectworlds.in), the redirect overhead was measured at ~0.78s. Additionally, using relative paths for internal assets in README.md is more efficient than absolute raw.githubusercontent.com URLs.
**Action:** Always prefer relative paths for local assets in documentation and proactively check for 301/302 redirects in external links to minimize RTT.

## 2026-06-04 - [CLS and Dynamic Redirect Optimization]
**Learning:** Adding explicit `width` and `height` to images in `README.md` via `<img>` tags prevents Cumulative Layout Shift (CLS), improving perceived performance. Also, many external redirects (e.g., Medium) are session-based or dynamic (`?gi=...`) and should not be statically updated as they don't provide a persistent performance win.
**Action:** Use HTML tags for primary documentation assets to reserve space. Distinguish between static infrastructure redirects (safe to fix) and dynamic content redirects (unsafe to fix).
