# blood-geo

[![BloodPkg](https://bloodpkg.org/badge/adonm/blood-geo.svg)](https://bloodpkg.org/pkg/adonm/blood-geo/)

Pure-[Blood](https://github.com/anomalyco/blood) geospatial monorepo — **zero `unsafe`, zero FFI** (no GEOS, PROJ, GDAL, H3, libsqlite3, or libprotobuf), capability-typed across all 3 workspace packages (targets Blood `v0.0.28`).

## Packages

| Package | Path | Capabilities | Workspace Deps | Description |
|---|---|---|---|---|
| [`geo`](pkg/geo/README.md) | `pkg/geo` | `[]` | — | OGC Simple Features geometries (2D/3D `Z`/`M`/`ZM`), WKB/EWKB/WKT/GeoJSON codecs, planar & topological predicates, constructive & affine ops, STR R-Tree + SIMD `f64x4` bbox filter, pure-Blood PROJ/CRS engine, Uber H3 hexagonal index, and Mapbox Vector Tile v2.1 encoder |
| [`geoio`](pkg/geoio/README.md) | `pkg/geoio` | `.Clock, .Fs, .Random, .Stdio, .Scheduler` | `geo` | Geospatial format I/O: GeoJSON / GeoJSONSeq, FlatGeobuf v3 (ranged + Hilbert R-Tree), OGC GeoPackage 1.3.1 (`bsqlite`), ESRI Shapefile (`.shp`/`.shx`/`.dbf`/`.prj` & `.shp.zip`), KML 2.2, GPX 1.1, Cloud-Optimized GeoTIFF (COG) ranged reader/writer/warper, and GeoParquet 1.0/1.1/2.0 metadata & spatial sorting |
| [`pmtiles`](pkg/pmtiles/README.md) | `pkg/pmtiles` | `.Clock, .Fs, .Random, .Stdio, .Scheduler` | — | PMTiles v3 (in-memory & ranged cloud reads via `s3fifo`, Hilbert tile addressing, None/Gzip/Zstd) and pure-Blood MBTiles 1.3 (`bsqlite`) reader & writer |

## Usage

Depend on any subset of packages directly from this monorepo using Git subfolder paths in `package.blood` (Blood automatically resolves sibling workspace dependencies at the same tag/commit):

```blood
deps: [
    Dep { name: "geo",     source: .Git { url: "https://github.com/adonm/blood-geo.git", tag: "v0.3.0", path: "pkg/geo" } }
    Dep { name: "geoio",   source: .Git { url: "https://github.com/adonm/blood-geo.git", tag: "v0.3.0", path: "pkg/geoio" },   caps: [.Clock, .Fs, .Random, .Stdio, .Scheduler] }
    Dep { name: "pmtiles", source: .Git { url: "https://github.com/adonm/blood-geo.git", tag: "v0.3.0", path: "pkg/pmtiles" }, caps: [.Clock, .Fs, .Random, .Stdio, .Scheduler] }
]
```

Or add an individual package via the CLI:

```sh
blood pkg add --name geo     --path pkg/geo     github:adonm/blood-geo@v0.3.0
blood pkg add --name geoio   --path pkg/geoio   github:adonm/blood-geo@v0.3.0
blood pkg add --name pmtiles --path pkg/pmtiles github:adonm/blood-geo@v0.3.0
```

> **Transitive capability grants:** `geoio` and `pmtiles` depend on `s3fifo` (from [`blood-data`](https://github.com/adonm/blood-data)) and `bsqlite` (`.Blood`). If you do not also list those capability-bearing packages in your direct `deps`, Blood requires explicit `Grant` entries in your `package.blood` or `workspace.blood`:
>
> ```blood
> grants: [
>     Grant { via: ["geoio", "s3fifo"], caps: [.Clock, .Scheduler] }
>     Grant { via: ["geoio", "bsqlite"], caps: [.Clock, .Fs, .Random, .Stdio] }
> ]
> ```
>
> Running `blood pkg add` prints the exact `Grant` entries needed for any package you add.

## Development

```sh
blood pkg fetch
blood check --all-errors
blood lint pkg
blood test
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
