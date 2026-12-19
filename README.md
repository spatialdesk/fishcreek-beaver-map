# Fish Creek beaver change map

An interactive before-and-after web map of one reach of Fish Creek, Calgary. It shows 10 changes mapped from summer aerial photos taken between 2022 and 2025, several of them driven by beavers.

**Live map:** https://spatialdesk.github.io/fishcreek-beaver-map/
(Add `#tour` to the address to open the guided tour, or `#finding-3` to jump to a single finding.)

![Preview](thumb.png)

## What's on the map

- **Swipe tool:** drag the divider to compare any two years from 2022 to 2025.
- **Guided tour:** 10 stops, each zooming to one change.
- **Feature details:** type, size, timing and confidence for every finding.

Main findings:
- A side channel that was dry in 2022 held about 750 m² of open water by 2025, behind a probable beaver dam.
- A stand of shoreline trees (about 550 m²) was cut down between 2023 and 2025.
- An old creek bend filled with about 1,360 m² of open water.
- Willow and shrubs colonised a bare gravel bar (about 2,100 m²).
- The main channel and its outer banks showed no measurable movement.

## Method

- Year-by-year photo-interpretation of 25 cm orthophotos, clipped to a common grid in QGIS with Python/GDAL.
- Positions are accurate to about ±3–5 m. Changes smaller than that can't be detected.
- Dam locations are probable and still need a field check.
- The web map uses Leaflet (BSD-2-Clause), loaded from cdnjs.

## Data credit

Orthophotos: City of Calgary, 2022–2025. Check the City's open data licence before reusing the imagery.
Map, findings and interpretation: © the author.
