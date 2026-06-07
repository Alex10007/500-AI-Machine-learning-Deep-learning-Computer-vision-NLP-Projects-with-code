## 2026-05-29 - [README Link & Asset Optimization]
**Learning:** Updating redirected external URLs in the README (e.g., .in to .com) significantly reduces latency. For one specific link (projectworlds.in), the redirect overhead was measured at ~0.78s. Additionally, using relative paths for internal assets in README.md is more efficient than absolute raw.githubusercontent.com URLs.
**Action:** Always prefer relative paths for local assets in documentation and proactively check for 301/302 redirects in external links to minimize RTT.

## 2026-06-07 - [Header GIF Optimization & Image Metadata Extraction]
**Learning:** Replacing Markdown image syntax with HTML `<img>` tags containing explicit `width` and `height` eliminates Cumulative Layout Shift (CLS), which is crucial for page load performance on GitHub/Web views. In environments lacking heavy image processing libraries (like Pillow), Python's `struct` module can efficiently extract image dimensions from binary headers (e.g., `struct.unpack('<HH', data[6:10])` for GIFs).
**Action:** Always include explicit dimensions for large decorative assets in READMEs to improve CLS. Use lightweight binary parsing for asset validation when dependencies are restricted.
