# Grimes scans

Published scan files of the Grimes building, served as a static GitHub Pages site for the main viewer at
https://doe2park.github.io/Graduate-Project/ (scan pages such as `scan-compare.html`, `scan-bim.html`, `scan-xr.html`).

- Source: the `scan-assets/` folder of the main research repository, moved here on 10 Dec 2026 (main repository
  commit `73ad48b2d`) because the main Pages site passed GitHub Pages' 1 GB limit.
- Files are copied byte for byte: no recompression, re-encoding or renaming. Draco GLBs keep their original bytes.
- Path mapping: `scan-assets/<path>` in the main repository = `https://doe2park.github.io/grimes-scans/<path>` here,
  except `gaussian/` and `panoramas/`, which are on the sibling site https://doe2park.github.io/grimes-scan-media/.

Contents

- `level1-scan-2026-05-06.glb`, `level1-scan-2026-05-06-part2.glb`, `mobile/`: Level 1 scan meshes of the 6 May 2026 capture
  (`mobile/` = lighter derivatives for phones). Checksums in `provenance.json` and `mobile/provenance.json`.
- `camera-positions.json`: capture positions of the 6 May 2026 capture.
- `captures/2026-09-17/`, `captures/2026-10-18/`: dated capture packages (360° panoramas, scan mesh where present, mobile derivatives,
  registration, provenance). Their registrations are provisional, not surveyed. Each package has its own `provenance.json`.

Scan geometry and photos are captures, not measurements of record; Gaussian and alignment results are experimental.
Rights and use: https://doe2park.github.io/Graduate-Project/rights.html

Do not edit these files by hand; changes come from the main repository's publishing scripts.
