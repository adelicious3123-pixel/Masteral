# Laguna Lake Water Quality Map

Leaflet map + Chart.js trend charts driven by static JSON transcribed from LLDA quarterly reports.

## Run
fetch() does not work from file://, so serve the folder:

    cd laguna-lake-wq
    python -m http.server 8000      # then open http://localhost:8000 (home) and /map.html (map)

## Structure
- index.html – home page (about, data source, parameters, DENR classes)
- map.html, css/style.css, js/app.js – the interactive map (key parts are commented)
- data/index.json – manifest of available quarters
- data/YYYY_Qn.json – one file per quarter: monthly arrays per parameter per station (null = no data)
- data/stations.json – station id, name, bay area, lat/lng
- data/lake_boundary.geojson – simplified lake outline
- build_data.py – regenerates the JSON from the transcribed tables

## Parameters (keys)
do, ph, bod, nh3 (ammonia), no3 (nitrate), po4 (phosphate), tss, fc (fecal coliform). Chloride is in the reports but not loaded.

## Add a quarter
Add a table block in build_data.py (or hand-write a data/YYYY_Qn.json in the same shape), then add it to data/index.json.

## Caveats – verify before presenting as fact
- Station coordinates and the lake outline are APPROXIMATE (placed by eye from the report maps). Replace with official coordinates if you have them.
- Values reported as "<x" are stored as x (the detection limit).
- Values were read from scanned tables. 2024 Q1 is lower resolution; four low-contrast fecal coliform cells (XIII and XV Jan, XVI Feb, XVIII Jan) are best reads. Double-check against the PDFs.
- Only lake stations are included (not tributary rivers), for all 10 quarters, Jan 2024 – Jun 2026.
- 2024 reports list 15 lake stations (no XXIV).
- Classes follow the legends printed in the reports (DENR AO 2016-08 and 2021-19).
