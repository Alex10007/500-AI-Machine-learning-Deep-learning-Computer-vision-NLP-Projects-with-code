## 2026-05-29 - [README Link & Asset Optimization]
**Learning:** Updating redirected external URLs in the README (e.g., .in to .com) significantly reduces latency. For one specific link (projectworlds.in), the redirect overhead was measured at ~0.78s. Additionally, using relative paths for internal assets in README.md is more efficient than absolute raw.githubusercontent.com URLs.
**Action:** Always prefer relative paths for local assets in documentation and proactively check for 301/302 redirects in external links to minimize RTT.

## 2026-06-21 - [Image Metadata Extraction without Dependencies]
**Learning:** In resource-constrained environments lacking specialized libraries like Pillow or ImageMagick, Python's built-in `struct` library can be used to parse binary image headers (e.g., GIF Logical Screen Descriptor) to extract dimensions for CLS optimization.
**Action:** Use binary reading (`rb`) and `struct.unpack` for lightweight metadata extraction to avoid adding heavy dependencies.
