## 2026-05-29 - [README Link & Asset Optimization]
**Learning:** Updating redirected external URLs in the README (e.g., .in to .com) significantly reduces latency. For one specific link (projectworlds.in), the redirect overhead was measured at ~0.78s. Additionally, using relative paths for internal assets in README.md is more efficient than absolute raw.githubusercontent.com URLs.
**Action:** Always prefer relative paths for local assets in documentation and proactively check for 301/302 redirects in external links to minimize RTT.

## 2026-06-03 - [Link Checking & Bot Protection]
**Learning:** Many high-profile domains (LinkedIn, Medium, etc.) use aggressive bot protection that returns 999 or 403 status codes for automated `curl` or `urllib` requests in this environment. This makes automated redirect verification and latency measurement unreliable for these specific targets.
**Action:** Use status codes cautiously. For platforms with known bot protection, rely on manual browser verification or established best practices (like removing trailing slashes) rather than automated measurements.
