# Adhi Naik — portfolio site

A static portfolio for [github.com/vankudothuadhinaik](https://github.com/vankudothuadhinaik), built with semantic HTML, CSS, and a small amount of JavaScript.

## Run locally

There is no build step or third-party runtime dependency:

```bash
cd site
python -m http.server 8000
```

Open <http://localhost:8000>.

## Content

- The featured-project and catalog sections cover 11 public repositories. Private repositories and the food-delivery project are not included.
- Open-source cards link to upstream PRs. The page distinguishes 11 merged PRs from four open proposals; the profile README links to the full status ledger, including three closed without merge.
- Project visuals are explanatory diagrams. Sample interface values are not live service data, deployed-system metrics, or benchmark claims.
- Project scope, technology, and validation wording are based on the linked repository documentation. The AWS lakehouse is described as a demo; no cloud deployment is claimed.

## Deploy

The `.github/workflows/deploy-portfolio.yml` workflow publishes this folder to GitHub Pages when changes reach `main` or when it is run manually. Repository Pages settings should use GitHub Actions as the build and deployment source.

## Accessibility and dependencies

The page uses semantic landmarks, keyboard focus styles, responsive layouts, reduced-motion support, and locally bundled SVG assets. It has no framework runtime, remote font, analytics tracker, or third-party script dependency.
