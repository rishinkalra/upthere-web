# upthere.rishinkalra.com

Web pages for **Up There** (iPhone app): when the space station and China's space station pass over 42 cities,
plus short sky explainers. Served by GitHub Pages from `docs/`.

- `tools/upthere_city_pages.py` builds `docs/` from fresh CelesTrak orbits (skyfield), using the app's own visibility
  rules (≥10° high, sunlit, sky dark: Sun ≤ −6°).
- `.github/workflows/upthere-city-pages.yml` rebuilds twice a day (00:17 and 12:17 UTC) and commits the result.
