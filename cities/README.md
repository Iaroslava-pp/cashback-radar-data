# City catalogs

The client reads `city-catalog.json` and discovers the available cities from its entries. Each entry identifies a versioned JSON file alongside the catalog and includes its SHA-256, byte length and point count. Publish new package files before listing them in the catalog. Keep existing versioned files available for clients that have already read the previous catalog.

The optional `bounds` field describes the rectangular coverage of the published points for on-device city detection. The four values are the minimum and maximum latitude and longitude in the matching package. They describe the coverage of the data. The Android client can compare a position locally before the full package is installed.

The Novosibirsk, Voronezh and Moscow packages contain data © OpenStreetMap contributors. The database is available under the Open Database License (ODbL) 1.0. [OpenStreetMap attribution](https://www.openstreetmap.org/copyright) · [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)

## Moscow v1

The package covers the [administrative boundary of Moscow](https://www.openstreetmap.org/relation/102269) (RU-MOW), including Zelenograd and New Moscow. The [Geofabrik Central Federal District extract](https://download.geofabrik.de/russia/central-fed-district-latest.osm.pbf) was dated 2026-12-23 21:21:27 UTC (SHA-256 `2b16b85424c815bddee7889b6b68bf4380da0cf07bcaabea34ba601767c141c6`). The download URL tracks the latest snapshot.

Osmium 1.18.0 extracted the area with `-b 36.75,55.1,38.05,56.06` before the city importer applied relation 102269 and the purchase location filters.
