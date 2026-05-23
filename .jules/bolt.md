## 2024-05-23 - Link Redirect and Asset Path Optimization
**Learning:** README files with many external links can accumulate redirects over time (e.g., repository moves, user renames). Programmatically verifying these links using `urllib` and `GET` requests (with a User-Agent) can identify "hidden" latency for users. Additionally, using relative paths for internal assets in `README.md` is more efficient than absolute `raw.githubusercontent.com` URLs as it avoids extra DNS lookups and leverages internal routing.
**Action:** Always check for redirects in documentation and prefer relative paths for local assets.

## 2024-05-23 - Binary File Manipulation for CRLF
**Learning:** `README.md` in this repository uses CRLF line endings. Standard text-mode search-and-replace in some tools might fail if they don't handle line endings consistently.
**Action:** Use Python in binary mode (`'rb'` and `'wb'`) when performing targeted replacements in files with specific encoding or line-ending requirements to ensure integrity.
