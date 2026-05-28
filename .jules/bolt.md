# Bolt's Performance Journal

This journal documents critical performance learnings for this codebase.

## 2026-05-28 - Initial Link and Asset Optimization
**Learning:** Updating redirected external URLs in the README to their final destinations reduces latency (RTT) and ensures better site responsiveness for users. Relative paths for internal assets avoid unnecessary DNS lookups.
**Action:** Always prefer relative paths for local images and check for external redirects in README files.
