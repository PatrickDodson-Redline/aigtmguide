# Redline Growth, AI GTM and RevOps Field Guide

A standalone static field-guide microsite on the AI GTM and RevOps space. No build step, no framework, no dependencies to install. Pure HTML, CSS, and JavaScript.

## Structure

    index.html        The field guide. Open this first.
    assets/           Interactive panels the page loads as iframes.
    .nojekyll         Tells GitHub Pages to serve files as-is.

All links are relative, so the package runs from any folder or repo path.

## Deploy to GitHub Pages

1. Push these files to a repository, with index.html at the repo root.
2. In the repository, open Settings, then Pages.
3. Under Build and deployment, choose Deploy from a branch, pick your branch, and set the folder to root.
4. Save, wait for the build, then open the Pages URL.

## Preview locally

    python3 -m http.server 8000

Then open http://localhost:8000 in a browser.

## Notes

Fonts load from the Google Fonts CDN, so a network connection is needed for exact typography. Everything else is local. Example accounts, names, and figures are illustrative and fictional.
