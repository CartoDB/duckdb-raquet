# DuckDB Raquet Extension

A DuckDB extension for working with [Raquet](https://github.com/CartoDB/raquet) raster data stored in Apache Parquet format with QUADBIN spatial indexing.

## What is Raquet?

**Raquet** is a specification created by [CARTO](https://carto.com) for storing raster data efficiently using:

- **Apache Parquet** - Columnar storage for efficient compression and query performance
- **QUADBIN** - A spatial indexing scheme encoding Web Mercator tile coordinates into 64-bit integers
- **Binary Band Data** - Pixel values stored as compressed BLOBs (gzip, JPEG, or WebP)

This extension enables DuckDB to query Raquet files directly using SQL, with functions for spatial indexing, pixel extraction, and raster analytics.

## Features

- **PostGIS-like API** - `ST_RasterValue`, `ST_RasterSummaryStats`, `ST_RegionStats`, `ST_Clip`
- **QUADBIN Functions** - Convert between tiles, cells, and geographic coordinates
- **Polygon Fill** - Fill polygons with QUADBIN cells at any resolution
- **Band Math** - `ST_NormalizedDifference`, `ST_BandMath` for spectral indices
- **Spatial Predicates** - `ST_Intersects`, `ST_Contains` for raster-vector operations
- **Time-Series Support** - CF conventions for temporal rasters (NetCDF compatible)
- **Raster Ingestion** - `read_raster()` converts GeoTIFF/NetCDF/any GDAL format to Raquet (requires GDAL)
- **Cloud-Native** - Query remote Parquet files on S3/GCS with predicate pushdown
- **Native GEOMETRY Support** - Uses DuckDB 1.5+ native GEOMETRY types
- **Interleaved Band Layout** - Band Interleaved by Pixel (BIP) format
- **Lossy Compression** - JPEG/WebP compressed tiles (up to 15x smaller files)

## Installation

### From Community Extensions (Coming with DuckDB 1.5)

```sql
INSTALL raquet FROM community;
LOAD raquet;
```

### Building from Source

**Prerequisites:** CMake 3.12+, C++17 compiler, zlib, libjpeg (optional), libwebp (optional), GDAL (optional, for `read_raster`)

```bash
git clone https://github.com/CartoDB/duckdb-raquet.git
cd duckdb-raquet
git submodule update --init --recursive
make release
make test
```

## Quick Start

```sql
LOAD raquet;

-- Read a Raquet file (metadata is propagated automatically)
SELECT * FROM read_raquet('raster.parquet') LIMIT 5;

-- Point query: get RGB values at a location
SELECT
    ST_RasterValue(block, band_1, ST_Point(-73.98, 40.75), metadata) AS red,
    ST_RasterValue(block, band_2, ST_Point(-73.98, 40.75), metadata) AS green,
    ST_RasterValue(block, band_3, ST_Point(-73.98, 40.75), metadata) AS blue
FROM read_raquet_at('imagery.parquet', -73.98, 40.75);

-- Tile statistics
SELECT
    block,
    (ST_RasterSummaryStats(band_1, metadata)).mean AS avg_value,
    (ST_RasterSummaryStats(band_1, metadata)).stddev AS std_value
FROM read_raquet('dem.parquet')
LIMIT 5;
```

### Raster Ingestion (GeoTIFF → Raquet)

```sql
LOAD raquet;

-- Convert any raster to Raquet format (requires GDAL)
COPY (SELECT * FROM read_raster('elevation.tif') ORDER BY block)
TO 'elevation.parquet' (FORMAT parquet);

-- With options: resampling, compression, zoom level
COPY (
    SELECT * FROM read_raster('satellite.tif',
        compression='gzip',
        resampling='bilinear',
        block_size=256,
        max_zoom=12
    ) ORDER BY block
) TO 'satellite.parquet' (FORMAT parquet);

-- With per-tile statistics
COPY (
    SELECT * FROM read_raster('dem.tif', statistics=true) ORDER BY block
) TO 'dem.parquet' (FORMAT parquet);
```

### Cloud-Native Queries

```sql
LOAD httpfs;
LOAD raquet;

-- Single point extraction from GCS (downloads only the needed tile, ~2KB)
SELECT
    ST_RasterValue(block, band_1, ST_Point(33.5, 16.85), metadata) AS red,
    ST_RasterValue(block, band_2, ST_Point(33.5, 16.85), metadata) AS green,
    ST_RasterValue(block, band_3, ST_Point(33.5, 16.85), metadata) AS blue
FROM read_raquet_at('https://storage.googleapis.com/carto-public-resources-raquet-data/TCI.parquet', 33.5, 16.85);
```

## Function Reference

### ST_* Functions (Public API)

These are the primary functions for working with raster data.

#### Table Macros

| Function | Description |
|----------|-------------|
| `ST_Raster(tbl)` | Read raster data from an iceberg/table |
| `ST_Raster(tbl, geometry)` | Spatial filter with auto-detected resolution |
| `ST_Raster(tbl, geometry, resolution)` | Spatial filter with explicit resolution |
| `ST_RasterAt(tbl, point)` | Point query from table (auto resolution) |
| `ST_RasterAt(tbl, lon, lat)` | Point query from table with lon/lat |
| `ST_RasterAt(tbl, lon, lat, resolution)` | Point query with explicit resolution |

#### Pixel Value Extraction

| Function | Description | Return |
|----------|-------------|--------|
| `ST_RasterValue(block, band, point, metadata)` | Get pixel value at point | `DOUBLE` |
| `ST_RasterValue(block, band, point, metadata, band_name)` | Get pixel by band name (multi-band) | `DOUBLE` |

#### Tile Statistics

| Function | Description | Return |
|----------|-------------|--------|
| `ST_RasterSummaryStats(band, metadata)` | Summary statistics (auto nodata from metadata) | `STRUCT(count, sum, mean, min, max, stddev)` |
| `ST_RasterSummaryStats(band, metadata, nodata)` | Summary statistics with explicit nodata | `STRUCT(count, sum, mean, min, max, stddev)` |

#### Region Statistics (Aggregate)

| Function | Description | Return |
|----------|-------------|--------|
| `ST_RegionStats(band, block, region, metadata)` | Stats for pixels within geometry | `STRUCT(count, sum, mean, min, max, stddev)` |
| `ST_RegionStats(band, block, region, metadata, nodata)` | With nodata filtering | `STRUCT(...)` |
| `ST_RegionStats(band, block, region, metadata, resolution)` | With explicit resolution | `STRUCT(...)` |
| `ST_RegionStats(band, block, region, metadata, nodata, resolution)` | Full variant | `STRUCT(...)` |

#### Clipping

| Function | Description | Return |
|----------|-------------|--------|
| `ST_Clip(band, block, geometry, metadata)` | Extract pixels within geometry | `DOUBLE[]` |
| `ST_Clip(band, block, geometry, metadata, nodata)` | Clip with nodata filtering | `DOUBLE[]` |
| `ST_ClipMask(band, block, geometry, metadata, nodata)` | Full tile, outside set to nodata | `DOUBLE[]` |

#### Band Math

| Function | Description | Return |
|----------|-------------|--------|
| `ST_NormalizedDifference(band1, band2, metadata)` | (b1-b2)/(b1+b2) per pixel | `DOUBLE[]` |
| `ST_NormalizedDifference(band1, band2, metadata, nodata)` | With nodata handling | `DOUBLE[]` |
| `ST_BandMath(band1, band2, operation, metadata)` | Generic: add, subtract, multiply, divide | `DOUBLE[]` |
| `ST_NormalizedDifferenceStats(band1, band2, metadata)` | Stats of normalized difference | `STRUCT(...)` |

#### Spatial Predicates

| Function | Description | Return |
|----------|-------------|--------|
| `ST_Intersects(block, geometry)` | Tile intersects geometry bbox | `BOOLEAN` |
| `ST_Contains(geometry, block)` | Geometry fully contains tile | `BOOLEAN` |

#### Geometry Helpers

| Function | Description | Return |
|----------|-------------|--------|
| `ST_Point(lon, lat)` | Create POINT geometry | `GEOMETRY` |
| `ST_X(geometry)` | Extract longitude from point | `DOUBLE` |
| `ST_Y(geometry)` | Extract latitude from point | `DOUBLE` |
| `ST_GeomFromQuadbin(cell)` | Convert cell to GEOMETRY polygon | `GEOMETRY` |
| `ST_Band(metadata, band_name)` | Get band index by name | `INTEGER` |

### QUADBIN Functions

| Function | Description | Return |
|----------|-------------|--------|
| `quadbin_from_tile(x, y, z)` | Tile coordinates to QUADBIN | `UBIGINT` |
| `quadbin_to_tile(cell)` | QUADBIN to tile coordinates | `STRUCT(x, y, z)` |
| `quadbin_from_lonlat(lon, lat, resolution)` | Lon/lat to QUADBIN cell | `UBIGINT` |
| `quadbin_to_lonlat(cell)` | Cell center as lon/lat | `STRUCT(lon, lat)` |
| `quadbin_resolution(cell)` | Get resolution level | `INTEGER` |
| `quadbin_to_bbox(cell)` | Bounding box of cell | `STRUCT(...)` |
| `quadbin_pixel_xy(lon, lat, res, tile_size)` | Pixel coordinates within tile | `STRUCT(pixel_x, pixel_y)` |
| `quadbin_to_parent(cell)` | Parent cell (resolution - 1) | `UBIGINT` |
| `quadbin_to_parent(cell, resolution)` | Parent at specific resolution | `UBIGINT` |
| `quadbin_to_children(cell)` | 4 children at resolution + 1 | `LIST(UBIGINT)` |
| `quadbin_to_children(cell, resolution)` | Children at specific resolution | `LIST(UBIGINT)` |
| `quadbin_sibling(cell)` | Sibling cells (same parent) | `LIST(UBIGINT)` |
| `quadbin_kring(cell, k)` | Cells within k distance | `LIST(UBIGINT)` |
| `QUADBIN_POLYFILL(geometry, resolution)` | Fill geometry with cells | `LIST(UBIGINT)` |
| `QUADBIN_POLYFILL(geometry, resolution, mode)` | Fill with mode: center/intersects/contains | `LIST(UBIGINT)` |
| `quadbin_to_wkt(cell)` | Cell as WKT POLYGON | `VARCHAR` |
| `quadbin_to_geojson(cell)` | Cell as GeoJSON | `VARCHAR` |

### read_raquet* Functions (File I/O)

| Function | Description |
|----------|-------------|
| `read_raquet(file)` | Read all data rows (metadata propagated) |
| `read_raquet(file, geometry)` | Spatial filter with auto resolution |
| `read_raquet(file, geometry, resolution)` | Spatial filter with explicit resolution |
| `read_raquet_at(file, point)` | Point query (auto resolution) |
| `read_raquet_at(file, lon, lat)` | Point query with lon/lat |
| `read_raquet_at(file, lon, lat, resolution)` | Point query with explicit resolution |
| `read_raquet_metadata(file)` | Read metadata row only |

### read_raster (Raster Ingestion — requires GDAL)

Converts any GDAL-supported raster format (GeoTIFF, NetCDF, COG, etc.) into a Raquet table.
Handles CRS reprojection to Web Mercator, tiling, band compression, and overview pyramid generation.

```sql
SELECT * FROM read_raster(file, [named parameters...])
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `file` | `VARCHAR` | (required) | Path to raster file |
| `compression` | `VARCHAR` | `'gzip'` | Band compression: `gzip`, `jpeg`, `webp`, `none` |
| `resampling` | `VARCHAR` | `'nearest'` | Resampling: `nearest`, `bilinear`, `cubic`, `cubicspline`, `lanczos`, `average`, `mode`, `max`, `min`, `med`, `q1`, `q3`, `sum`, `rms` |
| `block_size` | `INTEGER` | `256` | Tile size in pixels: `256`, `512`, or `1024` |
| `max_zoom` | `INTEGER` | auto | Maximum zoom level (auto-detected from resolution) |
| `min_zoom` | `INTEGER` | auto | Minimum zoom level for overview pyramid |
| `overviews` | `VARCHAR` | `'auto'` | Overview mode: `auto` (full pyramid) or `none` (native zoom only) |
| `band_layout` | `VARCHAR` | `'sequential'` | Band layout: `sequential` or `interleaved` |
| `quality` | `INTEGER` | `85` | Compression quality for JPEG/WebP (1-100) |
| `statistics` | `BOOLEAN` | `false` | Compute per-tile statistics (count, min, max, sum, mean, stddev) |
| `zoom_strategy` | `VARCHAR` | `'auto'` | Zoom selection: `auto` (round), `lower` (floor, coarser), `upper` (ceil, finer) |
| `format` | `VARCHAR` | `'v0.5.0'` | Metadata format: `'v0.5.0'` (spec) or `'v0'` (legacy v0.1.0 shape, drop-in compatible with Python `raster-loader 0.9.1` output — adds `quantiles`, `top_values`, per-band `nodata`, `stats.version` over the bare v0.1.0 spec) |
| `approx` | `BOOLEAN` | `true` | Use GDAL's `approxOK=TRUE` overview-based statistics for the basic per-band stats (fast). Set `false` for an exact full-resolution scan. The flag also controls whether `quantiles` and `top_values` are computed from a 1000-pixel sample (approx) or from a full-band histogram (exact). Honoured by both `'v0'` and `'v0.5.0'` output formats |
| `bands` | `VARCHAR` | `'all'` | Source-band filter: `'all'` (every source band, in source order) or a comma-separated list of 1-based source-band indices, e.g. `'2'`, `'2,4,5'`, `'5,2'` (reordering allowed). Output schema is dense `band_1..band_N` regardless of source indices; the source mapping is preserved in `metadata.bands[i].source_band`. |
| `sparsity_probe` | `VARCHAR` | `'auto'` | Pre-warp empty-tile detection: `'auto'`, `'on'`, `'off'`. Auto enables the IO probe when bind-time stats show `max(valid_percent across selected bands) < 95%`. `'off'` disables both the geometric pre-check and the IO probe (pre-fix path). On globe-extent rasters with sparse coverage, the probe avoids decompressing thousands of empty tiles before the warp. |
| `sparsity_probe_size` | `INTEGER` | `32` | Mask buffer dimension (NxN) for the IO probe. Min 4, capped at `block_size`. Smaller values (e.g. 8) are faster but on sparse rasters whose source overviews were built with `gdaladdo -r nearest` they can produce false-positive empty (nearest-resampled overview pixels lose sparse signal). 32 is the empirically-validated balance. |

**Output columns:** `block` (UBIGINT), `metadata` (VARCHAR), `band_1` ... `band_N` (BLOB).
When `statistics=true`, adds `band_N_count`, `band_N_min`, `band_N_max`, `band_N_sum`, `band_N_mean`, `band_N_stddev` columns.
When `bands` is used, `N` equals the number of selected bands and the schema is renumbered dense from `band_1` (source-band indices live in metadata, not in column names).

**NetCDF time dimension:** When reading NetCDF files with CF time metadata, the time dimension info
(`cf:units`, `cf:calendar`) is automatically included in the output metadata JSON.

**Parallelism:** Both the native-zoom and overview-pyramid phases run in parallel. Each thread opens
its own per-thread GDAL handle and pulls work off a shared atomic queue. Phase 2 (overview tiles)
publishes a staged result queue when the last worker finishes warping, so partial-chunk emission
across `Execute` calls is safe.

**Debug timing:** set the env var `RAQUET_DEBUG_TIMING=1` (any non-empty value) to emit
`[raquet-phase] phaseN @ Xs (...)` markers on stderr at every Phase 1 / Phase 2 / Phase 3
transition. Useful for diagnosing slow conversions; off by default. See the in-source comment block
above `ReadRasterGlobalState` (or `CLAUDE.md`) for the full state-machine semantics.

**Typical workflow:**
```sql
-- Convert and write to Parquet (ORDER BY block for optimal spatial queries)
COPY (SELECT * FROM read_raster('input.tif') ORDER BY block)
TO 'output.parquet' (FORMAT parquet);

-- Then query with read_raquet
SELECT ST_RasterValue(block, band_1, ST_Point(lon, lat), metadata)
FROM read_raquet('output.parquet');
```

**Large inputs (memory):** raquet rows are large (a 256×256 float32 tile is 256 KiB with
`compression='none'`), so a conversion's memory use is dominated by how the output is buffered:

- **Always set `ROW_GROUP_SIZE_BYTES` on the `COPY`.** With the default row group size
  (122,880 rows) the Parquet writer holds the whole file in memory before writing it.
  `ROW_GROUP_SIZE_BYTES` splits row groups at row granularity, also after an `ORDER BY`
  (`ROW_GROUP_SIZE_BYTES 1` writes one tile per row group). The row-count `ROW_GROUP_SIZE`
  is only checked between chunks; `read_raster` emits chunks of at most ~256 KiB of tile
  data, so it takes effect at that granularity on `read_raster` output, but not after an
  `ORDER BY`, which re-chunks rows into 2,048-row chunks.
- **`ORDER BY block` sorts the whole output in memory.** On DuckDB 2.0 this runs out of memory
  for large inputs, even with `temp_directory` set. When the output approaches the available
  memory, write it without `ORDER BY`. Unsorted files are valid raquet; their row groups span
  wider `block` ranges, so keep the row groups small (`ROW_GROUP_SIZE_BYTES`) to keep pruning
  by `block` effective.
- **GDAL's block cache is not counted in `memory_limit`.** Its default size is a share of
  system RAM, and with many threads it can exceed DuckDB's own usage. Cap it with the
  `GDAL_CACHEMAX` environment variable (in MB) if the process must fit a hard budget, at the
  cost of speed.

Measured on DuckDB 2.0.0, a 4°×4° mosaic of 16 Copernicus GLO-30 tiles (14,400×14,400 float32,
830 MB raw, 3,757 tiles at `max_zoom=12`, `compression='none'`), `threads=8`,
`preserve_insertion_order=false`, `memory_limit='1.5GB'`:

| `COPY` | result | wall | peak RSS |
|---|---|---|---|
| `ORDER BY block` (with or without `temp_directory`) | out of memory | | |
| no options | out of memory | | |
| `(FORMAT parquet, ROW_GROUP_SIZE_BYTES '64MB')` | ✅ 16 row groups | 22 s | 4.0 GB |
| same, with `GDAL_CACHEMAX=128` | ✅ | 43 s | 1.8 GB |

```sql
-- Run with GDAL_CACHEMAX=128 in the environment to keep GDAL's cache within budget
SET memory_limit = '1.5GB';
SET preserve_insertion_order = false;
COPY (SELECT * FROM read_raster('mosaic.vrt', compression='none', max_zoom=12))
TO 'mosaic.parquet' (FORMAT parquet, ROW_GROUP_SIZE_BYTES '64MB');
```

**Sparse multi-band rasters (recommended workflow):** for rasters where some bands are
much sparser than others (e.g. one band has 0.5% valid pixels, another has 60%), filter
to the meaningful bands with `bands=` to skip the heavy ones. For very large multi-band
rasters that exceed available memory when converting all bands together, convert each
band separately with `bands='1'`, `bands='2'`, ... then stitch the per-band raquets
together with `raquet_stack_bands` (see below).
```sql
-- Convert only bands 2, 4, 5 (skip the all-nearly-empty bands 1, 3)
COPY (
    SELECT * FROM read_raster('input.tif',
        bands='2,4,5',
        sparsity_probe='auto',
        block_size=512)
) TO 'output.parquet' (FORMAT parquet);
```

### raquet_stack_bands (Combine single-band raquets into a multi-band raquet)

> Formerly `raquet_merge_bands`, which has been removed: rename calls to `raquet_stack_bands`,
> which takes the same arguments and returns the same output.
> It stacks bands of the **same area**; it does not mosaic different areas.

Joins a list of single-band raquet parquet files into one multi-band raquet, by `block`.
The output schema is dense `band_1..band_N` in the order the inputs are passed; the merged
metadata composes per-band stats/nodata from each input and renumbers `name` and
`source_band` to match the output position.

```sql
SELECT * FROM raquet_stack_bands(LIST<VARCHAR>)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| (positional) | `LIST<VARCHAR>` | List of paths to single-band raquet parquet files. The order of the list determines the output band order (`inputs[0]` → `band_1`, `inputs[1]` → `band_2`, ...). Each input must contain exactly one band column named `band_1`. |

**Validated at bind time across inputs** (mismatch raises `InvalidInputException`):
`compression`, `crs`, `block_width`, `block_height`, `min_zoom`, `max_zoom`, `bounds`,
`width`, `height`, and `bands[0].type`. Each input must be single-band; multi-band
inputs are rejected with a clear error. Per-band fields (stats, colorinterp, colortable,
nodata, description) are propagated from each input into the merged `bands[i]`.

**Output:**
- `block` (UBIGINT), `metadata` (VARCHAR), `band_1` ... `band_N` (BLOB) — same shape as `read_raster()` output, ready for `COPY ... TO 'merged.parquet'` or direct `read_raquet()`.
- The metadata row at `block=0` carries the merged metadata in the same format as the inputs (v0.1.0 inputs produce a v0.1.0 merged metadata; v0.5.0 inputs produce a v0.5.0 merged metadata). `num_blocks` is recomputed as the count of distinct block IDs in the union of all inputs' data rows.

**How the join works:** an internal DuckDB connection runs a parallel hash-join across the inputs on the `block` column (full outer over the data rows of every input). Tiles where only a subset of inputs had data emit `NULL` BLOBs in the columns whose input lacked that block.

**Typical workflow:**
```sql
-- 1. Convert each band separately (memory-efficient for huge multi-band rasters)
COPY (SELECT * FROM read_raster('big.tif', bands='1', block_size=512))
  TO 'b1.parquet' (FORMAT parquet);
COPY (SELECT * FROM read_raster('big.tif', bands='2', block_size=512))
  TO 'b2.parquet' (FORMAT parquet);
COPY (SELECT * FROM read_raster('big.tif', bands='3', block_size=512))
  TO 'b3.parquet' (FORMAT parquet);

-- 2. Merge the per-band parquets (fast — pure metadata + parallel hash join)
COPY (
    SELECT * FROM raquet_stack_bands(['b1.parquet', 'b2.parquet', 'b3.parquet'])
) TO 'merged.parquet' (FORMAT parquet);

-- 3. Drop a band, reorder, or pick a subset — just change the input list
COPY (
    SELECT * FROM raquet_stack_bands(['b2.parquet', 'b3.parquet'])
) TO 'merged_no_b1.parquet' (FORMAT parquet);
```

**Notes:**
- `source_band` in the output metadata always equals the output position (`i+1`); the *original* source-band index from each input is overwritten on merge. If you need to preserve the original mapping, record it externally before merging.
- `raquet_stack_bands` does not re-run sparsity filtering — the input rows are taken as-is. If an input contains tiles that are entirely nodata for that band, those tiles will appear in the merged output (with non-null BLOBs) unless filtering happened during the per-band `read_raster` step.

### Validation

| Function | Description | Return |
|----------|-------------|--------|
| `raquet_validate_metadata(json)` | Validate raquet metadata JSON | `STRUCT(is_valid, errors, warnings, num_blocks, num_bands, zoom_range)` |

Validates metadata structure: file_format, compression, tiling scheme, zoom ranges, band types.

```sql
-- Validate a raquet file's metadata
SELECT raquet_validate_metadata(metadata) FROM read_raquet_metadata('file.parquet');
```

### Advanced / Internal Functions

These are lower-level functions for specialized workflows.

| Function | Description | Return |
|----------|-------------|--------|
| `raquet_pixel(band, dtype, x, y, width, compression)` | Pixel by x,y with explicit params | `DOUBLE` |
| `raquet_pixel(band, metadata, x, y)` | Pixel by x,y with metadata | `DOUBLE` |
| `raquet_pixel(band, metadata, band_index, x, y)` | Multi-band pixel by index | `DOUBLE` |
| `raquet_decode_band(band, dtype, w, h, compression)` | Decode entire band | `DOUBLE[]` |
| `raquet_pixel_interleaved(pixels, metadata, band_idx, x, y)` | Interleaved layout pixel | `DOUBLE` |
| `raquet_parse_metadata(json)` | Parse metadata JSON | `STRUCT(...)` |
| `ST_RasterSummaryStats(band, dtype, w, h, compression)` | Stats with explicit params | `STRUCT(...)` |
| `ST_RasterSummaryStats(band, dtype, w, h, compression, nodata)` | Stats with explicit params + nodata | `STRUCT(...)` |

## Usage Examples

### Point Queries (Single Location)

```sql
LOAD raquet;

-- Simplest form: get all bands at a point
SELECT
    ST_RasterValue(block, band_1, ST_Point(33.5, 16.85), metadata) AS red,
    ST_RasterValue(block, band_2, ST_Point(33.5, 16.85), metadata) AS green,
    ST_RasterValue(block, band_3, ST_Point(33.5, 16.85), metadata) AS blue
FROM read_raquet_at('imagery.parquet', 33.5, 16.85);

-- Using lon/lat directly in read_raquet_at
SELECT *
FROM read_raquet_at('dem.parquet', -73.98, 40.75);
```

### Spatial Filtering (Regions)

```sql
LOAD raquet;

-- Read tiles within a polygon
SELECT count(*) AS tile_count
FROM read_raquet(
    'dem.parquet',
    'POLYGON((-74.1 40.6, -73.8 40.6, -73.8 40.9, -74.1 40.9, -74.1 40.6))'::GEOMETRY
);

-- Region statistics across tiles within a polygon
SELECT (ST_RegionStats(
    band_1, block,
    'POLYGON((-74.1 40.6, -73.8 40.6, -73.8 40.9, -74.1 40.9, -74.1 40.6))'::GEOMETRY,
    metadata
)).*
FROM read_raquet('dem.parquet');
```

### Tile Statistics

```sql
LOAD raquet;

-- Statistics per tile (auto nodata from metadata)
SELECT
    block,
    (ST_RasterSummaryStats(band_1, metadata)).mean AS avg_elevation,
    (ST_RasterSummaryStats(band_1, metadata)).stddev AS elevation_std
FROM read_raquet('dem.parquet')
LIMIT 10;

-- Override nodata value
SELECT
    block,
    (ST_RasterSummaryStats(band_1, metadata, -9999.0)).mean AS avg_temp
FROM read_raquet('temperature.parquet')
LIMIT 10;
```

### Band Math (Vegetation Indices)

```sql
LOAD raquet;

-- NDVI: (NIR - Red) / (NIR + Red)
SELECT
    block,
    ST_NormalizedDifference(band_4, band_3, metadata) AS ndvi_values
FROM read_raquet('satellite.parquet')
LIMIT 1;

-- Get NDVI statistics directly
SELECT
    block,
    (ST_NormalizedDifferenceStats(band_4, band_3, metadata)).*
FROM read_raquet('satellite.parquet')
LIMIT 5;
```

### Clipping

```sql
LOAD raquet;

-- Extract pixel values within a polygon
SELECT
    block,
    ST_Clip(band_1, block,
        'POLYGON((-74.0 40.7, -73.9 40.7, -73.9 40.8, -74.0 40.8, -74.0 40.7))'::GEOMETRY,
        metadata
    ) AS clipped_values
FROM read_raquet('dem.parquet');

-- Full tile with outside pixels masked to nodata
SELECT ST_ClipMask(band_1, block, clip_geom, metadata, -9999.0) AS masked_tile
FROM read_raquet('raster.parquet');
```

### Iceberg / Table Queries

```sql
LOAD raquet;

-- Read from an iceberg table
SELECT * FROM ST_Raster('catalog.schema.raster_table') LIMIT 5;

-- Point query on a table
SELECT
    ST_RasterValue(block, band_1, ST_Point(-3.7, 40.4), metadata) AS value
FROM ST_RasterAt('catalog.schema.raster_table', -3.7, 40.4);

-- Spatial filter on a table
SELECT count(*) AS tiles
FROM ST_Raster(
    'catalog.schema.raster_table',
    'POLYGON((-4 40, -3 40, -3 41, -4 41, -4 40))'::GEOMETRY
);
```

### Writing Files for Iceberg and Remote Point Lookups

When a raquet file is read remotely by point (an Iceberg table, or Parquet over HTTP), the
file layout decides how much a query downloads: a reader fetches whole row groups, so a file
with one huge row group downloads entirely for a single pixel.

```sql
SET preserve_insertion_order = false;
COPY (
    SELECT block::BIGINT AS block, * EXCLUDE (block)
    FROM read_raster('dem.tif', compression='none')
    ORDER BY block
) TO 'dem.parquet' (FORMAT parquet, ROW_GROUP_SIZE_BYTES 1);
```

- **One tile per row group, in `block` order:** `ROW_GROUP_SIZE_BYTES 1` closes a row group
  after every row, whatever the tile size, also after the `ORDER BY`. Use a larger value
  (e.g. `'1MB'`) for a few tiles per row group. The row-count `ROW_GROUP_SIZE` is not a
  substitute here: after an `ORDER BY` it is only checked between 2,048-row chunks.
- **Inputs too large to sort:** drop the `ORDER BY` (see "Large inputs" under
  `read_raster`). With one tile per row group, each row group's `block` min/max statistics
  hold a single value, so readers still skip row groups exactly, whatever the row order.
- **Signed `block` (`BIGINT`):** Iceberg has no unsigned types. QUADBIN cell ids fit in a
  signed 64-bit integer, so the cast above is lossless. `read_raquet`, `read_raquet_at`,
  `ST_Raster` and `ST_RasterAt` accept a signed `block` column; scalar functions take
  `UBIGINT`, so pass them `block::UBIGINT` (e.g.
  `ST_RasterValue(block::UBIGINT, band_1, point, metadata)`).
- **`compression='none'` for point lookups:** a point read then needs no tile decode, and
  Parquet's own page compression still applies to the column. On a Copernicus GLO-30 tile
  (192 tiles), `compression='none'` gives a 44.6 MB file against 33.8 MB with gzip tiles,
  and 100,000 `ST_RasterValue` lookups take 0.06 s against 1–27 s.
- **Smaller data types:** if the values allow it, convert the source to a smaller type first
  (e.g. `gdal_translate -ot Int16` for an integer DEM); `read_raster` keeps the source type.
- **Footer size:** DuckDB writes min/max statistics for every column, including truncated
  1 KiB prefixes of the band BLOBs, and has no option to disable them per column. With one
  tile per row group the footer takes ~1.2 KB per row group (~1.8 KB with
  `statistics=true`). A writer that can restrict statistics to `block` (e.g. pyarrow's
  `write_statistics=['block']`) produces a much smaller footer.

For batches of points, store them sorted by `block` before calling `ST_RasterValue`: it
decodes each tile once per chunk of rows, so points grouped by tile are decoded together.

```sql
CREATE TABLE points_by_block AS
SELECT *, quadbin_from_lonlat(lon, lat, 12) AS blk FROM points ORDER BY blk;

SELECT p.id, ST_RasterValue(r.block::UBIGINT, r.band_1, p.geom, r.metadata) AS value
FROM points_by_block p
JOIN read_raquet('dem.parquet') r ON r.block = p.blk;
```

### Time-Series Rasters

```sql
LOAD raquet;

-- Explore time-series structure
SELECT
    COUNT(*) as total_rows,
    COUNT(DISTINCT block) as tiles,
    MIN(time_ts) as earliest,
    MAX(time_ts) as latest
FROM read_raquet('cfsr_sst.parquet');

-- Filter by year
SELECT
    time_ts,
    (ST_RasterSummaryStats(band_1, metadata, -999000000.0)).mean AS sst
FROM read_raquet('cfsr_sst.parquet')
WHERE YEAR(time_ts) = 2010
ORDER BY time_ts
LIMIT 5;

-- Decadal averages
SELECT
    (YEAR(time_ts) / 10) * 10 AS decade,
    AVG((ST_RasterSummaryStats(band_1, metadata, -999000000.0)).mean) AS avg_sst
FROM read_raquet('cfsr_sst.parquet')
GROUP BY (YEAR(time_ts) / 10) * 10
ORDER BY decade;
```

### QUADBIN Spatial Indexing

```sql
LOAD raquet;

-- Tile coordinates to QUADBIN
SELECT quadbin_from_tile(4096, 2048, 13);

-- Lon/lat to QUADBIN cell
SELECT quadbin_from_lonlat(-73.98, 40.75, 13);

-- Get cell properties
SELECT
    quadbin_resolution(5234261499580514304) AS zoom,
    (quadbin_to_lonlat(5234261499580514304)).* AS center,
    (quadbin_to_bbox(5234261499580514304)).* AS bbox;

-- Fill polygon with cells
SELECT unnest(QUADBIN_POLYFILL(
    'POLYGON((-74.1 40.6, -73.8 40.6, -73.8 40.9, -74.1 40.9, -74.1 40.6))'::GEOMETRY,
    10
)) AS cell;
```

## Raquet File Format

A Raquet file is a Parquet file with specific conventions:

### Schema

| Column | Type | Description |
|--------|------|-------------|
| `block` | `UBIGINT` | QUADBIN cell ID (0 for metadata row) |
| `band_1`, `band_2`, ... | `BLOB` | Pixel data per band (sequential layout) |
| `pixels` | `BLOB` | All bands interleaved (interleaved layout) |
| `metadata` | `VARCHAR` | JSON metadata (only where block=0) |
| `time_cf` | `DOUBLE` | CF numeric time value (time-series only) |
| `time_ts` | `TIMESTAMP` | Derived timestamp (time-series only) |

### Metadata JSON

```json
{
  "file_format": "raquet",
  "version": "0.5.0",
  "compression": "gzip",
  "compression_quality": 85,
  "band_layout": "interleaved",
  "crs": "EPSG:3857",
  "bounds": [-180, -85.05, 180, 85.05],
  "bounds_crs": "EPSG:4326",
  "width": 64293,
  "height": 86760,
  "tiling": {
    "block_width": 256,
    "block_height": 256,
    "min_zoom": 0,
    "max_zoom": 15,
    "scheme": "quadbin"
  },
  "bands": [
    {"name": "red", "type": "uint8",
     "STATISTICS_MINIMUM": 0, "STATISTICS_MAXIMUM": 255,
     "STATISTICS_MEAN": 127.5, "STATISTICS_STDDEV": 50.0,
     "STATISTICS_VALID_PERCENT": 100.0},
    {"name": "green", "type": "uint8"},
    {"name": "blue", "type": "uint8", "nodata": 0,
     "colorinterp": "blue",
     "colortable": {"0": [0,0,0,0], "1": [0,0,255,255]}}
  ]
}
```

### Supported Data Types

`uint8`, `int8`, `uint16`, `int16`, `uint32`, `int32`, `uint64`, `int64`, `float32`, `float64`

## Coordinate System

This extension works with **Web Mercator (EPSG:3857)** tiled rasters. User queries use **WGS84 lon/lat (EPSG:4326)** which are converted internally.

## Performance

DuckDB Raquet provides **10-100x improvements** for analytical raster workloads versus PostGIS Raster:

| Operation | DuckDB Raquet | PostGIS Raster | Speedup |
|-----------|---------------|----------------|---------|
| Single point extraction | 0.030s | 0.048s | 1.6x |
| All tiles statistics | 0.15s | 2.2s | **14.6x** |
| Band math (NDVI) | 0.69s | 72.6s | **105x** |
| Spatial filter + stats | 0.06s | 0.41s | **6.8x** |

See [docs/PERFORMANCE_COMPARISON.md](docs/PERFORMANCE_COMPARISON.md) for full benchmarks.

## Sample Data

| File | Description | Size |
|------|-------------|------|
| [TCI.parquet](https://storage.googleapis.com/sdsc_demo25/TCI.parquet) | Sentinel-2 True Color (3 bands, uint8) | 261 MB |
| [riyadh.parquet](https://storage.googleapis.com/bq_ee_exports/raquet-test/riyadh.parquet) | Satellite imagery (3 bands, uint16) | 809 MB |
| [naip_test.parquet](https://storage.googleapis.com/bq_ee_exports/raquet-test/naip_test.parquet) | NAIP aerial imagery (3 bands, uint8) | 380 MB |

## Dependencies

- **DuckDB 1.5+** - Core database engine
- **zlib** - For gzip compression/decompression
- **libjpeg** (optional) - For JPEG lossy compression
- **libwebp** (optional) - For WebP lossy compression
- **GDAL** (optional) - For `read_raster()` raster ingestion (CRS reprojection, format support)

## License

Apache 2.0

## Related Projects

- [Raquet Specification](https://github.com/CartoDB/raquet)
- [DuckDB](https://duckdb.org)
- [DuckDB Spatial](https://github.com/duckdb/duckdb-spatial)
- [CARTO Analytics Toolbox](https://docs.carto.com/data-and-analysis/analytics-toolbox-for-bigquery/sql-reference/raster)
