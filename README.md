# napari-quarto-theme

napari's look (colours, IBM Plex type, light and dark) for Quarto websites and
reveal.js slides, in one Quarto extension. Change it here, release, and every
site that uses it picks up the change on its next build.

Sample page and slides: <https://timmonko.github.io/napari-quarto-theme/>

## What you get

- **The brand** (`_extensions/napari/_brand.yml`): palette and fonts, applied
  to the whole project that installs the extension. It has no logo, so a
  site that is not about napari can use it as is.
- **`napari-html`**: a website format. Light and dark from the brand; the first
  visit follows the reader's system setting, and the navbar has a toggle.
  Adds `.kicker`, `.muted` and `.np-badge` classes and quiet cards.
- **`napari-revealjs`**: the 1280 x 720 slide format from napari-talks. Opens
  dark; press **T** for light.
- **Logos and fonts**: `logos/` has the napari mark and wordmark (light and
  dark); `fonts/` has the IBM Plex `.ttf` files for chart renderers.

## Use it

```sh
quarto add TimMonko/napari-quarto-theme@v0.1.0
```

Always give a release tag: without one, Quarto downloads `main`, which is
where unreleased work lives. This installs into `_extensions/TimMonko/napari/`.
Commit that folder, so local previews work. Then:

```yaml
format:
  napari-html: default      # a website page
# or
format:
  napari-revealjs: default  # slides
```

A napari site adds the napari logo itself, e.g. in `_quarto.yml`:

```yaml
website:
  navbar:
    logo:
      light: _extensions/TimMonko/napari/logos/gradient-plain-light.svg
      dark: _extensions/TimMonko/napari/logos/gradient-plain-dark.svg
```

To build with the latest release every time, run this in CI before
rendering (`curl` and `jq` are on GitHub's Ubuntu runners):

```sh
tag=$(curl -fsSL https://api.github.com/repos/TimMonko/napari-quarto-theme/releases/latest | jq -r .tag_name)
quarto add "TimMonko/napari-quarto-theme@$tag" --no-prompt
```

Python code that draws charts (nps's Altair themes) reads the palette from
`_extensions/TimMonko/napari/_brand.yml`, so charts and pages match.

## Change it

```sh
pixi run preview   # the sample page and slides, live
pixi run render    # what CI runs
```

Work on `main` (or a PR); CI renders the sample on every push as a check.
Nothing is published until a release: bump `version` in
`_extensions/napari/_extension.yml` and `CHANGELOG.md`, push, then

```sh
gh release create v0.2.0 --generate-notes
```

The release deploys the sample site, and each site using the theme picks it
up on its next build.

One-time setup: Settings → Pages → Source: GitHub Actions, and Settings →
Environments → github-pages → Deployment branches and tags → add a tag rule
`v*` (by default only `main` may deploy, so a release would be refused).
