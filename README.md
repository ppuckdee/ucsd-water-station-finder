# UCSD Water Station Finder

Find the nearest water refill station at UC San Diego. Built on ArcGIS Online.

**Live app:** https://ppuckdee.github.io/ucsd-water-station-finder/

## What it does

- Shows all 84 campus water stations on a game-style 3D map.
- Finds the nearest working station from your phone's location.
- Draws walking directions with ArcGIS routing.
- Shows a street view photo of each station.
- Lets anyone report a station's status through a Survey123 form.
- Includes a demo walk, so it can be shown off campus.

## How it fits together

| Part | Where it lives |
|---|---|
| Station list | `data/UCSD_Water_Stations_Data_Prep.ipynb` cleans UC San Diego's hydration map and writes `data/ucsd_water_stations.csv`. |
| Station layer | The CSV is published as an ArcGIS Online hosted feature layer. |
| Status reports | A Survey123 form. The newest report per station sets its status. |
| The app | `index.html`, one page built on the ArcGIS Maps SDK for JavaScript. |

## Files

- `index.html`: the app.
- `data/UCSD_Water_Stations_Data_Prep.ipynb`: Python notebook that cleans and checks the station data.
- `data/ucsd_water_stations.csv`: the cleaned station list.

## Known limits

- The station list is a snapshot of the campus map and does not update by itself.
- Status depends on people sending reports.
- Building shapes come from OpenStreetMap and are simple blocks.

## Credits

Station data: UC San Diego Hydration Locations map, linked by UCSD HDH Sustainability.
