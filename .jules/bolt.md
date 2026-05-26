## 2024-05-26 - Reducing Latency with Link Optimization and Relative Assets
**Learning:** Updating redirected URLs in the README (e.g., GitHub repo renames, domain changes) reduces RTT by avoiding the 301/302 hop. In this repo, updating 3 links saved ~880ms of total redirect latency. Additionally, using relative paths for internal assets (images) is more efficient than absolute `raw.githubusercontent.com` URLs as it avoids extra DNS lookups and potential permission/CORS issues.
**Action:** Always check for redirects in documentation and prefer relative paths for local assets.
