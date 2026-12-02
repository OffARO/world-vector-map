# World vector map for OffARO

A vector map of the whole world that can be kept for use without a connection, published here as
[PMTiles](https://github.com/protomaps/PMTiles) archives on the [Releases](../../releases) page.
[OffARO](https://github.com/OffARO/OffARO) on a computer and on a phone draws the archives as one
map: an overview of the world, and more detail wherever a region is at hand.

The archives are cut from the [Protomaps basemap](https://docs.protomaps.com/basemaps/downloads),
which is built from [OpenStreetMap](https://www.openstreetmap.org/copyright). Nothing is added or
changed: each archive holds the tiles of the daily build named in the release notes, for one area
and up to one zoom level.

## Files

| File | Covers | Zoom |
|---|---|---|
| `world.pmtiles` | the whole world: countries, towns, main roads, lakes | 0–7 |
| `AL.pmtiles` … `XK.pmtiles` | one country of Europe each, cut along its border | 0–13 |
| `US-AK.pmtiles` … `US-WY.pmtiles` | one state of the USA each | 0–13 |
| `regions.json` | the catalogue: name, group, bounds and size of every file | |
| `SHA256SUMS.txt` | checksums of the archives | |

Countries are named by their ISO 3166 code. The smallest states lie in a neighbour's archive:
Andorra and Gibraltar in `ES`, Monaco in `FR`, San Marino and the Vatican in `IT`, Liechtenstein in
`CH`, Åland in `FI`, the Channel Islands and the Isle of Man in `GB`, the District of Columbia in
`US-MD`. Russia, Turkey and overseas territories are not cut. Zoom 13 is street level; a map
program stretches it further in.

## Use in OffARO

Subscribe to the shared configuration **OffARO World** (`configs/World.json` in
[OffARO/OffARO](https://github.com/OffARO/OffARO)). It lists every file with its name and place,
and the map appears as *OffARO World* among the base maps. On a phone, the pieces are downloaded
one by one under Settings → Offline maps.

The archives are also usable from any MapLibre GL JS app with the `pmtiles` protocol and a
Protomaps basemap style (layers `earth`, `water`, `landuse`, `landcover`, `roads`, `boundaries`,
`buildings`, `places`, `pois`).

## How it is made

`scripts/vector-map/build-world.sh` in the OffARO source cuts the archives with `pmtiles extract`
— borders from Natural Earth 1:10m, widened by 0.05° — and `world-config.py` writes the shared
configuration from `regions.json`.

## Licence

The map data is © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) and
available under the [Open Database License](https://opendatacommons.org/licenses/odbl/) (ODbL).
The tiles are made with the [Protomaps basemap](https://github.com/protomaps/basemaps) tools
(BSD-3-Clause). Borders used for cutting: [Natural Earth](https://www.naturalearthdata.com/)
(public domain). If you use the archives, show "© OpenStreetMap" with the map.
