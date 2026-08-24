# Homegrown Marketplace — proof of concept

Static concept site. No build step, everything runs client-side.

**Live:** https://neighborhood-studios.github.io/homegrown-marketplace-test/

## Files
- `index.html` — full app (landing → marketplace → listing detail, hash-routed)
- `support.js` — runtime the page loads (must sit next to index.html)
- `og-image.png` — link-preview image (1200×630)
- `hero-main-street.jpg` — landing hero photo
- `.nojekyll` — stops GitHub Pages running Jekyll over the files

## Link previews
`og:image` / `twitter:image` are absolute URLs pointing at this Pages site — required by
iMessage, Slack, X and LinkedIn. If the site moves to another domain, update:
`og:url`, `canonical`, `og:image`, `twitter:image`.

## Notes
- Routes are hash-based (`#/market`, `#/l/<id>`) so no server config or 404 handling needed.
- Photos hotlinked from Unsplash; logo + hero video from Homegrown's CDN (framerusercontent.com).
- All listings/figures are illustrative for this concept preview (disclaimer in footer).
