# Changelog

## 0.1.0

- The brand (`_brand.yml`: napari palette, IBM Plex) from nps, without logos.
- `napari-html` website format: light and dark from the brand, following the
  system setting, with a toggle.
- `napari-revealjs` slide format from napari-talks; it only contacts the live
  demo runner on decks that have a demo slide.
- Form inputs (listing filter, search) match the page in light and dark.
- Pages and slides carry `<meta name="darkreader-lock">`, so the Dark Reader
  extension leaves the theme's own light and dark alone.
- Sample page and slides, rendered by CI and deployed to GitHub Pages.
