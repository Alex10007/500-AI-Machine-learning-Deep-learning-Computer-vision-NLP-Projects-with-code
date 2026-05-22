## 2026-05-22 - [Redirect Optimization and Asset Pathing]
**Learning:** Redirects (301) in external links introduce unnecessary latency (RTT). Updating them to final destinations improves site responsiveness. Using absolute `raw.githubusercontent.com` URLs for internal assets in `README.md` is less efficient than relative paths and can be slower due to additional DNS lookups and potential rate limiting.
**Action:** Always prefer relative paths for repository assets and periodically audit external links for redirects.
