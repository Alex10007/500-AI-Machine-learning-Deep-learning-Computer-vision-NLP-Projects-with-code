## 2026-05-29 - [README Link & Asset Optimization]
**Learning:** Updating redirected external URLs in the README (e.g., .in to .com) significantly reduces latency. For one specific link (projectworlds.in), the redirect overhead was measured at ~0.78s. Additionally, using relative paths for internal assets in README.md is more efficient than absolute raw.githubusercontent.com URLs.
**Action:** Always prefer relative paths for local assets in documentation and proactively check for 301/302 redirects in external links to minimize RTT.

## 2026-06-05 - [Image Dimension Extraction in Restricted Environments]
**Learning:** In environments where specialized tools like ImageMagick (`identify`) or Pillow are unavailable, image dimensions can be extracted by parsing binary headers using Python's `struct` module. For GIFs, the width and height are 16-bit little-endian integers at offsets 6 and 8 respectively.
**Action:** Use a Python script to extract image metadata for CLS optimizations when standard CLI tools are missing.
