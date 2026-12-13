# Whisky Distilleries and Bottlers

A standalone, dependency-free directory project combining:

- **420 whisky distilleries** — Scotland 269, Japan 134, Korea 6, Taiwan 11, including closed Scottish distilleries
- **260 independent bottlers** across 25 countries
- Type-to-search, country/region/status filters, sorting, and Whiskybase-style profiles
- Zoomable/pannable distillery pin map: 380 verified pins + 40 clearly labelled approximate pins
- Springbank, Longrow, and Hazelburn as separate entries; Kilkerran and Glengyle as separate entries
- Independent bottlers including Signatory Vintage, Whisky AGE, and WhiskyIB

No login, no backend, and no personal cellar data. Unverified fields are shown as a dash rather than guessed.

## Run locally

Open `index.html` in a browser.

## Publish with GitHub Pages

1. Create a GitHub repository, for example `whisky-distilleries-and-bottlers`.
2. Upload the files in this folder to the repository root, keeping `index.html` at the root.
3. In the repository, go to **Settings > Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`.
5. Save. GitHub will show the published Pages URL after deployment.

## Notes

- The map in this standalone project is a zoomable stored pin image with country jump buttons, rather than individually tappable live pins. This keeps the project dependency-free for GitHub Pages.
- The in-page **GitHub Project** tab can also download a project ZIP including data exports.
- Add a `LICENSE` file if you want to publish this under a specific open-source licence.
