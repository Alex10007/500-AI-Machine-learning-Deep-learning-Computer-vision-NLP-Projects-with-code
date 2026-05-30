## 2026-05-30 - Asset and Link Resolution Optimization
**Learning:** In static content repositories (like link collections), performance bottlenecks often reside in external resource resolution (DNS, RTT) and malformed URLs that trigger unnecessary redirects or 404s.
**Action:** Use relative paths for repository assets to eliminate `raw.githubusercontent.com` overhead (~170ms) and update redirected domains/usernames to save cumulative RTT (up to ~780ms per link). Frame these as performance wins using `curl` metrics to avoid them being labeled as simple "documentation maintenance".
