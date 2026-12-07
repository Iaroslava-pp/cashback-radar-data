# City catalogs

The client reads `city-catalog.json` and discovers the available cities from its entries. Each entry identifies a versioned JSON file alongside the catalog and includes its SHA-256, byte length and point count. Publish new package files before listing them in the catalog. Keep existing versioned files available for clients that have already read the previous catalog.

The optional `bounds` field describes the rectangular coverage of the published points for on-device city detection. The four values are the minimum and maximum latitude and longitude in the matching package. They describe the coverage of the data. The Android client can compare a position locally before the full package is installed.

The Novosibirsk and Voronezh packages contain data © OpenStreetMap contributors. The database is available under the Open Database License (ODbL) 1.0. [OpenStreetMap attribution](https://www.openstreetmap.org/copyright) · [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)
