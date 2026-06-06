## 2026-05-29 - [README Link & Asset Optimization]
**Learning:** Updating redirected external URLs in the README (e.g., .in to .com) significantly reduces latency. For one specific link (projectworlds.in), the redirect overhead was measured at ~0.78s. Additionally, using relative paths for internal assets in README.md is more efficient than absolute raw.githubusercontent.com URLs.
**Action:** Always prefer relative paths for local assets in documentation and proactively check for 301/302 redirects in external links to minimize RTT.

## 2026-06-06 - [CLS Optimization and URL Correctness]
**Learning:** For repositories using GitHub Pages or similar Markdown renderers, replacing Markdown image syntax with HTML `<img>` tags that include explicit `width` and `height` attributes is a reliable way to eliminate Cumulative Layout Shift (CLS) without external dependencies. Additionally, malformed URLs in lists (e.g., `%20` instead of `-`) can cause hidden 403/404 errors that impact perceived site quality.
**Action:** Proactively identify large visual assets and provide explicit dimensions. Use binary mode handling when editing files with CRLF line endings to ensure no corruption or unintended line ending changes.
