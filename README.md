# Daintree Test

A lightweight starter repository with a static GitHub Pages site and an automated deployment workflow.

## Overview

This repository is set up to publish a simple static website through GitHub Pages. The site entry point is [`index.html`](index.html), with styles in [`styles.css`](styles.css).

## Repository Structure

```text
.
+-- .github/workflows/pages.yml  # GitHub Pages deployment workflow
+-- .gitignore                   # Local, secret, and generated-file ignores
+-- index.html                   # Static site entry point
+-- styles.css                   # Site styles
`-- README.md                    # Project documentation
```

## Local Preview

Because this is a static site, you can preview it by opening `index.html` in a browser.

If you prefer using a local server, run one from the repository root:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## GitHub Pages Deployment

This repository includes a GitHub Actions workflow at `.github/workflows/pages.yml`.

To enable deployment:

1. Push this repository to GitHub.
2. Open the repository on GitHub.
3. Go to `Settings` -> `Pages`.
4. Under `Build and deployment`, set `Source` to `GitHub Actions`.
5. Push to the repository default branch, usually `main` or `master`.

GitHub Actions will upload the static site and publish it to GitHub Pages.

## Updating the Site

Edit the static files directly:

- `index.html` for page content
- `styles.css` for visual styling

Every push to `main` or `master` triggers a new GitHub Pages deployment.

## License

Add a license file before publishing if this repository will be shared publicly.
