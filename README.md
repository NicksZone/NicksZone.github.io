# NicksZone Portfolio

Personal portfolio site for [NicksZone](https://github.com/NicksZone), published at <https://nickszone.github.io/>.

The site is a static, dependency-free HTML page. It includes public project cards linked to their repositories and private project entries without source links. Project cards can be filtered by visibility or searched.

## Publishing

The `Deploy portfolio` GitHub Actions workflow publishes the site to GitHub Pages whenever changes are pushed to `main` or started manually. In the repository's **Settings → Pages**, set the build and deployment source to **GitHub Actions** if it is not already configured.

## Updating project details

Edit the project cards in `index.html`. Keep the public and private labels accurate; private entries intentionally do not link to their repositories.
