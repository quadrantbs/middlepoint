# Middle Point

An early map experiment for finding a meeting point from two or more locations.

**[Open the original map](https://quadrantbs.github.io/middlepoint/)** · [Current Find Middle Point app](https://find-middle-point.vercel.app/)

## Try it

1. Click the map to add locations. The list below the controls shows the selected points.
2. Select **Find Middle Point** to center the map on their average coordinates.
3. Select **Open in Google Maps** to explore the result, or **Reset** to start over.

## Implementation

[script.js](script.js) averages the pin latitudes and longitudes separately. This works best for nearby points. The [newer implementation](https://github.com/quadrantbs/find-middle-point) uses a spherical midpoint and compares distances to nearby venues.

Open [index.html](index.html) in a browser with internet access. The page uses OpenLayers and requests address labels from Nominatim. Use public landmarks when testing.
