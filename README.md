# Globe Snake

Snake, played on a 3D globe of the real Earth. The food is places.

## Data and licences

All world data is free to use with credit, public domain or permissively licensed, downloaded
once at bake time and committed, so the deployed site never calls out to anyone else's server.

- **Imagery** — NASA Earth Observatory: Blue Marble: Next Generation and Earth's City Lights.
- **Elevation** — GEBCO\_08 Grid (General Bathymetric Chart of the Oceans), from imagery by NASA's
  Earth Observatory.
- **Coastlines, borders, rivers, lakes, glaciers** — [Natural Earth](https://www.naturalearthdata.com/). Public domain.
- **Country shapes** — Natural Earth data as packaged by [world-atlas](https://github.com/topojson/world-atlas), copyright 2013-2019 Michael Bostock. ISC licence.
- **Climate zones** — adapted from Beck, H.E. *et al.* (2018), *Present and future Köppen-Geiger
  climate classification maps at 1-km resolution*, Scientific Data 5:180214,
  [doi.org/10.6084/m9.figshare.6396959](https://doi.org/10.6084/m9.figshare.6396959). Licensed under
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Resampled to the game's grid, with gaps
  at coasts and small islands filled in.
- **Flags** — [flag-icons](https://github.com/lipis/flag-icons), copyright 2013 Panayiotis Lipiridis. MIT licence.
- **Landmark silhouettes** — drawn for this project.
- **Engine** — [Three.js](https://threejs.org/), copyright 2010-2026 three.js authors. MIT licence.

The licence texts of Three.js, flag-icons and world-atlas ship with the site in
[`NOTICES.txt`](NOTICES.txt). This game is not affiliated with or endorsed by NASA.

Ocean depth is the one synthesized layer: there is no real bathymetric grid in the bake, so
undersea elevation is plausible shading rather than measurement. It affects nothing but colour.

See [`data/BAKE_REPORT.md`](data/BAKE_REPORT.md) for the full ledger of what is real
versus derived.

## Licence

All rights reserved. The files are here so the page can be served. They are not offered for reuse.
Bundled data and libraries keep their own licences: see NOTICES.txt and the game's Credits tab.
