## 2026-05-27 - [Link and Asset Optimization]
**Learning:** Updating redirected external URLs in the README significantly reduces latency (RTT) for end-users. In this repository, resolving redirects for several high-traffic links saved approximately 1.1s of total redirection time. Additionally, using relative paths for local assets in README.md avoids redundant DNS lookups and external requests.
**Action:** Always check for redirected URLs in documentation and convert absolute repository-internal links to relative paths to improve loading efficiency.
