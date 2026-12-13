# Whisky Distilleries and Bottlers

A standalone, dependency-free directory project combining:

- **~420 whisky distilleries** — Scotland 269, Japan 134, Korea 6, Taiwan 11, including closed Scottish distilleries
- **~260 independent bottlers** across 25 countries
- Type-to-search, country/region/status filters, sorting, and Whiskybase-style profiles
- Interactive distillery pin map (OpenStreetMap/CARTO tiles): drag to pan, scroll/pinch/buttons to zoom, country jump buttons, and tappable pins that open each profile — 380 verified pins + 40 orange approximate pins. Pins stay a constant size and move exactly with the map, and they follow the search/filters
- Springbank, Longrow, and Hazelburn as separate entries; Kilkerran and Glengyle as separate entries
- Independent bottlers including Signatory Vintage, Whisky AGE, and WhiskyIB

No login, no backend, and no personal cellar data. Unverified fields are shown as a dash rather than guessed.

## Notes

- The map plots every distillery from its latitude/longitude over OpenStreetMap/CARTO tiles (loaded from the tile CDN, so the map needs an internet connection; the directory itself works offline from the single file). No build step or libraries — plain HTML/CSS/JS for GitHub Pages.
