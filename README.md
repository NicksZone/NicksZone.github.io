# NicksZone Portfolio

Personal portfolio site for [NicksZone](https://github.com/NicksZone), published at <https://nickszone.github.io/>.

The site is a static, dependency-free HTML page. Public projects are ordered from most to least substantial: three featured spotlights with screenshots, then a grid with animated previews. Private projects are listed without source links.

## Publishing

The `Deploy portfolio` GitHub Actions workflow publishes the site to GitHub Pages whenever changes are pushed to `main` or started manually. In the repository's **Settings → Pages**, set the build and deployment source to **GitHub Actions** if it is not already configured.

## Updating project details

Edit the project cards in `index.html`. Screenshots live in `assets/projects/` and come from each project's own repository. Private entries intentionally do not link to their repositories.
