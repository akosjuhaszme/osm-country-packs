# OSM country packs

Offline street maps as **one file per country**, made from [OpenStreetMap](https://www.openstreetmap.org)
data and rebuilt every month. Free to use in any app: no key, no server, no account.

They were made for [OpenBerry Maps](https://github.com/akosjuhaszme/openberry-maps), a navigation app
for BlackBerry 10 phones, but the format is a standard one.

## Download

All files are on the [**packs** release](https://github.com/akosjuhaszme/osm-country-packs/releases/tag/packs).
Apps should read the list first:

```
https://github.com/akosjuhaszme/osm-country-packs/releases/download/packs/maps.json
```

```json
{
 "format": 1,
 "maps": [
  { "id": "hungary", "country": "HU",
    "names": { "en": "Hungary", "hu": "Magyarország", "it": "Ungheria" },
    "date": "20261229", "file": "hungary.pmtiles",
    "url": "https://github.com/…/hungary.pmtiles", "size": 489178166, "sha256": "…" }
 ]
}
```

GitHub answers HTTP range requests, so a download can be resumed. The files are replaced in place
every month: check the SHA-256, and read `maps.json` again when it does not match.

## What is in a pack

- [PMTiles v3](https://github.com/protomaps/PMTiles) with gzipped Mapbox vector tiles, zoom 0 to 15.
  A country that would pass the 2 GiB limit of a release file stops at zoom 14.
- The country plus a margin of a few kilometres. Low zoom tiles also show what is around it.
- Layers of the [Protomaps basemap](https://docs.protomaps.com/basemaps/layers), slimmed by
  [`tools/slim.py`](tools/slim.py), which removes about a third:

| Layer | Geometry | Properties |
|---|---|---|
| `earth` | polygon | |
| `landuse` | polygon | `kind` |
| `water` | polygon, line, point | `kind`, `name` |
| `buildings` | polygon; point = address | `addr_housenumber` (points) |
| `boundaries` | line | `kind` (`country`, `region`) |
| `roads` | line | `kind`, `kind_detail`, `name`, `ref`, `oneway`, `is_tunnel`, `is_bridge` |
| `places` | point | `kind`, `kind_detail`, `name`, `population_rank`, `capital` |
| `pois` | point | `kind`, `name`, `min_zoom` |

Names are the local ones. There is no routing graph and no search index in the files.

[pmtiles.io](https://pmtiles.io) shows the contents of a downloaded file in the browser.

## Speed cameras

`cameras-hu.csv` lists the fixed speed cameras of Hungary in OpenStreetMap, one per line:
`latitude;longitude;heading of the watched traffic;speed limit`, the last two may be empty.
Some countries forbid drivers to use such warnings. Check the law where you drive.

## Another country

[Open an issue](https://github.com/akosjuhaszme/osm-country-packs/issues/new?template=country.md), or send a
pull request with one more line in [`regions.json`](regions.json) (`iso3` is the three-letter country code).

## Build it yourself

[`build.yml`](.github/workflows/build.yml) is the whole recipe: `pmtiles extract` cuts the country out of the
[Protomaps](https://protomaps.com) daily build without downloading the planet, `tools/slim.py` slims it.
Please don't hotlink or mass-download the Protomaps builds.

## License

- **Map packs and camera lists**: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright),
  [Open Database License](https://opendatacommons.org/licenses/odbl/1-0/). An app that shows them must
  visibly credit "© OpenStreetMap contributors". Tiles are cut from the Protomaps basemap; country
  outlines and names come from [Natural Earth](https://www.naturalearthdata.com) (public domain).
- **Scripts in this repository**: MIT, see [`LICENSE`](LICENSE).

No warranty: the data can be wrong or out of date.
