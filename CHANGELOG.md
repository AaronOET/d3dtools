# Changelog

## 0.41.3

- **ncts2shp**: much faster mask removal (`-r` / `--remove`). The mesh faces that intersect a mask are now found once, with a spatial index (STRtree) queried by every mask polygon, and the `<folder>_RM` layers are written directly without those faces, as `fou2shp` does. Before, every written shapefile was read back and each polygon was tested against the union of all masks. On a 250 000-face mesh with a 5 000-polygon mask, the removal step went from about 380 s to 11 s; the output is the same. Writing each layer is also about 20 % faster. The removal now prints the number of polygons removed per layer.

## 0.41.2

- **eval_plot**: the plot title now starts with the sensor's `通報類型` value from the `--obs` layer instead of the fixed `IoT Sensor` (e.g. `淹水通報 A01  (...)`); a layer without that field, or a sensor with it empty, keeps `IoT Sensor`. Output file names (`IOT_<id>.png`) are unchanged.

## 0.41.1

- **fou2mfd** and **fou2shp** now open FOU NetCDF files whose folder or file name contains non-ASCII (e.g. 繁體中文) characters, such as `D:\專案\淹水模擬_fou.nc`; before, netCDF-C stopped them with `OSError: [Errno 22] Invalid argument`. As in `ncts2shp`, such a file is opened through its Windows 8.3 short path or, when that is not available, a temporary ASCII-named hard link next to it (no copy; removed afterwards). The helper is now shared as `ncutils.open_dataset()` (still importable from `d3dtools.ncts2shp`).

## 0.41.0

- Renamed **expgrid** to **expmsh** (module `d3dtools.expmsh`, command `expmsh`), in line with `ras2msh` / `rasmshint`. The output now goes to `./MESH/<netfile>.nc` by default, keeping the input file name (was `./<netfile>_2d.nc`; the `MESH` folder is created if missing), so it sits next to the meshes `ras2msh` writes; new `-of/--output-folder` picks another folder, `-o` still sets the file. Other options and behaviour are unchanged. The `expgrid` command and `d3dtools.expgrid` module are gone; use `expmsh`.

- Tools that take a model input folder (`expmsh`, `orthochk`, `alignncrain`, `otstep`, `itstep`, `simtime`) now ignore the time-stamped `.mdu` backups (`<name>_backup_<yyyymmdd>_<HHMMSS>.mdu`, left by `intdata` / `rasmshint`) when looking for the folder's one `.mdu`; before, such a backup made the folder fail with "expected exactly one .mdu". New helper `mduutils.model_mdus()`.

- Added **rasmshint** (from `prototype/DEV/interp_mesh_to_fm_project.py`): `rasmshint <project.dsproj | input-folder | model.mdu> <mesh_net.nc> <raster.tif>` interpolates a GeoTIFF onto a 2D UGRID mesh (e.g. from `ras2msh`) and writes it into the model's net file in place of its 2D mesh, with `<mesh>_face_z` / `<mesh>_node_z` (`--face-method`, `--node-method`; no data -> the mesh's existing z, else `--fill-value`, default -999). The 1D network is copied unchanged and the 1D2D links are re-attached to the new cell holding the old linked cell's centre; links outside the new mesh are dropped together with their ids / contact types (reported). `BedlevType` is set from `--bedlev-location` / `--node-bedlevtype` unless `--keep-mdu`. The net file and .mdu are backed up as `<name>_backup_<yyyymmdd>_<HHMMSS>.<ext>`. Unlike the prototype: the model, mesh and raster are positional (`--dsproj` / `--mdu` / `--mesh` / `--raster` are gone), a project with several models takes `-m <name>`, `--check` reports the interpolation and the link re-attachment without writing, the link re-attachment uses a cKDTree (fast for large meshes), link entries pointing to no valid cell are dropped instead of indexing a wrong cell, the mesh file may not be the model's own net file, the .mdu keeps its encoding and `BedlevType` is set in `[geometry]` (added if missing), and errors are raised as exceptions in the Python API. The raster sampling / interpolation code is shared with `intdata`. New Python API: `interpolate_mesh()`, `build_net()`, `reattach_links()`, `locate_faces()`, `order_inputs()`. The mesh and raster may also be given the other way round (`<model> <raster.tif> <mesh_net.nc>`): a GeoTIFF as the mesh with a `.nc` as the raster is swapped (with a note). A file that is not a georeferenced raster (no band, or no geotransform / CRS) now gives a clear error in `ras2msh`, `intdata` and `rasmshint` instead of an `IndexError` from rasterio.

- Added **intdata** (from `prototype/DEV/interp_data_to_fm.py`): interpolates a GeoTIFF onto the 2D cells of a D-Flow FM / D-HYDRO (1D2D) model, `intdata <project.dsproj | input-folder | model.mdu> <raster.tif> -q <quantity>`. `bedlevel` writes `mesh2d_face_z` / `mesh2d_node_z` into the net file and sets `BedlevType` (`--bedlev-location`, `--node-bedlevtype`, `--node-method`); `waterlevel`, `roughness`, `viscosity`, `diffusivity` and `infiltration` are written as cell-centre samples plus an `[Initial]` / `[Parameter]` block with `interpolationMethod = averaging`, `locationType = 2d` in the initial-field file (created and linked if missing; an existing block of the quantity is replaced), so the 1D network is never touched. Roughness also sets `UnifFrictType` (`--friction-type`) or goes into an old-format `.ext` with `IFRCTYP` (`--target ext`); infiltration sets `[grw] Infiltrationmodel = 2`. Options `--method` (mean / median / min / max / bilinear / nearest), `--factor`, `--fill-value`, `--nodata`, `--samples-name`, `--keep-mdu`. Changed files are backed up as `<name>_backup_<yyyymmdd>_<HHMMSS>.<ext>` (removed by `clrbak`). Unlike the prototype: the model and raster are positional (`-d` / `--mdu` / `-r` are gone), a project with several models takes `-m <name>`, `--check` reports without writing, `_backup_` / partition `.mdu` copies are ignored when looking for the model, an empty `.mdu` key gets a space after `=` when filled, the .mdu keeps its encoding, the raster reader is shared with `ras2msh`, and errors are raised as exceptions in the Python API. New Python API: `interpolate()`, `cell_values()`, `Raster`, `read_mesh2d()`, `write_bedlevel()`, `find_mdus()`.

- Added **ras2msh** (from `prototype/DEV/make_standalone_mesh.py`): creates a standalone regular 2D D-Flow FM mesh (UGRID `*_net.nc`) from a GeoTIFF. Cells of `--dx` x `--dy` m (dy defaults to dx) are aligned to the raster's top-left corner and kept where at least `--min-valid-fraction` (default 0.5) lies on valid data; node bed levels (`mesh2d_node_z`, `--no-z` to leave out) are the mean of the adjacent cells, `--xyz` also writes the cell-centre levels as an `x y z` samples file. The CRS comes from the raster (`--epsg` to set / override, EPSG:3826 if none). Output defaults to `./MESH/<raster>_<size>_net.nc` (`-of` for another folder, `-o` for a file; an existing output needs `-f`), and `--check` prints the summary without writing. Unlike the prototype, the default output folder is relative to the current folder (not the script), the overwrite flag is `-f` and errors are raised as exceptions in the Python API. New Python API: `raster_to_mesh()`, `read_raster()`, `build_mesh()`, `write_net()`, `crs_attrs()`.

## 0.40.8

- **clrbak**: also removes time-stamped backup copies named `<name>_backup_<yyyymmdd>_<HHMMSS>.<ext>`, e.g. `FlowFM_net_backup_20261120_215602.nc`, `FrictionCoefficient_backup_20261120_215708.xyz`, `initialFields_backup_20261120_215727.ini` (the stamp must be exactly 8 + 6 digits, so a file merely containing `_backup_` is kept). `*.bak` / `*.bak<number>` are removed as before.

## 0.40.7

- Renamed **mk2d** to **rm1d** (module `d3dtools.rm1d`, command `rm1d`), in line with `rm1dch` / `rm1dsw`: it removes the entire 1D network (`--target all`). Options and behaviour are unchanged. The `mk2d` command and `d3dtools.mk2d` module are gone; use `rm1d`.

## 0.40.6

- **ncrain**: new `--sfincs` writes a SFINCS precipitation file (`netamprfile`) instead of a D-Flow FM rainfall file: variable `Precipitation` `(time, y, x)` in mm/hr (the CSV values, as for D-Flow FM) on 1D ascending `x` / `y`, `time` in minutes since midnight of the first time stamp, a `crs` variable (`epsg_code`, `crs_wkt`) taken from `THIESSEN.shp` (not fixed to EPSG:3826), and no 2D lat / lon. Cells outside the thiessen polygons are set to 0, since SFINCS does not accept missing values. Point `netamprfile` in `sfincs.inp` to it; `ncraininfo <file> --inp sfincs.inp` checks it against the model. Python API: `generate(sfincs=True)`, `generate_all(sfincs=True)`. The D-Flow FM output is unchanged.

## 0.40.5

- **ncraininfo**: reads SFINCS rainfall files (`netamprfile`, e.g. HydroMT-SFINCS's `precip_2d.nc`): the variable `Precipitation` is found (variable names now also match case-insensitively), read as mm/hr when it has no `units`, and the CRS is now also taken from a variable named in `coordinates` (rioxarray's `spatial_ref`, from its `crs_wkt`) or a `spatial_ref` / `crs` variable, shown as `EPSG:<code> (<name>)`. Such a file also gets a **SFINCS check**: variable `Precipitation`, dimensions `(time, y, x)`, 1D monotonic and regular `x` / `y`, `time` in `<unit> since <date>`, units mm/hr, no missing / negative values. With `--inp sfincs.inp` (or a `sfincs.inp` next to the file) it also checks the `netamprfile` name, that the rain covers `tstart` .. `tstop` and the model domain (`x0`, `y0`, `dx`, `dy`, `mmax`, `nmax`, `rotation`), and the EPSG code. `--sfincs` runs the check for any file; the exit code is 1 when the check finds an error. New Python API: `check_sfincs()`, `format_sfincs_check()`, `read_sfincs_inp()`, `find_crs()`.

## 0.40.4

- **xyz2shp**: also reads SFINCS observation-point (`.obs`) and discharge-source (`.src`) files (`x y ["name"]` per line, whitespace or tab separated; `#`/`!` comment lines skipped) and writes them as 2D point shapefiles with a `NAME` field (the quoted name, else `<stem>_<n>`), named `<stem>_obs.shp` / `<stem>_src.shp` so both can sit in one folder, e.g. `xyz2shp -i sfincs.obs` -> `SHP_XYZ/sfincs_obs.shp`. `-if` picks up `.obs`/`.src` files too. New Python API: `read_sfincs_points()`.

## 0.40.3

- **foustrip1d**: the output keeps the name of the input: `FOU_2D/<name>.nc` (was `FOU_2D/<name>_2d.nc`), e.g. `FOU/TPE_TM_0000_fou.nc` -> `FOU_2D/TPE_TM_0000_fou.nc`. `--suffix` now defaults to none; `--suffix _2d` gives the old names. Since the output would then overwrite the input, `-of ""` (next to the inputs) needs a `--suffix`, and an output that would be the input itself (e.g. `foustrip1d FOU_2D`) is still refused.

## 0.40.2

- Added **mrgshp** (from `prototype/mergeshp/merge_shp.py`): merges the shapefiles of `SHP0000`, `SHP0001`, ... folders (e.g. `fou2shp` / `ncts2shp` output per D-Flow FM partition) into one `SHP` folder (`<root>/SHP`, `-of` for another), layer by layer (same file name; `--layers` for only some). Identical polygons (normalised, coordinates rounded to `--decimals`, default 3 = 1 mm) are kept once, and a polygon that overlaps an already-kept polygon by more than `--overlap` (default 0.5) of the smaller polygon's area is dropped; the lower-numbered folder wins. Each feature gets a `SRC_PART` field with its folder number. Unlike the prototype, only polygons of different folders are tested for overlap (the cells of one mesh do not overlap), which is much faster for a large mesh; invalid polygons are repaired keeping only their polygon parts (so the shapefile can always be written); a layer that is empty in every folder is still written (empty, same fields), and the default root is the current folder. New Python API: `mrgshp()`, `merge_layer()`, `find_inputs()`.

## 0.40.1

- **evaluate_sensor2** (`eval_iot`) (from `prototype/eval_update/evaluate_sensor2.py`): the buffer radius is now based on the mesh by default: radius = `--mesh-factor` x the edge length of the `--mesh` cell (default `SHP/SIM_ALL.shp`, a polygon of every mesh cell, e.g. from `fou2mfd -t 0 -o SIM_ALL`) that holds the sensor. A triangle uses its longest edge, other cells their mean edge (the side of a square); hanging nodes are ignored. A sensor on a shared edge takes the smallest cell, one outside the mesh the nearest cell (with a warning). The factor is per `來源說` / `通報類型` source, default `淹水感測=4 EMIC=6`; `--mesh-factor` replaces it, and sources not listed get radius 0 (point). The buffer file gets a `mesh_edge` column next to `buf_r` / `buf_area`. `--mesh ""` uses the fixed `--buffer` / `--buffer-by-source` radii as before; so does a run without `SHP/SIM_ALL.shp` (with a note), while another `--mesh` file that does not exist is an error. Faster mesh lookup (from `prototype/eval_update2/evaluate_sensor2.py`): the mesh CRS is read from the file header instead of loading the file, and when a GeoPackage copy with the same name sits next to a shapefile mesh (e.g. `SHP/SIM_ALL.gpkg`) and is newer than it, that copy is used: its spatial index lets each sensor's cell be read through a small window instead of scanning the whole shapefile (a stale copy is ignored). New Python API: `confusion_matrix(mesh_path=..., mesh_factor=...)` (pass `mesh_path=None` to use `buffer_radius`), `mesh_edge_length()`.
- **eval_plot** (from `prototype/eval_update/eval_plot.py`): each map's extent now follows the sensor's buffer radius r (its `buf_r`, else half the size of its buffer polygon, else `--buffer`): `--extent-factor` (default `8 6`) x r wide / high, e.g. 160 m x 120 m for r = 20 m; the title shows it. `--extent W H` still gives a fixed size in metres for every map (it was 150 m x 120 m by default). `--zoom` now defaults to `auto`: the lowest OpenStreetMap zoom whose tiles are at least as fine as the PNG (from the map width and `--dpi`), at most 19, so large maps download far fewer tiles; an integer 1-19 fixes it. New `--no-depth-labels` (from `prototype/eval_update3/eval_plot.py`) leaves out the depth (m) numbers on the cells under the sensor's buffer, e.g. for a large buffer over many small cells. New Python API: `plot_sensors(extent=None, extent_factor=(8, 6), zoom="auto", depth_labels=True)`, `auto_zoom()`.
- **fou2shp** (from `prototype/fou_update/fou2shp_fast.py`): much faster. The shapefiles are now built with numpy for all faces at once instead of one face at a time through pyshp, with byte-identical output (same `.shp` / `.shx` / `.prj` / `.dbf`); on an 840,000-face mesh the three layers take about 3 s instead of 21 s. `-r` / `--remove` tests the mesh faces against the masks with a spatial index (STRtree) and writes the `_RM` copies directly, instead of reading each written layer back and testing it against the union of all masks (same faces removed, about 4 s instead of 29 s); a mask in another CRS is reprojected to EPSG:3826. New `-a` / `--all` also writes `SIM_ALL.shp`, every mesh face with its depth (NULL where the value is missing), e.g. as the `eval_iot --mesh`; with `--remove` it gets an `_RM` copy too. `fou2mfd` uses the same faster writer. Unlike the prototype, a face whose node list has a fill value between valid nodes is still written (its valid nodes in order, as before) instead of stopping the run. `write_threshold_shp()` takes `threshold=None` (every face) and `exclude=` (a boolean face mask) and returns the number of faces written; new `faces_intersecting_masks()`.
- **ncts2shp**: new `-a` / `--all`, as in `fou2shp`: also writes `SIM_ALL.shp`, every mesh face with its max depth over time (`max_dep`, NULL for a face without any value), e.g. as the `eval_iot --mesh`; with `-r` / `--remove` it gets an `_RM` copy too. Python API: `ncts2shp(write_all=True)`; `write_threshold_shp()` takes `threshold=None` (every face).

## 0.39.2

- Faster start-up of every command: `import d3dtools` no longer imports all tool modules (and with them pandas, geopandas, rasterio, matplotlib, scipy, ...) up front. Each tool module is now imported on first use, so `d3dtools -v` / `d3dtools -h` start in about 0.1 s instead of 2 s (over 10 s on a cold first run), and a tool such as `fou2shp` only loads the libraries it needs itself. `d3dtools.fou2shp`, `from d3dtools import fou2shp` and `from d3dtools import *` work as before.

## 0.39.1

- **ncts2shp**: a face is now written to a threshold layer when its max depth is **>=** the threshold (was **>**), matching `fou2shp` / `fou2mfd` since 0.39.0: `SIM_thrd125` / `SIM_thrd300` / `SIM_thrd475` hold the faces with max depth >= 0.125 / 0.3 / 0.475 m. A face of exactly 0.3 m max depth, for example, is now in `SIM_thrd300`.

## 0.39.0

- **fou2shp** and **fou2mfd**: a face is now written to a threshold layer when its depth is **>=** the threshold (was **>**): `SIM_thrd125` / `SIM_thrd300` / `SIM_thrd475` hold the faces with depth >= 0.125 / 0.3 / 0.475 m, and `fou2mfd -t 0.3` the faces >= 0.3 m. A face of exactly 0.3 m deep, for example, is now in `SIM_thrd300` (before only in `SIM_thrd125`). `ncts2shp` is unchanged (still > threshold).
- Added **foustrip1d** (from `prototype/FOU/strip1d.py`): copies Delft3D FM NetCDF output (`*_fou.nc`, `*_map.nc`) without the 1D network and 1D2D links, so a 1D2D model's output opens as a pure 2D UGRID file (e.g. a QGIS mesh layer). The variables `mesh1d*`, `network*`, `links*` and `composite_mesh` are removed; everything else (`Mesh2d*`, projection, time, global and variable attributes including `_FillValue`) is copied bit-identical (no masking / scaling), in the same NetCDF format as the input, with only the dimensions still in use (unlimited ones stay unlimited). The output is `FOU_2D/<name>_2d.nc`, in a `FOU_2D` folder in the current folder, created if missing (`--suffix` for another suffix, `-of` for another folder, `-of ""` for next to each input, `-o` for a single input). Inputs can be files, folders (every `*_fou.nc` in them, `--pattern` for others, default: the current folder) or glob patterns; earlier `*_2d.nc` outputs are skipped. `--check` lists the variables that would be removed without writing, `--no-overwrite` skips existing outputs. Unlike the prototype, the data is copied in slabs (at most 256 MB at a time) instead of whole variables, a failed copy leaves no partial file, and non-ASCII (e.g. Chinese) paths work. New Python API: `strip1d()`, `find_inputs()`.

## 0.38.1

- **eval_plot**: TP / FN / FP / TN are now counted on the buffer layer (`--buffer-file` / `--buffer-layer`) instead of the sensor points: every buffer feature is tested with its own depth and geometry, as `evaluate_sensor2` does, so the matrix matches `eval_iot` for the same buffers (e.g. buffers made with another `--buffer` radius, per-source radii, or radius 0 points). Accuracy is (TP + TN) over all buffer features, including those without a depth (as in `eval_iot`; the count is printed). The matrix now always covers the whole buffer layer, also with `--ids` (before, only the selected sensors). A sensor without a buffer feature gets a "Not in buffer layer (not counted)" badge. Without a buffer file, `--buffer` m circles around every sensor are counted. A buffer layer without the depth field takes it from the sensor layer by ID.
- **evaluate_sensor2** (`eval_iot`): the buffered sensor areas are now saved as GeoJSON by default: `--output-buffer` defaults to `SHP/IOT_BUFFER.geojson` (was `SHP/IOT_BUFFER.gpkg`; for a GeoPackage `--obs` it goes to `GPKG/IOT_BUFFER.geojson`). A GeoJSON is written in EPSG:4326 (WGS84), as the GeoJSON standard requires; `buf_r` / `buf_area` stay in metres / m2, and an existing file is replaced. Give `--output-buffer SHP/IOT_BUFFER.gpkg` for the old output. **eval_plot** reads the buffers from the new default files, and from the older `IOT_BUFFER.gpkg` in the same folder when there is no `.geojson`.
- **evaluate_sensor2** (`eval_iot`) and **eval_plot**: `--obs` (`obs_path` / `obs`) also takes a GeoJSON file (`*.geojson`, EPSG:4326, reprojected to EPSG:3826 like any EPSG:4326 input). Depth values stored as text (`"37"`, common in GeoJSON exports) are now converted to numbers in both tools; before they stopped the run with `'>=' not supported between instances of 'str' and 'int'`. Text that is not a number counts as missing, with a warning. `--output-buffer` / `output_buffer_area` can write a GeoJSON (`*.geojson`), which `eval_plot --buffer-file` reads. New helper `evaluate_sensor2.numeric_depth()`.
- **eval_plot**: `--obs` now also takes a GeoPackage (`*.gpkg`), like `eval_iot`. For a GeoPackage `--obs`, the buffers are read by default from `GPKG/IOT_BUFFER.gpkg`, where `eval_iot` writes them in that case (falling back to `SHP/IOT_BUFFER.gpkg` when it does not exist); `--buffer-file` still overrides it. New `--obs-layer` / `--buffer-layer` pick the layer of a multi-layer GeoPackage (default: the first, with a note listing the others). Sensors stored as MultiPoint (or polygons) are plotted at a point inside them, and IDs are compared as text, so numeric IDs match `--ids`. `plot_sensors()` gets `obs_layer` / `buffer_layer`, and its `buffer_file` defaults to `"auto"`.

## 0.38.0

- Added **eval_plot** (from `prototype/eval_chk/plot_iot_sensors.py`): draws one map PNG per IoT sensor of an `evaluate_sensor2` (`eval_iot`) run (`PLOTS/IOT_<id>.png`, `-of` for another folder): the sensor point, its buffer (`--buffer-file`, default `SHP/IOT_BUFFER.gpkg` written by `eval_iot`; sensors without one get a `--buffer` m circle, default 20), the neighbouring buffers, the simulated flood cells coloured by depth and an OpenStreetMap basemap, over a 150 m x 120 m extent (`--extent`). As in `eval_iot`, sensors with depth (`最大深*`, or `--depth-field`) >= `--thresh-iot` (default 30 cm) are shown and tested on `--sim-low` (`SHP/SIM_thrd125.shp`), the others on `--sim-high` (`SHP/SIM_thrd475.shp`); each map gets the sensor's TP / FN / FP / TN badge, the overall confusion matrix (accuracy, recall) and the depth (m) of the cells under the buffer. The cell value is read from `Val_1`, `fou_dep` (`fou2shp` / `fou2mfd`) or `max_dep` (`ncts2shp`). `--ids` plots only some sensors (the confusion matrix then covers just those), `--id-field` sets the ID column (default `序號`). The basemap needs `contextily` (optional: `pip install contextily`), with tiles cached in `--tile-cache` (default `.tile_cache`); without it, or with `--no-basemap`, the maps are drawn without one. New Python API: `plot_sensors()`.
- Added **ncts2shp** (from `prototype/eval_chk/event2shp.py`): writes threshold flood-extent shapefiles from a Delft3D FM map output time series instead of the FOU output. The maximum of `Mesh2d_waterdepth` over all time steps (auto-detected, also `mesh2d_` / `*_waterdepth`; `--var` for another) is computed per face, reading `--chunk` time steps at a time (default 50) to limit memory, and the faces deeper than each threshold go to `SIM_thrd<mm>.shp` in `-of` (default `SHP`) with attribute `max_dep` and an EPSG:3826 `.prj`. Default thresholds 0.125 / 0.3 / 0.475 m as in `fou2shp`; `-t` gives others. `-r` / `--remove` (mask removal, copies in `<folder>_RM`) works as in `fou2shp`. Default input `NC/FlowFM_map.nc`. Non-ASCII (e.g. Chinese) file and folder names are opened through the Windows short path or a temporary hard link. New Python API: `ncts2shp()`, `max_depth()`.

## 0.37.4

- **evaluate_sensor2**: the `confusion_matrix()` keyword `output_buffer_shp` is renamed to `output_buffer_area`, since the buffered sensor areas can also be written as a GeoPackage (`*.gpkg`). Code that calls `output_buffer_shp=` has to switch to the new name. The command line `--output-buffer` option is unchanged, and its help now has examples for a custom output file and for `--output-buffer ""` (do not save the buffers).

## 0.37.3

- **evaluate_sensor2**: the Python API `confusion_matrix()` now also defaults `depth_threshold` to 30 cm (was 10 cm), matching the `--thresh-iot` default of the command line since 0.37.2. Pass `depth_threshold=10` for the old behaviour.

## 0.37.2

- **evaluate_sensor2** (`eval_iot`): `--thresh-iot` now defaults to 30 cm instead of 10 cm, so a sensor counts as flooded from 30 cm water depth unless another threshold is given (e.g. `--thresh-iot 10` for the old behaviour).

## 0.37.1

- **alignncrain**: `--pad-end` now defaults to 0, so `TStop` is the last rainfall time stamp; previously the run was extended by one rainfall time step. Give `--pad-end <seconds>` (e.g. `--pad-end 3600` for hourly rainfall) to get the old behaviour. `align(pad_end=...)` defaults to 0 as well (`None` also means 0).

## 0.37.0

- Added **ncraininfo**: shows what is in a NetCDF rainfall file (e.g. from `ncrain`): the start and end time, the time step (median interval, with a warning listing the steps when they are irregular), the number of steps and duration, the grid (size, cell size, extent, CRS from the `grid_mapping` variable) and the number of masked values. A per-step table gives the domain mean / max rainfall and the share of wet cells, with a bar chart of the mean (hyetograph; `--no-bars` leaves it out), followed by the total rainfall: domain mean, min / max cell and where the max falls, or that the total is the same in every cell (design storm). Rate units (`mm/hr`, `mm/day`, `mm/s`) are multiplied by the time step for the totals. `--plot` shows a hyetograph (domain mean and max cell per step; each bar spans the step from its time stamp to the next one, and the max-cell point sits at the end of that step) and a map of the total rainfall, or of the peak step when the total is uniform; `-o rain.png` saves it. The window uses the Tk backend (unless `MPLBACKEND` is set), because the default Qt backend aborts the process in envs whose Qt platform plugin cannot load (`qt.qpa.plugin: Could not load the Qt platform plugin "windows"`). The rainfall and time variables are found automatically (`rainfall`, `rain`, `precipitation`, ... / `time`) or given with `--var` / `--time-var`. Works with non-ASCII folder paths. New Python API: `get_info()`, `format_info()`, `plot_info()`.

## 0.36.0

- Added **fou2mfd**: like `fou2shp`, but writes only the shapefile of one flood threshold — the faces whose `Mesh2d_fourier002_max_depth` is deeper than `-t` / `--threshold` metres (default 0.3) — instead of the three layers threshold and -/+ 0.175 m. Output `SIM_thrd<mm>.shp` in `-of` (default `SHP`), e.g. 0.3 m -> `SIM_thrd300`; `-o` sets another name. `--var` and `-r` / `--remove` (mask removal, copy in `<folder>_RM`) work as in `fou2shp`, whose shapefile writer it reuses. New Python API: `fou2mfd()`.
- Added **cpproj**: copies a Delft3D FM Suite project (`.dsproj` + `.dsproj_data`) without the model output. Every folder named `output` is left out (and created empty in the copy) as are `DFM_OUTPUT_<model>` folders; empty input folders are kept. The project file stores its paths relative to the data folder, so the copy can get a new name and the data folder is renamed to match. The destination is a new `.dsproj`, an existing folder (the name is kept) or, by default, `<project>_copy.dsproj` next to the source; an existing destination is never overwritten. `-x` / `--exclude` leaves out more files / folders by name pattern (e.g. `"*.bak*"`), `--check` lists what would be copied and skipped. New Python API: `copy_project()`.
- Added **simtime**: shows or changes the simulation period of a D-Flow FM model: `RefDate`, `TStart` and `TStop` in the `[time]` section of the `.mdu`, shown with the start / stop date-times (from `Tunit`) and the duration, plus warnings (stop not after start, start before `RefDate`, period not a multiple of `DtUser`, `StartDateTime` / `StopDateTime` overriding). `-s` / `-e` take a date-time (`20240725120000`, `"2024-07-25 12:00"`) or an offset from `RefDate` (`43200`, `12h`); `-d` sets the stop from the start; a new start alone keeps the length. `-r` changes `RefDate` and moves the period with it, or keeps the date-times with `--keep-times`. `StartDateTime` / `StopDateTime` are updated too when set. `-i` shows the period and prompts for new values, with a confirmation before writing. Accepts a `.mdu`, a model input folder or a `.dsproj` (every `.mdu` in its data folder, partitioned `_NNNN.mdu` skipped; `-m` picks one). `--check` shows the changes without writing, `--no-backup` skips the `<file>.bak` copy. New Python API: `get_period()`, `set_period()`, `find_mdus()`.

## 0.35.0

- Added **chkprog** (from `prototype/DIMR/chkprog.py`): checks the progress of a running D-Flow FM (1D2D) simulation, serial or MPI. The simulation period comes from the `[time]` section of the `.mdu`, the progress from the statistics lines in the `.dia` (or, before the first one, the last time in the his / map output, with the wall-clock time / ETA estimated from the "Modelinit finished at" line). Shows status, % complete, simulated time, wall-clock used / left with ETA, speed and time step; warns when nothing was written for `--stale` minutes (default 15) and lists the running `dimr` / `dflowfm` / `mpiexec` processes (`--no-procs` skips that). `--mode` picks serial or MPI (default auto: from the `<process>` count in the DIMR config or the newest `<model>_NNNN.dia` files), `-n` the number of ranks; in MPI mode every rank is listed. `-w [SEC]` refreshes until the run finishes or fails. Accepts a DIMR run folder (default: current folder), a `dimr_config.xml`, a model folder or a `.mdu`. Exit code 1 when the run stopped with an error. Works with non-ASCII folder paths (the NetCDF output is opened through `ncutils.open_nc()`). New Python API: `check()`, `report()`.

## 0.34.0

- Added **addvis** (from `prototype/DIMR/add_viscosity_mdu.py`): adds (or updates) `Viscosity = 1.0` in the `[physics]` section of every `.mdu` under a folder (recursively). An existing line is rewritten, otherwise the key is added after the last line of `[physics]`, lined up with the first key line of the section (`=` and trailing comment in the same columns); files without `[physics]` are skipped and the rest of the file is left byte-for-byte unchanged. Accepts a folder (default: current folder), a `.mdu` or a `.dsproj` (its `.dsproj_data` folder); `--value` sets another value, `--key` another key, `--check` (alias `--dry-run`) shows the changes without writing, `--no-backup` skips the `<file>.bak` copy. New Python API: `set_viscosity()`, `add_viscosity()`, `find_mdus()`.

## 0.33.1

- Renamed **makedimr** to **mkdimr** (module `d3dtools.mkdimr`, command `mkdimr`), in line with `mk2d`. The `makedimr` command and `d3dtools.makedimr` module are gone; use `mkdimr`.

## 0.33.0

- Added **setthreads** (from `prototype/DIMR/setthreads.py`): shows or changes the OpenMP threads and MPI processes of every `<component>` in a DIMR config. `-n` sets `<setting key="threads">` (inserted after `<workingDir>` when missing) and the `OMP_NUM_THREADS` user environment variable via `setx` (`--no-env` skips it); `-p` writes `<process>0 .. P-1</process>` and `<mpiCommunicator>` (`-c`, default `DFM_COMM_DFMWORLD`) after `<library>`, and without `-p` they are removed for a non-MPI run. Without `-n` / `-p` it prints the current settings. The file is edited as text (comments, BOM, layout kept) and written with CRLF line endings. Accepts a run folder (default: current folder) or the config file, also via `-f`; `--check` shows the change without writing, `--no-backup` skips the `<file>.bak` copy. New Python API: `get_settings()`, `set_threads()`, `set_omp_num_threads()`.
- Added **clrmpi** (from `prototype/DIMR/clrmpi.py`): deletes the partitioned (MPI) input and output of the D-Flow FM models in a DIMR run — `<model>_NNNN.mdu`, `<net>_NNNN_net.nc`, `DFM_interpreted_idomain_<net>_net.nc` and any `<model>_NNNN*` output in the working directory tree. Lists the files and their size and asks for confirmation; `-y` deletes without asking, `--check` (alias `--dry-run`) only lists. Accepts a run folder (default: current folder) or the config file, also via `-f`. New Python API: `find_mpi_files()`, `delete_files()`.
- New shared module `d3dtools.dimrutils` (`resolve_dimr()`, `read_dimr()`, `write_dimr()`, `tag_value()`, `dflowfm_models()`) used by `setthreads` and `clrmpi`. A run folder is searched for `dimr_config.xml`, then `dimr.xml`, then a single `.xml` with a `<dimrConfig>` root.

## 0.32.3

- **fou2shp**: the input NetCDF file can now be given positionally (`fou2shp NC/FlowFM_fou.nc`) and `-i` / `--input` is no longer required; without either it uses `NC/FlowFM_fou.nc`, as the README already said. Giving both with different paths is an error.

## 0.32.2

- **rmgrid**, **rmgriddimr**: the input path can now be given positionally (`rmgrid MyProject.dsproj`, `rmgriddimr C:/models/PT01`); `-i` / `--input` still works. Giving both with different paths is an error.

## 0.32.1

- README: GDAL installation note now says to pick the wheel that matches your Python version and platform (e.g. `cp312`, `win_amd64`) and how to install it with `pip`.

## 0.32.0

- Added **clrbak**: removes the backup files (`*.bak`, `*.bak2`, `*.bak3`, ...) that the tools leave in a Delft3D FM model input folder. Accepts a model input folder, a `.mdu` (its folder) or a `.dsproj` (its `.dsproj_data` folder, searched recursively); `-r` includes subfolders, `--check` lists the backups and their size without removing them. Files that cannot be removed (e.g. open in the FM Suite) are reported and give exit code 1. New Python API: `clear_backups()`.

## 0.31.1

- **alignncrain**: now also aligns the map output with the rainfall file: `MapInterval` in the `[output]` section is set to the rainfall time step, so a map is written at every rainfall time stamp. An output start / stop after the interval is dropped (it refers to the old period); a missing `MapInterval` is added after `HisInterval`. `--map-step` sets another interval (`600`, `10m`, `1h`), `--no-map` leaves `MapInterval` alone. New `align()` arguments: `map_interval`, `update_map`.
- `mduutils.insert_key()`: a new key is lined up with the `=` of the line it is inserted after.
- **alignncrain**: if the external forcing file does not exist, it is now created (with a `[General]` header and the rainfall `[Meteo]` block) instead of stopping with an error. If the `.mdu` has no `ExtForceFileNew` (empty, absent, or no `[external forcing]` section), it is set to `<mdu name>_bnd.ext` (e.g. `FM_model.mdu` -> `FM_model_bnd.ext`) and the ext file is created next to the `.mdu`; previously the ext step was skipped. `align()` returns a new `ext_created` flag. `--check` reports the new file without writing it.
- `mduutils.set_key()`: filling in a key whose value was empty (e.g. `ExtForceFileNew =        # comment`) now puts the value right after the `=` instead of just before the comment, so `alignncrain` writes `ExtForceFileNew = FM_model_bnd.ext` in the usual column. Applies to `otstep` and `itstep` too.
- Moved `insert_key()` out of `itstep` into `d3dtools.mduutils`; `itstep` and `alignncrain` both import it from there.

## 0.31.0

- Added **itstep**: shows or changes the user time step (`DtUser`), initial time step (`DtInit`) and maximum time step (`DtMax`) in the `[time]` section of a Delft3D FM `.mdu`. Without options it prints the three values (or the D-Flow FM default when a key is absent) and warns when `DtMax` > `DtUser`, `DtInit` > `DtMax`, or `HisInterval` / `MapInterval` is not a multiple of `DtUser`; `--user` / `--init` / `--max` set new values in seconds or with a unit (`60`, `1m`, `30s`). A key missing from the `.mdu` is added to `[time]`. Accepts a model input folder or a `.mdu`; `--check` shows the change without writing, `--no-backup` skips the `<file>.bak` copy. New Python API: `get_steps()`, `set_steps()`.
- Moved the `.mdu` helpers (`resolve_mdu()`, `read_lines()`, `write_lines()`, `get_key()`, `set_key()`, `fmt_num()`, `TUNIT_SECONDS`) out of `alignncrain`, and `parse_interval()` / `fmt_duration()` out of `otstep`, into a new shared module `d3dtools.mduutils`. `alignncrain`, `otstep` and `itstep` all import them from there, so `otstep` and `itstep` no longer depend on `alignncrain` (and `itstep` no longer depends on `otstep`).

## 0.30.0

- Added **otstep**: shows or changes the output time step of the his file (`HisInterval`) and the map file (`MapInterval`) in the `[output]` section of a Delft3D FM `.mdu`. Without options it prints both intervals, the simulation length and the number of output steps; `--his` / `--map` set new intervals in seconds or with a unit (`300`, `5m`, `1h`, `1d`; `0` = no output). Only the interval is replaced, an output start / stop after it is kept. Accepts a model input folder or a `.mdu`; `--check` shows the change without writing, `--no-backup` skips the `<file>.bak` copy. New Python API: `get_steps()`, `set_steps()`.

## 0.29.0

- Added **alignncrain** (from `prototype/align_mdu_time.py`): aligns the simulation period of a Delft3D FM model with a NetCDF rainfall file (e.g. from `ncrain`). Sets `RefDate`, `TStart` and `TStop` in the `[time]` section of the `.mdu` (in its `Tunit`), plus `StartDateTime` / `StopDateTime` when they are filled in; the stop time is the last rainfall time stamp plus `--pad-end` seconds (default one rainfall time step). Also points the rainfall `[Meteo]` block of `ExtForceFileNew` to the NetCDF file (`quantity`, `forcingFile`, `forcingFileType=netcdf`), appending a block if none exists; the quantity follows the rainfall units (`rainfall` for mm, `rainfall_rate` for rates) unless `--quantity` is given. Accepts a model input folder or a `.mdu`; `--no-ext` leaves the ext file alone, `--no-backup` skips the `<file>.bak` copies, `--check` shows the changes without writing. Works with non-ASCII folder paths. New Python API: `align()`.

## 0.28.0

- Added **expgrid**: exports the 2D grid (Mesh2d) of a Delft3D FM net file to a new 2D-only net file (default `./<netfile>_2d.nc`, e.g. `FlowFM_net.nc` -> `FlowFM_net_2d.nc`). The Mesh2d variables, the coordinate-system variable and the global attributes are copied as-is, except the cell bed levels (`Mesh2d_face_z`), which are cleared unless `-z`/`--face-z` is given; the 1D network, mesh1d, 1D2D links and composite mesh are dropped. The input is never modified. Accepts a model input folder, a `.mdu` or the `*_net.nc`; `-o` sets the output, `-f` overwrites it, `--mesh` names the 2D mesh variable, `--check` lists what would be kept / dropped. Works with non-ASCII folder paths. New Python API: `export_grid()`.
- Moved `open_nc()` (non-ASCII-safe `netCDF4.Dataset`) out of `rmlinks` into a new shared module `d3dtools.ncutils`; `rmlinks` and `expgrid` both import it from there.
- Moved `resolve_netfile()` and `find_mesh2d()` out of `orthochk` into `d3dtools.ncutils`; `orthochk` and `expgrid` both import them from there, so `expgrid` no longer depends on `orthochk`.

## 0.27.5

- **rmlinks**: net files whose folder path contains non-ASCII characters (e.g. Chinese) can now be opened and rewritten. netCDF-C cannot open such paths on Windows (`OSError: [Errno 22]`), so the file is opened by its bare name from inside its folder.

## 0.27.4

- **mk2d**, **rm1dch**, **rm1dsw**: `-h` now ends with example commands for each tool (check, dry run, and the options most often used with that tool) and a reminder to close the project in the FM Suite before running.

## 0.27.3

- **rmlinks**: `-h` now ends with example commands (check, dry run, net-file-only, `--type`, `--log`, `--keep-linkfile`) and a reminder to close the project in the FM Suite before running.

## 0.27.2

- **orthochk**: default output now goes to a `<netfile>_orthochk/` folder in the current working directory (created if needed) instead of next to the net file. An explicit `-o` path is still honoured, and its parent folder is created if missing.

## 0.27.0

- Added **orthochk**: locates non-orthogonal / problematic 2D cells in a Delft3D FM net file and exports them as a polygon shapefile (default `<netfile>_nonortho_cells.shp`). Orthogonality per internal edge uses the RGFGRID / D-Flow FM definition (`|cos|` of the angle between net link and flow link); cells are also flagged for the defects behind "network is not orthogonal" - coincident circumcentres, a flow link that misses its edge, a circumcentre outside its cell, non-convex / zero-area cells, and edges shared by more than 2 cells. Accepts a model input folder, a `.mdu` or the `*_net.nc`; `-t` sets the threshold (default 0.1), `--edges` adds a polyline shapefile of the offending edges, `--all` exports every cell, `--check` prints the summary only. New Python API: `check_orthogonality()`.
- Added `pyshp` to `requirements.txt` (already needed by `fou2shp`, now also by `orthochk`).

## 0.26.4

- Added **rm1dch**, **rm1dsw** and **mk2d**: split a Delft3D FM (D-HYDRO / FM Suite) 1D2D model by removing one part of the 1D network (and everything anchored on it - structures, cross sections, 1D2D links, boundary/lateral blocks, forcing records) while leaving the rest and the 2D grid intact. `rm1dch` removes the open 1D channels, `rm1dsw` removes the sewer system (pipes, sewer connections, manholes), and `mk2d` removes the entire 1D network for a 2D-only model; all three run the same engine and accept `--target {channel,sewer,all}` to switch direction. Where a kept sewer branch ran into a removed branch, a manhole is added automatically so the sewer keeps a proper outfall (`--no-outfall-manholes`, `--manhole-levels`, and related `--manhole-*` flags control this). `--check` reports what a model still contains without writing; `--dry-run` reports the plan; every rewritten file is first backed up to `<name>.bak`.
- Added **rmlinks**: removes only the 1D2D links from a Delft3D FM net file, leaving the 1D network, mesh1d, Mesh2d and every other input file untouched. `--type` restricts removal to specific link kinds (`lateral`, `longitudinal`, `street_inlet`, `roof_gutter`, `embedded`); `--check` lists the links present without writing.

## 0.26.3

- Added **makedimr**: builds a DIMR run folder (`dimr_config.xml` + `dflowfm/`) from a Delft3D FM Suite project (`.dsproj`), reading the FM model name and its data folder directly from the project file. The counterpart of `rmgriddimr`/`rsgriddimr`, which is what creates the run folder those tools operate on. `--model` picks a model when the project has several; `--out`/`--threads`/`--force` control the output folder, the `dimr_config.xml` threads setting, and whether an existing output folder is overwritten.

## 0.26.2

- `evaluate_sensor2`: When `--obs`/`obs_path` is a GeoPackage (`*.gpkg`), the buffer output is now written into a `GPKG` folder (created automatically if missing) instead of the directory given in `--output-buffer`/`output_buffer_shp`; only the output file's basename is kept.

## 0.26.1

- `evaluate_sensor` / `evaluate_sensor2`: Renamed the `--threshold` CLI flag to `--thresh-iot` for both tools. Not backward compatible with the previous `--threshold` flag; the Python API (`confusion_matrix`'s `depth_threshold` parameter) is unchanged.
- `evaluate_sensor2`: The source field lookup now also matches `通報類型` in addition to `來源說` (whichever is present in the observation data). The depth field is now resolved dynamically to any column whose name starts with `最大深`, instead of requiring an exact `最大深` column name. Observation data in EPSG:4326 is now automatically reprojected to EPSG:3826 before use. `--obs` and `--output-buffer` now also accept GeoPackage (`*.gpkg`) files, chosen by file extension.

## 0.26.0

- Added **rmgriddimr** and **rsgriddimr**: DIMR-run-folder counterparts of `rmgrid` and `rsgrid`, for models exported as `dimr.xml` + `dflowfm/` rather than saved as a `.dsproj` project. Processing is identical; only model location differs. `-i` (and `rsgriddimr -s`) accept a run folder, a `dimr.xml`, a `dflowfm` folder or an `.mdu` file, defaulting to the current directory; `rsgriddimr -s` also accepts a `.nc` net file directly. `rsgriddimr -f` restores GeoTIFF coverages as well as `*.xyz` samples, and resolves the quantity of an uninformatively named coverage (e.g. `RHI.tif`) from the iniField files of the model, of the backups `rmgriddimr` left behind, and of the `-s` source model.
- `rmgrid`: `--restore` now also restores the `IniFieldFile`, so the 2D roughness and infiltration blocks come back with the mesh. `rmgrid` backs the iniField file up as `<name>.ini.bak` before stripping its `locationType = 2d` blocks, and a `;`-separated list of iniField files in the MDU is now handled (previously only the first entry was read).
- `rmgrid`: `--restore` warns when an iniField backup is missing instead of silently restoring only the net file. It distinguishes a file whose 2D blocks were stripped without a backup (unrecoverable) from one that never had them removed (nothing to restore).
- `rmgrid`: `--force-backup` now refreshes the iniField `.bak` as well as the net file `.bak`; previously a stale iniField backup could never be updated. Without the flag an existing backup is kept and reported, since it holds the pre-removal state.
- `rmgrid`: Stripping the iniField file preserves its original line endings. A CRLF file written by D-HYDRO is no longer rewritten as LF.

## 0.25.4

- `rsgrid`: Added `-f`/`--fields` to restore the 2D spatial fields (infiltration capacity, roughness) that are lost along with the 2D mesh. Copies `*.xyz` sample files (and any `initialFields.ini` / roughness `*.ini`) from a fields directory (`-d`/`--fields-dir`, default: current directory) into the model's input folder and re-registers them in the MDU (`IniFieldFile`, `FrictFile`, `Infiltrationmodel`). The project's `initialFields.ini` is created if it has none, or updated in place (only the `dataFile` entries) if it has one. Sample files are matched to an iniField quantity by name; `-q`/`--quantity NAME=FILE` maps oddly named files explicitly. `-s`/`--source` is no longer required, so `rsgrid` can restore fields, the mesh, or both in one run. New Python API: `restore_fields()`.

## 0.25.3

- `getfacez`: Added `-p`/`--project` to resolve the NetCDF file from a D-Flow FM project instead of passing `--nc-file` explicitly. The project's `.mdu` is located under `<project>.dsproj_data/` and its `[geometry] NetFile` entry is used, the same way `rmgrid`/`rsgrid` do. `--project` accepts a `.dsproj` path, a bare project name, or a directory containing one `.dsproj`. `--nc-file` and `--project` are mutually exclusive, and if neither is given a single `.dsproj` in the current directory is used automatically. `extract_mesh2d_face_z()` gained a matching `project=` keyword.

## 0.25.2

- `getfacez`: Fixed `extract_mesh2d_face_z` to handle masked values in `Mesh2d_face_z` (now returns `NaN` instead of a masked value) and ensure extracted values are converted to plain `float`.

## 0.25.1

- `d3dtools`/`d3dtools-info`: Added the missing **rsgrid** entry to the `d3dtools -h` tool listing and `d3dtools rsgrid` detailed description (it was omitted when rsgrid was added in 0.25.0).

## 0.25.0

- Added **rsgrid**: restores the 2D computational mesh (including `Mesh2d_face_z` bed levels) into a D-Flow FM `.dsproj` project by cloning it from a source project's net file, while preserving the target's own 1D network. This is the inverse of `rmgrid`.

## 0.24.3

- `pli2shp` / `pliz2shp` / `pol2shp` / `xyz2shp`: Corrected the `-of`/`--output-folder` example in the CLI help text, which showed a lowercase `output` placeholder inconsistent with the `OUTPUT_DIR` placeholder used elsewhere.

## 0.24.2

- Renamed the output-folder CLI flag from `-o`/`--output` to `-of`/`--output-folder` for consistency across the package: `shp2ldb`, `shpbc2pli`/`shp2pli`, `shpblock2pol`/`shp2pol`, `shpdike2pliz`/`shp2pliz`, `shp2xyz`, `snorain`, `pli2shp`, `pliz2shp`, `pol2shp`, `xyz2shp`. Not backward compatible with the previous `-o` flags; the Python API (`convert()`/`*_to_shp()` functions) is unchanged.
- `fou2shp`: Renamed `--out-dir` (no short form) to `-of`/`--output-folder` to match the rest of the package. Not backward compatible with the previous `--out-dir` flag.

## 0.24.1

- `d3dtools`/`d3dtools-info`: Added `-v` as a short alias for `--version`.

## 0.24.0

- Changed **pliz2shp**: reworked to support single-file (`-i`) or folder (`-if`) input, `--crs`, and `-q`/`--quiet`; output now includes length, Z range, and per-attribute-column summaries. CLI flags and Python API (`pliz_to_shp`) are not backward compatible with the previous folder-only version.
- Added **pli2shp**: converts Delft3D polyline files (`.pli`/`.ldb`) to ESRI line Shapefiles.
- Added **pol2shp**: converts Delft3D/D-Flow FM `.pol` polygon files to ESRI polygon Shapefiles.
- Added **xyz2shp**: converts XYZ point files (`.xyz`/`.csv`) to ESRI point Shapefiles, with `-d`/`--dimension` to choose 2D or 3D output.

## 0.23.0

- Removed **transzone1** and **transzone2**: these tools and their CLI entry points have been removed from the package.

## 0.22.4

- `getfacez` / `getfacez2`: Fixed the non-UTF-8 shapefile fallback never actually kicking in — the retry read used Python's encoding name `'latin-1'`, which GDAL's Shapefile driver doesn't recognize, so it silently fell back to the `.cpg`-declared encoding and raised the same `UnicodeDecodeError` again. Now uses GDAL's recognized name (`'LATIN1'`), so shapefiles with a mismatched `.cpg`/actual encoding read successfully, dropping only the field(s) with undecodable names instead of failing entirely.
- `getfacez` / `getfacez2`: The warning listing skipped non-UTF-8 field names could itself crash with `UnicodeEncodeError` on consoles using a non-UTF-8 codepage (e.g. Windows cp950). It now prints with unsupported characters replaced instead of raising.

## 0.22.3

- `getfacez` / `getfacez2`: Print total processing time (in seconds) to the console after extraction completes.

## 0.22.2

- `getfacez` / `getfacez2`: Output column now uses the detected/specified ID field name (e.g. `StationName`) instead of always being labeled `Point_ID`, falling back to `Point_ID` only when no name field was found.

## 0.22.1

- `d3dtoolsenv.yaml`: Added missing `scipy` and `openpyxl` dependencies (used by `getfacez`/`getfacez2` and Excel export), bumped `shapely` to `>=2.0.0` to match `requirements.txt`, and removed the unused `glob2` pip dependency.

## 0.22.0

- Changed **getfacez**: now the spatial-index accelerated implementation. Uses a shapely `STRtree` for point-in-polygon matching and a scipy `cKDTree` for nearest-neighbor matching instead of scanning every mesh face for every observation point, which speeds up processing on large meshes. Same CLI arguments, Python API, and output format as before. Requires `scipy` and `shapely>=2.0.0` (bumped from `>=1.8.0`).
- Keep original version of code in **getfacez2** as a fallback option.
- `getfacez` / `getfacez2`: Added `-if`/`--id-field` to specify which shapefile field to use for point names instead of relying on auto-detection (`Name`, `name`, `NAME`, `id`, `ID`, `Id`). Raises a clear error listing available fields if the specified field doesn't exist.

## 0.21.0

- Added **transzone1**: extracts triangle mesh faces from a faces shapefile, buffers and dissolves them into a transition zone (`trans_zone.shp`), then selects and dissolves all faces intersecting that zone (`trans_zone_faces.shp`).
- Added **transzone2**: buffers `trans_zone_faces.shp` inward, selects FlowFM faces that lie fully within the buffered zone, and dissolves them into a transition zone core (`trans_zone_core.shp`).

## 0.20.3

- `fou2shp`: Renamed `--rm` to `-r`/`--remove` for consistency with CLI conventions. Short form `-r` and long form `--remove` are now both accepted.

## 0.20.2

- Expanded README examples and documentation for existing features.

## 0.20.1

- `fou2shp`: Fixed output directory suffix for mask-filtered shapefiles to use `_RM` (uppercase) consistently.

## 0.20.0

- `fou2shp`: Added `--rm MASK.shp [...]` argument to remove output polygons that intersect one or more mask shapefiles. Glob patterns are supported (e.g. `--rm SHP/*.shp`). Filtered copies of all threshold shapefiles are written to `<out-dir>_RM/`. Requires `geopandas`; a clear error is shown if it is not installed.

## 0.19.4

- `evaluate_sensor2` / `eval_iot`: Corrected example values in help documentation — swapped the default buffer radii shown for `EMIC` and `淹水感測` sources to match recommended usage (`EMIC=30`, `淹水感測=20`).

## 0.19.3

- Enhanced `create_empty_mesh` to handle non-ASCII paths by using temporary files.
