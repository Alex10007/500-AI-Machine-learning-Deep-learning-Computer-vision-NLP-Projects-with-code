## 2026-05-29 - [README Link & Asset Optimization]
**Learning:** Updating redirected external URLs in the README (e.g., .in to .com) significantly reduces latency. For one specific link (projectworlds.in), the redirect overhead was measured at ~0.78s. Additionally, using relative paths for internal assets in README.md is more efficient than absolute raw.githubusercontent.com URLs.
**Action:** Always prefer relative paths for local assets in documentation and proactively check for 301/302 redirects in external links to minimize RTT.

## 2026-06-19 - [Link Validation Constraints with Cloudflare]
**Learning:** Automated validation of Medium and other Cloudflare-protected URLs frequently returns 403 Forbidden even with browser User-Agents. Proposing URL "fixes" (like slug corrections) based on visual inspection alone is risky if they cannot be verified programmatically, as it may lead to rejected PRs or broken links.
**Action:** Prioritize verified performance wins (like LCP/CLS optimizations) over unverifiable link corrections. Only implement link fixes if the current link is definitively broken and the replacement is definitively verified.
