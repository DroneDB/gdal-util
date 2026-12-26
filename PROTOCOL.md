# gdal-util protocol

**Protocol version 1.10**

SPDX-License-Identifier: CC0-1.0

This document is released under CC0 1.0 Universal (public domain dedication,
<https://creativecommons.org/publicdomain/zero/1.0/>). Anyone may implement either side of the
protocol, under any licence, without asking.

The protocol is the whole interface between `gdal-util` and the programs that use it. It carries
plain data only: file paths, numbers, names, and WKT text. It carries no structures, pointers,
handles, file descriptors or shared memory names, and no request depends on an earlier one.

`gdal-util` reads files that users supplied. Treat everything it returns as data that came from
such a file: read it, never open a path or a URL in it.

## 1. Transport

`gdal-util --serve` reads requests from standard input and writes responses to standard output.

* A request or a response is one JSON object (RFC 8259), encoded as UTF-8, on one line that ends
  with a line feed (`\n`). A carriage return before the line feed is allowed in a request and
  ignored. Arrays and objects nest at most 64 deep (the outer object counts): a deeper line is not
  valid, whichever side sends it.
* The server answers every request line with exactly one response line, in the order of the
  requests, and flushes it. It handles one request at a time. A client may send several requests
  before it reads, as long as it keeps reading. An empty line is not a request and gets no answer.
* Nothing but response lines is written to standard output. Diagnostics, and whatever the
  libraries the program uses print, go to standard error, which clients should read and discard or
  log.
* The server exits with status 0 when standard input reaches end of file.
* A request line longer than 16 MiB (16 777 216 bytes) is discarded up to its line feed and
  answered with `error: "internal"` and an `id` of `null`.
* On POSIX systems the server handles each request in a worker, a child process that ends after the
  request. A worker that ends without a response (a signal, an exit code, running out of memory or
  cpu time) is answered with `error: "crashed"`, or `"limit"` when it was a limit that ended it
  (cpu time, the size of a file, memory); the server keeps serving. A worker keeps nothing that
  leads to the client but standard error: only the server writes to standard output. On Windows
  the server handles the requests itself; a request that uses more cpu time than its operation
  allows is answered with `error: "limit"` and the server then exits with status 4. Every worker confines itself before it opens the file of its request
  (section 9).

## 2. Command line

| Command | Behaviour |
| --- | --- |
| `gdal-util --version` | Prints one line, `gdal-util <version> protocol <major>.<minor>`, and exits 0. `<version>` is the version of the DroneDB build that contains the program. Nothing else is initialised. |
| `gdal-util --serve` | Serves the requests of this document on standard input and output. File paths are never taken from the command line in this mode. In the sandbox mode `strict` it exits with status 3 and a message that names the missing layer, without serving, when this host lacks a layer (section 9). |
| `gdal-util --request '<json>'` | Handles the one request given as the argument, in this process, writes its response line to standard output and exits 0 when the response is a success and 1 when it is a failure. An operation that runs long (`cog`, `copc`, `mask`) writes progress lines before the response, each a line of its own: `{"progress":<number>}`, the fraction done from 0 to 1, rising. The operations `cog`, `copc`, `vector`, `geoproject`, `sampleCloud`, `mask`, `rasterShapes`, `resizeImages`, `mergeBands`, `mergePreview`, `align`, `alignValidation`, `convertModel`, `crsProbe`, `setCrs` and `track` run only in this mode. The client writes the argument in ASCII, every other character as a `\uXXXX` escape of JSON: Windows passes a command line to a program in its ANSI code page, which changes the bytes of UTF-8 text. |
| `gdal-util --sandbox-report` | Prints the sandbox mode and, one line per layer, whether this host offers it (section 9), and exits 0 whatever is missing. |
| anything else | Prints a usage line to standard error and exits 2. |

The version line is matched by the regular expression `protocol ([0-9]+)\.([0-9]+)$`. Clients
should match it that way and ignore the rest of the line.

## 3. Requests

Every request is an object:

| Member | Type | Meaning |
| --- | --- | --- |
| `id` | integer | A signed 64-bit integer, echoed in the response. |
| `op` | string | The operation: `probe`, `thumbnail`, `normalize`, `geoproject`, `cog`, `copc`, `vector`, `pointCloudInfo`, `sampleCloud`, `mask`, `rasterShapes`, `resizeImages`, `mergeBands`, `mergePreview`, `align`, `alignValidation`, `statistics`, `validate`, `photoTile`, `convertModel`, `crsProbe`, `setCrs` or `track`. |
| `path` | string | The file to read: an absolute path. See section 6 for `path64`. |
| `out` | string | The file to write (a folder, for `vector`, `resizeImages` and `convertModel`), an absolute path, for the operations that write (`thumbnail`, `photoTile`, `normalize`, `geoproject`, `cog`, `copc`, `vector`, `sampleCloud`, `mask`, `resizeImages`, `mergeBands`, `mergePreview`, `align`, `convertModel`, `setCrs`, `track`). The folder it lies in exists and is the only place the operation writes to (for `cog`, a scratch file or two and the statistics beside the COG; for `copc`, the temporary files of the build). See section 6 for `out64`. |
| `params` | object | The members the operation defines. A missing `params` is an empty object. |

Members a request does not define are ignored, so that later minor versions can add optional
members. A request that is not an object, has no integer `id`, no string `op`, a `params` that is
not an object, or both forms of a path, is answered with `error: "internal"`, and with the `id`
when the line has a readable one.

A relative `path` or `out` is refused with `error: "internal"`: the working directory of the
server is whatever it was started with.

### 3.1 `probe`

```json
{"id":7,"op":"probe","path":"/data/ds/ortho.tif","params":{"kind":"raster"}}
```

Reads what GDAL finds in a raster or a vector file, or what the video reader finds in a video
(1.9), as far as the entry of a dataset needs it.

| `params` member | Type | Meaning |
| --- | --- | --- |
| `kind` | string | `raster`, `vector` or `video` (1.9). Required. |
| `source` | string | `vector` only: the file the user named when `path` is a conversion of it (a DWG converted to a DXF); the drawing's sidecars give its coordinate system. See section 6 for `source64`. |
| `converted` | boolean | `vector` only: `path` is a conversion of `source`. Default false. |
| `sidecar` | string | `vector`: the `.prj` next to `source` that gives a drawing its coordinate system, decided by the client (a client may ignore a `.prj` that is still on disk, for instance one it just removed from its index). An empty string says that none counts. Without the member the server reads the `.prj` it finds. `video` (1.9): the `.srt` subtitle file of the video, decided by the client; the server looks for no other one, and without the member or with an empty string it reads none. See section 6 for `sidecar64`. |

The result of a probe:

| Member | Type | Meaning |
| --- | --- | --- |
| `type` | string | `GeoRaster` (a raster with a projection), `Raster` (a raster without), `Vector`, `Video` or `GeoVideo` (1.9, a video with flight data). |
| `isCog` | boolean | A `GeoRaster` that is already an optimised Cloud Optimized GeoTIFF (no conversion needed); false otherwise. |
| `properties` | object | The members the entry of the file adds to its properties (see below). |
| `wkt` | string | A `GeoRaster` with a geotransform: its projection as WKT text. The entry keeps it as its `projection` property. Absent otherwise. |
| `pointGeom` | object | A GeoJSON `Point` (`coordinates`: longitude, latitude, 0), WGS84: the centre of the footprint. Absent when there is none. |
| `polygonGeom` | object | A GeoJSON `Polygon` of one closed ring, WGS84: the footprint (a raster: its corners; a vector: the envelope of the layers). Absent when there is none. |
| `warning` | string | Present when the probe could only describe the file in part, with what to tell the user (at most 2000 bytes): a CAD drawing whose coordinate system GDAL cannot use keeps `georeferenced` but has no footprint. Absent when the probe is whole. |
| `video` | object | (1.9) A `Video` or a `GeoVideo`: what the video says about itself and its flight (see below). `properties` is then empty and the geometries are absent. |

`properties` of a `GeoRaster`: `width` and `height` (pixels), `geotransform` (six numbers, when
the raster has one) and `bands` (an array of objects with `type`, the GDAL name of the data type,
and `colorInterp`, the GDAL name of the colour interpretation). Of a `Raster`: empty. Of a
`Vector`: `vector`, an object with the `driver` and the `layers` (`name`, `geometryType`,
`featureCount`, and `extent` in WGS84 as `[minX, minY, maxX, maxY]` when the layer has one); for a
CAD drawing also `georeferenced`, and in `vector` the `crs` (`source`, `label`), `units`,
`converter` (when `converted`) and, for a drawing without a coordinate system, `localExtent`.

```json
{"id":7,"ok":true,"result":{"type":"GeoRaster","isCog":false,"properties":{"width":4096,"height":4096,"geotransform":[500000.0,0.05,0.0,5000000.0,0.0,-0.05],"bands":[{"type":"Byte","colorInterp":"Red"}]},"wkt":"PROJCS[...]","polygonGeom":{"type":"Polygon","coordinates":[[[9.1,45.2,0.0],[9.2,45.2,0.0],[9.2,45.3,0.0],[9.1,45.3,0.0],[9.1,45.2,0.0]]]},"pointGeom":{"type":"Point","coordinates":[9.15,45.25,0.0]}}}
```

A file that GDAL cannot open as what `kind` says is `error: "unreadable"`. The probe reads no EXIF
or other tags of the file.

A probe of kind `video` reads an MP4, M4V or MOV file (ISO base media or QuickTime) with the video
reader, not with GDAL. It answers `ok` also for a file it cannot read: the reason is then
`video.notRead`. The members of `video`, each absent when the file does not state it:

| Member | Type | Meaning |
| --- | --- | --- |
| `width`, `height` | integer | The size in pixels as a player shows it, after the rotation. 0 when unknown. |
| `hasCover` | boolean | The video keeps a picture of itself, which a `thumbnail` renders. |
| `duration` | number | Seconds. |
| `frameRate` | number | Frames per second. |
| `videoCodec` | string | `h264`, `hevc`, else the format name of the file. |
| `captureTime` | number | When the video was taken, in milliseconds since the Unix epoch. |
| `make`, `model` | string | The camera. |
| `telemetry` | string | A `GeoVideo`: where its flight data is, `djmd` (the DJI metadata track), `subtitle` (a caption track of the video), `srt` (the subtitle file) or `location` (one start position). The first of these, in this order, that gives a position. |
| `protocol` | string | The product file of the `djmd` track. |
| `fix` | object | A `GeoVideo`: the first position of `telemetry`, after wrong positions are left out: `lat`, `lon` (degrees) and, when known, `absAlt`, `relAlt` (metres), `altitudeKind` (`absolute`, `aboveTakeoff` or `unknown`), `gimbalYaw`, `gimbalPitch`, `gimbalRoll`, `droneYaw`, `dronePitch`, `droneRoll` (degrees). |
| `damaged` | integer | Samples of the source that could not be decoded. Absent when 0. |
| `telemetryError` | object | `source` and `reason`: flight data that cannot be decoded, when no source gives a position. |
| `notRead` | string | The video, or a source of its flight data, was not read (no whole `moov` box, a limit), and why (at most 2000 bytes). No text of the result names a path. |

### 3.2 `thumbnail`

```json
{"id":8,"op":"thumbnail","path":"/data/ds/photo.jpg","out":"/tmp/ddb/req-1/photo.webp","params":{"size":256}}
```

Writes the thumbnail of a photo, a raster or a video to `out`, as a WebP file. That of a video
(1.9) is made of the picture the video keeps of itself (`hasCover` of its probe), turned as the
video is shown when the two differ in shape; GDAL never opens the video. A video that keeps none,
and a WebM, AVI or Matroska video, is `error: "unreadable"`.

| `params` member | Type | Meaning |
| --- | --- | --- |
| `size` | integer | The length of the longest side in pixels. Required, greater than 0. |
| `vis` | object | The visualisation of a raster: the rendering the members choose. Without `vis` the thumbnail is the plain one of the file (the colours of an 8-bit raster; other data stretched to 0-255). With it, even empty, the bands, formula and colormap the members name are rendered. |
| `thermalTags` | boolean | Whether the EXIF and XMP tags of the file say it is a thermal image (the make and model of a thermal camera, the FLIR or DJI thermal tags). Optional, `false` when absent. |

`vis` members, all strings and all optional: `preset`, `bands` (comma-separated band numbers),
`formula`, `bandFilter`, `colormap`, `rescale` (`min,max`).

The helper reads no EXIF or other tags of the file. A `formula` without a `bandFilter` takes its
bands from the sensor the helper detects in the raster; a single-band raster of no known sensor
gives its band to the thermal formulas when it is thermal: when `thermalTags` is `true`, when its
JPEG holds a FLIR segment, or when its GDAL metadata says so (a thermal keyword, a temperature
unit, the scale and offset of a Landsat thermal band). The client reads the tags and sets
`thermalTags` for such a request.

The result is `{"bytes": <size of the file written>}`. For a JPEG that carries a preview of the
same framing at least `size` pixels long (a Multi-Picture Format preview), the thumbnail is
decoded from the preview.

### 3.3 `geoproject`

```json
{"id":9,"op":"geoproject","path":"/data/ds/photo.jpg","out":"/tmp/ddb/req-2/geoprojected.tif","params":{"width":4000,"height":3000,"footprint":[[9.1,45.3],[9.1,45.2],[9.2,45.2],[9.2,45.3]],"outsize":"100%"}}
```

Places a photo on the ground and writes it to `out` as a GeoTIFF in EPSG:4326 (a COG: JPEG with
the footprint in a mask for 8-bit RGB, LZW with an alpha band otherwise), built with the threads
of the machine like `cog`; it runs only one-shot (`--request`). The helper reads no EXIF: the
client says where the photo is.

| `params` member | Type | Meaning |
| --- | --- | --- |
| `width`, `height` | integer | The size of the photo in pixels, 1 to 1 000 000. Required. |
| `footprint` | array | The ground position of the four corners of the photo, each `[longitude, latitude]` in EPSG:4326, in the order upper left, lower left, lower right, upper right. Required. |
| `outsize` | string | The size of the result as `gdal_translate -outsize` takes it: `"100%"`, or a number of pixels of width. Default: as the photo. |

The result is `{}`. A photo the builder cannot read is `error: "unreadable"`. An `outsize` that is
not a positive number is `error: "internal"`.

### 3.4 `cog`

```json
{"id":10,"op":"cog","path":"/data/ds/ortho.tif","out":"/data/ds/.ddb/build/ab12/cog-temp-x/cog.tif","params":{"threads":4}}
```

Builds a Cloud Optimized GeoTIFF from a raster with a projection and writes it to `out`, with its
statistics in `<out>.stats.json`: Web Mercator, tiled in the GoogleMapsCompatible scheme, with
overviews, compressed with JPEG (8-bit RGB or RGBA) or LZW. The raster is always decoded and
encoded again, also when it is a COG already: the output is what GDAL wrote, never a copy of the
bytes of the input.

| `params` member | Type | Meaning |
| --- | --- | --- |
| `threads` | integer | The most threads the warp and the compression may use, 1 to 4096; the client holds that many tokens of its own CPU budget. Default: what the environment of the process allows (`DDB_BUILD_THREADS`). |
| `sourceStatistics` | boolean | (1.5) Also writes `<out>.source.stats.json`: the exact statistics of the pixels of `path` (not of the COG: before the warp, the resampling and the encoding), counted in the same pass as the build reads them, in the schema of `<out>.stats.json`. Their rules are those of `statistics` (section 3.16). Default false. |

The result is `{}`. A raster without a projection is `error: "unreadable"`. A full device is
`error: "nospace"`.

### 3.5 `copc`

```json
{"id":13,"op":"copc","path":"/data/ds/a.laz","out":"/data/ds/.ddb/build/cd34/.copc-stage-x/cloud.copc.laz","params":{"inputs":[{"path":"/data/other/b.xyz"}],"threads":4}}
```

Builds a Cloud Optimized Point Cloud (COPC 1.0, LAS 1.4 point format 6, 7 with colours or 8 with
near infrared) from the point cloud `path` and the ones of `inputs`, merged into one, and writes it
to `out`. The clouds are LAS, LAZ, E57, PTS, XYZ or PLY. The
temporary files of the build go in the folder of `out`; nothing else is left there.

| `params` member | Type | Meaning |
| --- | --- | --- |
| `inputs` | array | The point clouds merged with `path`, in their order after it: an object each, with the absolute path of the file in `path` (or `path64`, section 6). Default: none. |
| `threads` | integer | The most threads the build may use, 1 to 4096, as for `cog`. |
| `targetCrs` | string | (1.4) The coordinate system the points are transformed to: `"EPSG:<code>"`, `"EPSG:<horizontal>+<vertical>"` or a WKT. The client chooses it (the `targetCrs` of `pointCloudInfo`). Absent or empty: the COPC keeps the coordinate system of the clouds. |
| `dropCrs` | boolean | (1.4) The COPC states no coordinate system, its points as they are: the clouds state one their coordinates do not fit (`crsStatus` `implausible`). Default false. Not with `targetCrs` (a request with both is refused). |

The memory of the build is bounded by `DDBT_COPC_BUILD_MEM_MB` in the environment of the process
(in MiB; default 4 GiB, at most half the memory of the machine): a larger cloud spills to the
folder of `out`, where the builder also writes its report (removed before the response). A file
that is no point cloud the builder reads, a cloud without points, and a target the points cannot be
transformed to (an input without a coordinate system, a target that cannot be read) are `error:
"unreadable"`. A full device is `error: "nospace"`.

The result (1.4; `{}` before) is what the builder reports of the octree of the COPC, which its
header does not tell; the client reads the coordinate system, the count and the bounds from the
file itself:

| Member | Type | Meaning |
| --- | --- | --- |
| `transformed` | boolean | Whether the points were transformed to `targetCrs`. |
| `maxNodePoints` | number | The most points of one node of the octree. Absent when the builder does not report it. |
| `warnings` | array | The builder's warnings, strings of at most 2000 bytes: "degenerate octree" for a node far larger than the leaves (an octree that does not split the cloud). |

```json
{"id":13,"ok":true,"result":{"transformed":true,"maxNodePoints":214011,"warnings":[]}}
```

### 3.6 `vector`

```json
{"id":11,"op":"vector","path":"/data/ds/parcels.geojson","out":"/data/ds/.ddb/build/.vec-stage-x","params":{"threads":4}}
```

Builds the outputs of a vector file in the folder `out`, which exists and is empty:
`vec/source.gpkg` (a GeoPackage of the layers that hold a feature, in EPSG:4326, with a spatial
index) and `mvt/` (the MVT tiles in EPSG:3857, with `metadata.json`). A CAD drawing without a
coordinate system has no tiles: it gets `vec/local.json` (units and extent) instead of `mvt/`.

| `params` member | Type | Meaning |
| --- | --- | --- |
| `source` | string | The file the user named when `path` is a conversion of it (a DWG converted to a DXF by the client): its sidecars (the `.prj`) give the drawing its coordinate system. See section 6 for `source64`. |
| `threads` | integer | The most threads the MVT writer may use, 1 to 4096, as for `cog`. Default: what the environment of the process allows (`DDB_BUILD_THREADS`), never one per CPU of the machine. |

The result is `{}`. A file that GDAL cannot open as a vector is `error: "unreadable"`.

### 3.7 `normalize`

```json
{"id":12,"op":"normalize","path":"/data/ds/DJI_0001_R.JPG","out":"/cache/artefacts/req-normalize-x/normalized.tif","params":{}}
```

Writes a raster as a GeoTIFF with a lossless compression (DEFLATE), so a client reads the copy
and never the file of the user: this is how the analyses of a raster that is not a build output of
a dataset (a photo, a GeoTIFF of an upload) get their pixels and their metadata. The copy has the
blocks of the raster (stripes of the same height, or tiles of the same size; 256 when TIFF cannot
write that tile size) and its overviews, the data of those the raster offers (a JPEG decoded at a
smaller scale, the overviews of a TIFF), because the approximate statistics of GDAL read an
overview or sample whole blocks: other ones would give other statistics for the same raster. The
copy keeps all bands with their data types, no-data values, colour interpretation, descriptions,
units, offsets and scales; the georeferencing (geotransform and coordinate system, or the ground
control points; the RPC); and the metadata of the dataset and of each band in every domain, except
`IMAGE_STRUCTURE` (it describes how the source is stored) and the domains that name other
datasets: `SUBDATASETS`, `DERIVED_SUBDATASETS`, `OVERVIEWS` and `GEOLOCATION`. Every value of the
copy is the value of the raster. The sidecar files of the raster are not copied. The
operation has no params. Only rasters are normalized: the vector queries of a client read the
GeoPackage that the `vector` operation wrote.

The result is `{}`. A file that GDAL cannot open as a raster is `error: "unreadable"`. A raster of
more than 1 000 000 000 pixels (width times height) is `error: "limit"`, with a message that says
to build the dataset first; the request writes nothing then. A full device is `error: "nospace"`.

### 3.8 `pointCloudInfo` (1.2)

```json
{"id":13,"op":"pointCloudInfo","path":"/data/ds/cloud.laz","params":{}}
```

Reads what the entry of a dataset needs of a point cloud (LAS, LAZ, E57, XYZ or PTS): its point
count, coordinate system and dimensions, and its footprint. LAS and LAZ files give their count and
bounds from their header; the points of the other formats are read once for their exact count
(XYZ, PTS) or, when the cloud has a coordinate system, its bounds (E57). The operation has no
params.

| Member | Type | Meaning |
| --- | --- | --- |
| `pointCount` | number | The number of points. |
| `dimensions` | array | The names of the dimensions of the points, as PDAL names them, in its order. |
| `wkt` | string | The coordinate system of the cloud as the file states it (WKT). Absent when it has none. |
| `bounds` | array | `[minX, minY, minZ, maxX, maxY, maxZ]` in the coordinate system of the cloud. Absent for XYZ and PTS files and when they are not known. |
| `pointGeom` | object | A GeoJSON `Point`, WGS84: the centre of the footprint, at the lowest height. Absent when there is none. |
| `polygonGeom` | object | A GeoJSON `Polygon` of one closed ring, WGS84: the footprint of the bounds. A cloud across the antimeridian has its east past 180 (179.9 to 180.1, never a ring around the globe); a geographic cloud whose header spans more than 180 degrees of longitude is read for it. Absent when there is none. |
| `warning` | string | Why a cloud with a coordinate system and bounds has no footprint (at most 2000 bytes). For a coordinate system the coordinates do not fit, `"coordinate system ignored: the coordinates do not fit <name>"`. |
| `crsStatus` | string | (1.4) What the coordinate system is, checked against the bounds: `projected` (in any unit, or compound with a projected part), `geographic`, `geocentric`, `local` (an engineering CRS), `none` (none, or one that cannot be read) or `implausible`. A coordinate system is implausible when the coordinates do not fit it: a geographic one with x outside [-180, 360] (-180 to 180 or 0 to 360) or y outside [-90, 90]; a geocentric one whose corners are not 6,300 to 6,420 km from the centre of the earth; a projected one whose corners PROJ cannot take to WGS 84, or that land 30 degrees or more outside its area of use. The cloud of an implausible one has no footprint, and its COPC is built without it (`dropCrs`). Always present. |
| `targetCrs` | string | (1.4) The coordinate system the COPC of a `geographic` or `geocentric` cloud is built in, as `targetCrs` of `copc` takes it: UTM of the centre of the footprint (on the datum of the cloud when EPSG has one), UPS north of 84 degrees and south of 80 degrees south, a transverse Mercator centred on a footprint that reaches more than 4.5 degrees from the central meridian of the zone of its centre; a compound cloud keeps its vertical part, in metres; a geocentric or 3-D geographic one gets the ellipsoidal height. Absent for the other clouds. |

The footprint of a geocentric cloud is the envelope of its points, read and transformed in 3-D (its
bounds alone say little of where it lies on the curved earth).

```json
{"id":13,"ok":true,"result":{"pointCount":903713,"dimensions":["X","Y","Z","Intensity"],"wkt":"PROJCS[...]","crsStatus":"projected","bounds":[576662.6,5188115.1,156.0,576767.5,5188210.8,169.4],"polygonGeom":{"type":"Polygon","coordinates":[[[-91.995,46.842,156.0],[-91.993,46.842,156.0],[-91.993,46.843,156.0],[-91.995,46.843,156.0],[-91.995,46.842,156.0]]]},"pointGeom":{"type":"Point","coordinates":[-91.994,46.843,156.0]}}}
```

A file that is not a point cloud of those formats, or that cannot be read, is `error: "unreadable"`.

### 3.9 `sampleCloud` (1.2)

```json
{"id":14,"op":"sampleCloud","path":"/data/odm/odm_georeferencing/odm_georeferenced_model.laz","out":"/data/train/ddb-cloud-sample-x/sample.bin","params":{"shift":[576000.0,5188000.0,0.0],"limit":200000}}
```

Writes a sample of a point cloud (LAS, LAZ, PLY, E57, XYZ or PTS) to `out`: its points, in the order
of the file, shifted by minus `shift` and thinned on a 3D grid to at most `limit` (the first point of
a cell stays; the cell grows while more cells than `limit` are left). The file is
`DDBCLOUDSAMPLE1` and a NUL byte, the number of points (unsigned 64-bit), then each point as `x`, `y`,
`z` (64-bit floats) and `red`, `green`, `blue` (unsigned 16-bit: LAS as stored, 8-bit colours
multiplied by 257, zero without colours), all little-endian. Runs only with `--request`, which
writes progress lines as it reads the points.

| `params` member | Type | Meaning |
| --- | --- | --- |
| `shift` | array | Three numbers subtracted from the coordinates of every point. Required. |
| `limit` | number | The most points of the sample (0: none). Required. |

The result is `{}`. A file that is not a point cloud of those formats, or that cannot be read, is
`error: "unreadable"`.

### 3.10 `mask` (1.3)

```json
{"id":15,"op":"mask","path":"/data/ds/ortho.tif","out":"/data/ds/.mask-stage-x/ortho_masked.tif","params":{"nearDist":15,"white":false,"threads":8}}
```

Writes `out`, the raster `path` with its borders masked: `gdal_nearblack -setmask -alg floodfill
-near <nearDist>` (`-white`, or `-color <color>`), the mask an internal 1-bit mask of a tiled
GeoTIFF. The compression follows the layout: JPEG (quality 75) for 3 bands of 8 bits (YCbCr) and
for 1 band of 8 bits, DEFLATE with the predictor of the type otherwise. A raster of 1 band of more
than 8 bits (a DEM, a thermal raster) keeps its type and every sample, which nearblack, writing 8
bits only, does not: its mask is the one nearblack computes from which samples are near the border
colour, and it also hides the samples that are NoData or NaN; its `color` is one number. Runs only
with `--request`, which writes progress lines.

| `params` member | Type | Meaning |
| --- | --- | --- |
| `nearDist` | integer | How far from the border colour a pixel may be and still be a border (`-near`). Default 15. |
| `white` | boolean | The borders are white, not black. Default false. |
| `color` | string | The border colour, `c1,c2,c3...` (`-color`); takes the place of `white`. |
| `threads` | integer | The threads of the compression, 1 to 4096. Default: what the configuration allows. |

The result is `{}`. A raster that masking does not cover (not 1, 3 or 4 bands; 3 or 4 bands that
are not 8-bit; a fourth band that is not alpha) is `error: "invalid"`.

### 3.11 `rasterShapes` (1.3)

```json
{"id":16,"op":"rasterShapes","path":"/data/odm/images/a.JPG","params":{"inputs":[{"path":"/data/odm/images/a.JPG"},{"path":"/data/odm/images/b.JPG"}]}}
```

Reads what GDAL reports of the shape of each raster of `inputs` (`path` is the first of them; no
`out`), and their `xml:XMP` when `xmp` is true (default false). The result is `{"shapes": [...]}`, one
item per raster in their order: `{"width", "height", "bands", "type"` (GDAL's name of the type of band
1)`, "geoTransform"` (6 numbers, only when the raster has one)`, "wkt"` (the CRS, `""` without one)`,
"descriptions"` (`[{"description"}]`, the description of each band)`, "xmp"` (only when asked for and
the raster has one)`}`, or `{"error"}` with why the raster cannot be read. A text that is no UTF-8 goes
as its `...64` form. Runs only with `--request`.

### 3.12 `resizeImages` (1.3)

```json
{"id":17,"op":"resizeImages","path":"/data/odm/images/a.JPG","out":"/data/train/ddb-resized-images-x","params":{"images":[{"source":"/data/odm/images/a.JPG","name":"a.JPG","width":1600,"height":1200}],"quality":95,"threads":8}}
```

Writes each photo of `images` (`source`, a path) as a JPEG of `width` x `height` pixels named `name`
(a file name, nothing else) in the folder `out`: `gdal_translate -of JPEG -co QUALITY=<quality> -co
WRITE_EXIF_METADATA=NO -outsize -r average`; 16-bit samples are scaled from the range of their type
to bytes, and 1 or 3 bands are kept. `path` is the first source. `quality` is 1 to 100 (default 95),
`threads` the photos resized at once (1 to 4096; default 8). The result is `{"errors": [...]}`, one
string per photo in their order: empty when it was written, else why it was not (and no file is
left for it). Runs only with `--request`, which writes progress lines.

### 3.13 `mergeBands` (1.3)

```json
{"id":18,"op":"mergeBands","path":"/data/ms/IMG_0001_1.tif","out":"/data/ms/.merge-stage-x/merged.tif","params":{"inputs":[{"path":"/data/ms/IMG_0001_1.tif"},{"path":"/data/ms/IMG_0001_2.tif"}],"crop":{"dx":[0,-3],"dy":[0,2],"padLeft":3,"padRight":0,"padTop":2,"padBottom":0,"outW":1277,"outH":958},"names":[{"name":"Blue"},{"name":"Green"}],"xmp":"<?xpacket ...","threads":8}}
```

Writes `out`, the bands of the files of `inputs` (at least 2) stacked in their order
(`gdalbuildvrt -separate -r average`): with `gdalwarp -multi` when the stack has a geotransform, else
with `gdal_translate`, after shifting each file by the `crop` when it is given (`-srcwin padLeft - dx[i]
padTop - dy[i] outW outH`, a shift per input). The output is a tiled GeoTIFF: JPEG (quality 90) for 3
or 4 bands of 8 bits, LZW with the predictor of the type otherwise. `names` are the descriptions of
the bands of the output (`name64` when not UTF-8), `xmp` its `xml:XMP` (`""` for none). The result is
`{"cropped"}`: whether the bands were shifted. Runs only with `--request`.

### 3.14 `mergePreview` (1.3)

```json
{"id":19,"op":"mergePreview","path":"/data/ms/IMG_0001_1.tif","out":"/tmp/ddb-merge-preview-x/preview.webp","params":{"inputs":[{"path":"/data/ms/IMG_0001_1.tif"},{"path":"/data/ms/IMG_0001_2.tif"},{"path":"/data/ms/IMG_0001_3.tif"}],"bands":[3,2,1],"size":512}}
```

Writes `out`, a WebP of `size` x `size` pixels of the stack of `inputs`: its `bands` (1-based, at least
3), each scaled to bytes from its minimum and maximum (`gdal_translate -outsize -ot Byte -scale -b`).
The result is `{}`. Runs only with `--request`.

### 3.15 `align` and `alignValidation` (1.3)

```json
{"id":20,"op":"align","path":"/data/ds/survey-2.tif","out":"/data/ds/.align-stage-x/aligned.tif","params":{"reference":"/data/ds/survey-1.tif","options":{"mode":"similarity","patchSize":64,"searchRadius":128,"maxPatches":400,"ransacIterations":1000,"ransacThreshold":2.0,"minInliers":8,"minInlierRatio":0.25,"usePhaseCorrelationSeed":true,"minCorrelation":0.03,"minCorrelationOverChance":3.0,"minOverlap":0.25,"maxScaleChange":0.2,"maxRotationDeg":15.0}}}
```

`align` aligns the raster `path` (an orthophoto or a DEM) to the raster `reference` (`reference64`
when it is no UTF-8) with the `options` of DroneDB's alignment (every member, as its build writes them):
the reference is reprojected into the CRS of `path` when they differ, both are read onto a common grid
and matched (translation or similarity), and `path` is warped by the transform found (bilinear, its own
CRS and pixel size), a DEM shifted by the median difference of the heights, and written to `out`
without loss (DEFLATE with the predictor of its type). Its scratch rasters go to a folder in the folder
of `out`, removed at the end. The result is the alignment: `{"success", "tx", "ty", "thetaDeg", "scale",
"shiftZ", "inlierCount", "inlierRatio", "rmse", "confidence", "correlation", "overlap", "pivotX",
"pivotY", "mode", "warning"}`. Rasters that cannot be aligned (no overlap, no texture, a match that is
not good enough, a transform that is not a georeferencing error, a pair `alignValidation` refuses) are
`error: "invalid"` with why ("Alignment failed: ..."): the answer of the data, not a fault (`internal`
before 2.16.2).

`alignValidation` (no `out`) checks the pair before an alignment: the result is `{"ok", "errors",
"warnings", "summary": {"sourceCrs", "referenceCrs", "crsMismatch", "overlapPercent", "sourceType",
"referenceType", "sourceGsdM", "referenceGsdM"}}`. Both run only with `--request`.

### 3.16 `statistics` (1.5)

```json
{"id":21,"op":"statistics","path":"/data/ds/ortho.tif","params":{"threads":4}}
```

Reads every pixel of every band of the raster `path` (no `out`) and returns their exact statistics:
`{"bands": {"<band>": {"min", "max", "mean", "std", "valid", "total"}}}`, bands from 1, a band without
a pixel with a value left out. A GeoTIFF is read by ddb-tilers, the reader of the `cog` build, so the
values are those `sourceStatistics` counts; any other raster by GDAL, with the same rules. A pixel has
no value when it is not finite, at the NoData value (the band's own, or `nodata`), 0 in the
per-dataset mask, or (without NoData nor mask) 0 in the alpha band of a 2- or 4-band 8 or 16-bit
raster; a complex band is measured by its magnitude; the values are raw (no scale or offset); the
alpha band has statistics too. The sums are exact (double-double), so the values do not depend on the
threads. Runs only with `--request`, which writes progress lines.

| `params` member | Type | Meaning |
| --- | --- | --- |
| `nodata` | number | A finite NoData value that replaces the one of every band. Default: each band's own. |
| `threads` | integer | The most threads of the pass, 1 to 4096. Default: `DDB_STATS_THREADS` (8). |

### 3.17 `validate` (1.6)

```json
{"id":22,"op":"validate","path":"/data/ds/ortho.tif","params":{"threads":4}}
```

Tells whether ddb-tilers reads the raster `path` whole (no `out`), so that a client may read the file
with ddb-tilers itself, outside the confinement. ddb-tilers opens the file and decodes every block of
every level with the masks: the full resolution in the exact pass of `statistics` (section 3.16),
then each overview. The result is `{"hostReadable": true, "bands": ...}`, with `bands` as `statistics`
returns it for the full resolution, or `{"hostReadable": false, "reason": "..."}` (at most 2000 bytes)
for a file ddb-tilers does not open (not a TIFF or a BigTIFF) or a block it cannot decode. Neither is a
failure; a crash or a limit of the worker is, and a client treats it as not host readable. Runs only
with `--request`, which writes progress lines.

| `params` member | Type | Meaning |
| --- | --- | --- |
| `threads` | integer | The most threads of the decode, 1 to 4096. Default: `DDB_STATS_THREADS` (8). |

### 3.18 `photoTile` (1.6)

```json
{"id":23,"op":"photoTile","path":"/data/ds/photo.jpg","out":"/tmp/ddb/req-3/tile.png","params":{"width":4000,"height":3000,"footprint":[[9.1,45.3],[9.1,45.2],[9.2,45.2],[9.2,45.3]],"z":19,"x":274569,"y":187245,"tileSize":256,"format":"png"}}
```

Writes one web map tile (EPSG:3857, the tiles of zoom `z` numbering 2^`z` on each axis) of a photo to
`out`, drawn from the photo for this request: nothing is kept between requests. The helper reads no
EXIF: the client says where the photo is. The photo is placed on the ground by its corners as ground
control points (their homography, as `cog` places a photo) and warped to the tile, bilinear (the nearest
pixel for a palette), from the smallest level of the photo with the pixels the tile needs: a JPEG
preview of the same framing (Multi-Picture Format) with four times those pixels, else an overview of the
photo of its framing (the EXIF thumbnail of a JPEG, which GDAL lists among its overviews, is not one
unless its framing is the photo's). The tile is transparent outside the footprint; a tile that holds
none of it is transparent without the photo being opened. The colours of an 8-bit photo are kept; other
data is stretched over the minimum to the maximum of each band of the whole photo, as its `thumbnail`.
Served by a worker of `--serve`, as `thumbnail`, with its limits.

| `params` member | Type | Meaning |
| --- | --- | --- |
| `width`, `height`, `footprint` | | The photo, as for `geoproject`. Required. |
| `z` | integer | The zoom level, 0 to 30. Required. |
| `x`, `y` | integer | The column and the row of the tile, 0 to 2^`z` - 1. Required. |
| `tms` | boolean | `y` counts from the south (TMS) instead of the north (XYZ). Default false. |
| `tileSize` | integer | The side of the tile in pixels: a power of two from 1 to 4096. Required. |
| `format` | string | The encoding of the tile: `"png"`, `"jpg"` or `"webp"` (JPEG has no alpha: transparent pixels are white). Required. |

The result is `{"bytes": <size of the file written>}`. A photo that cannot be opened is
`error: "unreadable"`; params that are not these are `error: "internal"`.

### 3.19 `convertModel` (1.7)

```json
{"id":24,"op":"convertModel","path":"/data/ds/model.glb","out":"/tmp/ddb_assimp_convert_x","params":{}}
```

Writes the model `path` (glTF 2.0 and 1.0, GLB, STL) as a Wavefront OBJ in the folder `out`, with its MTL
and the images embedded in the model next to it. No params. The OBJ has the triangles of the scene at the
place its nodes give them, the colours of the vertices (`v x y z r g b`) and the first set of texture
coordinates; points, lines and normals are left out. A glTF 2.0 is read a part at a time, in less memory
than the size of its file (a Draco mesh is decoded whole, one at a time); an STL, a glTF 1.0 and one with
sparse accessors are read whole, in several times their size. An image that the model names in a file is
named in the MTL as the model names it, and is not copied.

The result is `{"obj": "model.obj", "mtl": "model.mtl"}`, names of files in `out` (as `...64` when they are no
UTF-8), without `mtl` when there is none. A file that is not what it says, or has no triangles, is error
`unreadable`. Runs only with `--request`, which writes progress lines.

### 3.20 `crsProbe` (1.8)

```json
{"id":25,"op":"crsProbe","path":"/data/ds/a.tif","params":{"inputs":[{"path":"/data/ds/a.tif"},{"path":"/data/ds/b.tif"}],"crs":["PROJCRS[\"NZGD2000 / New Zealand Transverse Mercator 2000\",...]"],"traces":true,"companions":true}}
```

Reads where each raster of `inputs` (`path` is the first of them; no `out`) would be on the earth under the
coordinate reference systems of `crs`, without reading a pixel and without changing a file. One process
answers for all of them. Every raster is opened as a file of a user is (the extension decides the drivers,
the files next to it are checked); a raster that cannot be opened is an `error` of its own and the others
are answered.

| `params` member | Type | Meaning |
| --- | --- | --- |
| `inputs` | array | The rasters, a `path` each (`path64` for one that is no UTF-8), as for `rasterShapes`. |
| `crs` | array of strings | The coordinate reference systems to place each raster in, as WKT 2 (2019) texts. Default: none. |
| `traces` | boolean | Also return the names of coordinate systems found in the bytes of the file (default false). |
| `companions` | boolean | Also return the coordinate systems that files next to the raster state (default false). |
| `candidates` | boolean | Also return, for each raster that has a georeference and whose own coordinate system puts it nowhere on the earth (none, a local one, a vertical one alone), the coordinate systems that its traces and its companions name, placed (default false). |

The result is `{"files": [...]}`, one item per raster in the order of `inputs`:

| Member | Meaning |
| --- | --- |
| `wkt` | The coordinate reference system the file states, as the WKT GDAL reports (for a raster georeferenced only by ground control points, the one of the points), with its vertical part, that of the keys of a GeoTIFF 1.0 file too (`GTIFF_REPORT_COMPD_CS=YES`; GDAL drops it by default, and the probe of the index keeps that default): `""` when it has none. As `wkt64` when it is no UTF-8. |
| `georef` | How the pixels are placed: `"geotransform"` (a geotransform in the file or a world file next to it), `"gcps"` (ground control points) or `"none"`. |
| `cogLayout` | Whether GDAL reports the layout of the file as the one of a Cloud Optimized GeoTIFF (`LAYOUT=COG` in the `IMAGE_STRUCTURE` metadata): the files that GDAL updates in place only when the layout may be lost, as `setCrs` does. |
| `at` | One item per entry of `crs`, in their order: `{"placeable", "footprint", "center"}`. The raster is placed in that coordinate system (the geotransform, or the transform of the ground control points, with that system in place of the one of the file). `placeable` is true when the four corners and the center transform to finite longitudes and latitudes of WGS 84, the latitudes from -90 to 90; then `footprint` is the ring of the corners as `[longitude, latitude]` pairs, closed (5 points, or the cap of a raster that holds a pole, as the footprint of the index is) and `center` is `[longitude, latitude]`. Else `placeable` is false and both are `null`. All are not placeable for a raster with `georef` `"none"`. |
| `traces` | Only when asked for: the names found in the first 65 536 bytes of the file. The printable ASCII runs of the bytes are split at `\|`, and each part that is followed by `\|` (trimmed, 4 to 200 characters, the first 256 different ones; a part may start with bytes of the file that are not the name, the printable run it is in starts before it) is returned in the order of the file: the keys of a GeoTIFF write its names that way (`NZGD2000 / New Zealand Transverse Mercator 2000\|NZGD2000\|`), and a program that writes new keys leaves the old bytes. |
| `companions` | Only when asked for: `[{"file", "text"}]`: `file` is the name (no folder) of a file next to the raster and `text` the coordinate system it states: the text of `<name without its extension>.prj`, and the `SRS` element of `<name>.aux.xml` (read as XML by this program; GDAL's own use of such a file is off). A file that is not there, has no such text, or is larger than 65 536 bytes is left out. |
| `candidates` | Only when asked for, and only for a raster with a georeference whose own coordinate system is neither projected nor geographic (a compound one counts by its horizontal part): `[{"source", "evidence", "wkt", "at"}]`. A candidate is a coordinate system the file points to without stating it as its own, and is one of two kinds. `source` `"file-trace"`: a trace of the file whose end, from the start of the trace or from a character that is not a letter, a digit or `_` (which joins the words of a name of ESRI), is exactly the name of one projected coordinate system of the PROJ database that is not deprecated (the same system listed by several authorities counts once, the EPSG entry first; a name of different systems, and a piece of a name, give none); `evidence` is that name. `source` `"companion"`: a coordinate system of a companion that is projected or geographic (read as a text of a user is: an EPSG code, WKT or a PROJ string, never a file or a URL), a compound one by its horizontal part; `evidence` is the name of the file next to the raster. `wkt` is the horizontal part as a WKT 2 (2019) text and `at` is where the raster would be under it, as an item of `at` above. A candidate that two traces or companions give once is returned once. |
| `error` | Only for a raster that cannot be read: why, without a path. The other members are absent. |

The footprint and the center are computed by the code that makes the footprint of the index of a raster,
so a raster placed in the system it states has the footprint its entry has. The coordinate systems of `crs`
that GDAL cannot read are `error: "invalid"`. Runs only with `--request`.

### 3.21 `setCrs` (1.8)

```json
{"id":26,"op":"setCrs","path":"/data/ds/a.tif","out":"/data/ds/.crs-stage-x/q3Zk.tif","params":{"crs":"PROJCRS[\"NZGD2000 / New Zealand Transverse Mercator 2000\",...]"}}
```

Writes `out`, a copy of the GeoTIFF `path` (the extension is `.tif`, `.tiff` or `.cog`) whose coordinate
reference system is `crs` and that is the file `path` in everything else: the copy is made once, in blocks
by the system (the memory of the process does not grow with the size of the file), GDAL opens it for update
(the GTiff driver alone, with `IGNORE_COG_LAYOUT_BREAK=YES`) and sets the CRS, and the close writes the
GeoTIFF keys and the directory that holds them. No pixel is read, decoded or encoded: the tiles, strips,
overviews and masks stay as they are, and the compression, the data type, the NoData values, the colour
table, the geotransform, the ground control points and `AREA_OR_POINT` do not change. The previous CRS,
vertical part included, is replaced by `crs`. A file whose layout is the one of a Cloud Optimized GeoTIFF
loses it. No file but `out` is written: GDAL's PAM files are off.

The raster `path` is opened as a file of a user is, with the files next to it: a world file (`.tfw`) gives a
raster a geotransform, which the copy then holds in its own tags (the world file stays where it is, and is
not read for the copy). A raster that is georeferenced by ground control points alone keeps them, and gets
`crs` as their CRS.

| `params` member | Type | Meaning |
| --- | --- | --- |
| `crs` | string | The coordinate reference system, a WKT 2 (2019) text (`crs64` for one that is no UTF-8). Required. Its horizontal part must be projected or geographic. |

The result is `{"changed", "previous", "current"}`. `changed` is false, and `out` is not written, when the CRS of
the file and `crs` are the same CRS (`OGRSpatialReference::IsSame`, the vertical part included). `previous` is
the CRS the file stated (the one of its ground control points for a file georeferenced by them; its vertical
part is read as `crsProbe` reads it), and `current` the one read back from `out` after the change (the same as
`previous` when `changed` is false),
each as the WKT GDAL reports, absent for none (`previous64` and `current64` for one that is no UTF-8).

`error: "invalid"`, with a sentence for a user that names no path, for a file that is no GeoTIFF, that has no
georeference (no geotransform, no ground control points, no world file) and for one whose corners and center do not
transform to finite longitudes and latitudes in `crs` (latitude from -90 to 90, as `crsProbe` says), for a
`crs` that is not a projected or geographic one that can be read, and for a `crs` that `out`, read back, does not
state (`OGRSpatialReference::IsSame`): GDAL's GeoTIFF writer puts a CRS that the keys cannot hold (a derived
geographic CRS, a projected one of 3 axes, one without an EPSG code that WKT 1 cannot write or writes as a PROJ
string) in a PAM file, which is off, and writes some others as keys that read back as another CRS; `out` is then
left to the caller to remove. A file the open policy refuses is `policy`,
one that GDAL cannot open `unreadable`, a full device `nospace`. Runs only with `--request`.

### 3.22 `track` (1.10)

```json
{"id":1,"op":"track","path":"/data/ds/DJI_0316.MP4","out":"/tmp/ddb/build/track.geojson","params":{"source":"srt","sidecar":"/data/ds/DJI_0316.SRT","maxRateHz":10}}
```

Writes the flight track of a video to `out`, a GeoJSON file: a `Feature` whose geometry is a
`LineString` (a `Point` when there is one position only) and whose properties hold one array per
value, parallel to the positions. Runs only with `--request`, with the limits of a build.

| `params` member | Type | Meaning |
| --- | --- | --- |
| `source` | string | The `telemetry` of the probe of the video: `djmd`, `subtitle`, `srt` or `location`. Only that source is read. Required. |
| `sidecar` | string | The subtitle file, for `srt`. See section 6 for `sidecar64`. |
| `maxRateHz` | number | The most positions per second. Required, greater than 0. |

The result: `samples` (the positions of the file), `gateDropped` (wrong positions left out) and
`damaged` (samples or captions that could not be decoded). A source that cannot be read or has no
position is a failure with the reason; a full device is `nospace`. No message names a path.

## 4. Responses

A success: `{"id": <id>, "ok": true, "result": {...}}`. A failure:
`{"id": <id or null>, "ok": false, "error": "<code>", "message": "<text>"}`. The `message` is for
people (at most 2000 bytes; bytes that are not valid UTF-8 are replaced). An `id` of `null` means the
request had none that could be read.

| `error` | Meaning |
| --- | --- |
| `unreadable` | The file cannot be opened or read as what the request needs. |
| `policy` | The rules for opening user files refuse the file. |
| `limit` | A limit of the worker was reached: memory (an allocation failed), cpu time, file size, or the 16 MiB of a response line. |
| `crashed` | The worker ended without a response. |
| `timeout` | The client's deadline passed. Never written by the program; clients use it for their own timeouts. |
| `nospace` | The device `out` lies on is full. |
| `invalid` | (1.3) The operation refuses its arguments for this file: a `mask` of a raster of 2 bands, an `align` of rasters that cannot be aligned. Answered only to the operations of 1.3. |
| `internal` | Anything else: a request that is not valid, an operation that does not exist or is not available, a defect. |

A client treats a response line longer than 16 MiB, a line that is not valid JSON, or a response
with an `id` it did not ask for as a broken program.

## 5. Limits

| Item | Limit |
| --- | --- |
| Request line, response line | 16 MiB |
| `message` of a failure | 2000 bytes |
| Wall time of `probe`, `thumbnail` and `photoTile` | 30 s (the client's timeout) |
| Wall time of `normalize` | 120 s (the client's timeout) |
| Pixels of a raster to `normalize` | 1 000 000 000 (width times height) |
| Time of `cog`, `copc`, `vector`, `geoproject`, `mask`, `rasterShapes`, `resizeImages`, `mergeBands`, `mergePreview`, `align`, `alignValidation`, `statistics`, `validate`, `crsProbe`, `setCrs` and `track` | no limit of the protocol: the client ends the process after an idle time without a line, or at its maximum run time |
| Cpu time, memory, file size and open files of a worker | by operation, section 9 |

## 6. Text that is not UTF-8

File names are bytes, not always text. JSON strings must be valid UTF-8, so a path that is not
stays intact like this: the member `<name>` is replaced by `<name>64`, holding the standard base64
(RFC 4648 section 4, with padding) of the raw bytes. This applies to `path`, `out`, the `source`
and `sidecar` params and the `path` of each item of `inputs`, and works in both directions: a receiver accepts both forms (exactly one of the two); a
sender uses the plain form when the bytes are valid UTF-8 and the base64 form otherwise.

## 7. Versioning

The protocol version is `<major>.<minor>`, reported by `--version` and at the head of this
document.

* A change that existing clients cannot read raises the **major** number. That includes removing
  or renaming a member, changing its type or meaning, and changing which requests are accepted.
* A change that existing clients can read raises the **minor** number: new optional request
  members, new response members, new operations. Clients ignore response members they do not know.
  A new value of `error` is not such a change, since a client has to treat each value in its own
  way, unless it is answered only to the operations of the same minor version (`invalid` in 1.3),
  which a client of an earlier one does not send.
* A client implementing version `C.m` accepts a server of version `S.n` only when `S` = `C` and
  `n` >= `m`. A client checks the version once, when it starts a server, with `--version`.

## 8. Example

```
{"id":7,"op":"probe","path":"/data/ds/ortho.tif","params":{"kind":"raster"}}
{"id":7,"ok":true,"result":{"type":"GeoRaster","isCog":false,"properties":{"width":4096,"height":4096,"geotransform":[500000.0,0.05,0.0,5000000.0,0.0,-0.05],"bands":[{"type":"Byte","colorInterp":"Red"}]},"wkt":"PROJCS[...]","pointGeom":{"type":"Point","coordinates":[9.15,45.25,0.0]},"polygonGeom":{"type":"Polygon","coordinates":[[[9.1,45.2,0.0],[9.2,45.2,0.0],[9.2,45.3,0.0],[9.1,45.3,0.0],[9.1,45.2,0.0]]]}}}
{"id":8,"op":"thumbnail","path":"/data/ds/photo.jpg","out":"/tmp/ddb/req-1/photo.webp","params":{"size":256}}
{"id":8,"ok":true,"result":{"bytes":9120}}
{"id":9,"op":"probe","path":"/data/ds/notes.tif","params":{"kind":"raster"}}
{"id":9,"ok":false,"error":"unreadable","message":"Cannot open /data/ds/notes.tif for reading"}
not json
{"id":null,"ok":false,"error":"internal","message":"not a valid request: not a valid JSON line: the request"}
```

(The first response is shortened.)

## 9. Confinement of the workers

A worker, or the process of `--request`, restricts itself before it opens the file of its request.
How depends on the host, and the environment variable `DDB_GDAL_SANDBOX` says what to do about a
layer the host lacks:

| Value | Behaviour |
| --- | --- |
| `best-effort` (default, also for an empty or unknown value, which is named once on standard error) | Applies the layers the host has. The server writes one warning at start that names the others. |
| `strict` | Every layer must be there. `--serve` exits with status 3 at start and names the missing layer; `--request` answers with `error: "internal"`, naming it, and runs nothing. |
| `off` | Applies no layer: only the limits of the host (and its `ulimit`) hold. The process boundary stays. The server says once that it is not confined. |

What a worker may do once confined (Linux; README.md has the details and the other systems):

* **Read**, for a probe of kind `video` and for a `track`, the video and the named subtitle
  file alone, not their folders. For every other request, the folder of `path`; the folders of the `source` and `sidecar` params, of the
  `inputs` of `copc`, `rasterShapes` and `crsProbe` and of the sources of `resizeImages` and of the `inputs` of `mergeBands` and `mergePreview`, the `reference` of `align` and `alignValidation`; the folders of the data of GDAL and PROJ, of the files libddb ships and of
  the program, and of the libraries it loaded; the user directory of PROJ; the system files it needs (`/proc/self`, `/dev/null`,
  `/dev/urandom`, `/etc/localtime`, the time zone data). Nothing else.
* **Write** in the folder `out` lies in (the folder `out` is, for `vector`, `resizeImages` and `convertModel`), which the client made
  for the request and which must exist. Nothing else.
* **Not** open a network socket, start a program or another process (a thread is allowed), leave
  its process group, trace another process or signal another process.
* **Limits**, set for each request from its operation: cpu time below the client's wait (25 s for
  `probe`, `thumbnail` and `photoTile`, 110 s for `normalize`; `cog`, `copc`, `vector`, `geoproject`, `mask`, `rasterShapes`, `resizeImages`, `mergeBands`, `mergePreview`, `align`, `alignValidation`, `statistics`, `validate`, `convertModel`, `crsProbe`, `setCrs` and `track` the run time
  of the client for each thread), address space (a share of the memory of the machine or its
  container; for `copc` plus the size of its point clouds, which the builder maps whole), the size of a file written, open files, no core files. A limit the process already
  has from its starter (`ulimit`, a container) is never raised. The cpu time of a process is that
  of all its threads, so `probe`, `thumbnail`, `photoTile` and `normalize` run GDAL on one thread
  (`GDAL_NUM_THREADS` 1, whatever the environment says): a format GDAL decodes on one thread per CPU
  (JPEG 2000, a VRT of several files) would reach the limit after a fraction of the time.

A worker that goes past a limit ends with `error: "limit"`: an allocation that fails in GDAL, a
worker the system ends for its cpu time or the size of a file. A one-shot process ended that way
writes no response; the client reads the signal (`SIGXCPU`, `SIGXFSZ`).

The heap of glibc's allocator is the client's to bound, with `MALLOC_ARENA_MAX` in the environment
it starts the program with (the allocator reads it once, at the start). A worker of `--serve` runs
its request on one thread and many workers run at once: `2` keeps the heap of each small. A
`--request` of `cog`, `copc` or `vector` runs `threads` threads that allocate all the time; with two arenas
they wait on each other's locks (a vector build of a few MB on 32 threads took ten times as long,
most of it in the kernel), so it gets one arena per thread plus one: `threads + 1`.

On Windows the server runs the requests itself, in a Job Object (memory, one process, no access to
the desktop) and at low integrity, and a thread of the server watches the cpu time of each request:
past the limit of its operation the request is answered with `error: "limit"` and the server exits
with status 4 (a client starts another for the next request); it can write only in folders that carry a low integrity label,
which the client puts on the folder of `out` when it makes it.

`gdal-util --sandbox-report` is the check to run on a production host: every line must say `active`.
