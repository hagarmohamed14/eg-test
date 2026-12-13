Egypt Telecom dashboard - ready for Vercel (static site, no build step)

DEPLOY - three ways
1. Drag and drop: vercel.com/new -> "Browse" / drop this whole folder. Framework preset: Other. Leave build command and output directory empty.
2. CLI:  npm i -g vercel   then, inside this folder:  vercel --prod
3. Git:  push this folder to GitHub, import the repo in Vercel (Framework: Other, root directory = this folder).

FILES
index.html            the whole dashboard
lib/maplibre-gl.*     MapLibre GL, served from your own domain
lib/xlsx.full.min.js  SheetJS for Excel import/export
vercel.json           headers and cache rules
package.json          marks the project as static

MAP PROVIDERS (all keyless)
Street map : OpenFreeMap vector tiles (OpenStreetMap data), fallbacks in map style list
Terrain    : Esri World Imagery + shaded relief from AWS Terrarium elevation + OpenStreetMap roads, labels and places (like the Google Maps hybrid view); 3D relief in 3D mode
Satellite  : Esri World Imagery, fallback EOX Sentinel-2 cloudless (coarser)
If both providers of a layer fail, the map shows 'layer unavailable' in its status box.

MAP
Real OpenStreetMap vector tiles load from OpenFreeMap (Liberty, then Bright), then CARTO Voyager. No API key.
Terrain uses AWS Terrain Tiles and Satellite uses Esri World Imagery. If your own Content-Security-Policy is added later, allow:
tiles.openfreemap.org, basemaps.cartocdn.com, s3.amazonaws.com, server.arcgisonline.com, fonts.googleapis.com, fonts.gstatic.com.
If every tile host is blocked, a built-in basemap is drawn so all tower and RF layers still work.
To use your own tiles: add <script>window.RM_STYLES=['https://your-host/style.json'];</script> before the page scripts.

DATA
All tower, building and traffic data are SIMULATION unless imported by the user. Real streets and building footprints come from OpenStreetMap; tower positions stay simulated.
