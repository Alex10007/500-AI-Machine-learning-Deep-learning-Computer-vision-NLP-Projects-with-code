## 2026-05-31 - Redirected URL Latency Reduction
**Learning:** Updating redirected external URLs in the README to their final destinations reduces latency (RTT) and ensures better site responsiveness for users. Domain-level changes (e.g., .in to .com) can save significant time (~780ms in measured case).
**Action:** Always check for redirects in documentation and assets, and update them to final destinations to minimize latency. Use relative paths for repository-local assets to avoid external RTT overhead.
