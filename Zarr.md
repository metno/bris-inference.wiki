The output fields from the model can be written to Zarr (version 2) with the following config:

```yaml
outputs:
  - zarr:
      filename_pattern: %Y%m%dT%HZ.zarr
      variables: [2t, t_500]
      extra_variables: [ws]
      accumulated_variables: [tp]
```

A store name will be constructed by expanding time tokens in `filename_pattern`, and one store will be produced for each forecast initialization time. The store has the same variables, dimensions and attributes as the [[NetCDF]] output, and every ensemble member writes directly to it, so it is complete when the predictions end.

`variables`, `extra_variables`, `accumulated_variables`, `proj4_str`, `domain_name` and `interp_res` work as for [[NetCDF]].

## Chunking and compression

```yaml
outputs:
  - zarr:
      ...
      chunks: {time: 6, y: 256, x: 256}
      compression: True
```
`chunks` sets the number of lead times and grid points in a chunk. Use `location` instead of `y` and `x` for an irregular grid. By default a chunk holds the whole field and as many lead times as give about 100 MB. A chunk always holds one level and one ensemble member.

By default, the chunks are not compressed. To enable compression, add "compression: True"

## Converting to NetCDF and Grib

A store can be converted to NetCDF and Grib when the predictions end, using the `convert` key:
```yaml
outputs:
  - zarr:
      ...
      convert:
        - netcdf:
            filename_pattern: %Y%m%dT%HZ.nc
        - grib:
            filename_pattern: %Y%m%dT%HZ.grib
      remove_after_convert: False
```
Set `remove_after_convert: True` to remove the store when it has been converted. A store that lacks data (e.g. from a run that was killed) is kept.

Stores can also be converted afterwards with the `bris-convert` command, e.g. in a CPU job when the GPUs are released:
```bash
bris-convert *.zarr --netcdf "%Y%m%dT%HZ.nc"
```
See [[Converting Zarr stores]].

## Reading the stores

The stores can be opened with xarray (`xr.open_zarr`). Note that recent versions of xarray (2026.9) need zarr-python 3 to read Zarr.

## Store format

`bris-convert` checks that a store is one written by bris before converting it. Such a store has:
- consolidated metadata, and the names of the dimensions of each variable in the `_ARRAY_DIMENSIONS` attribute
- the variables `time`, `forecast_reference_time`, `latitude` and `longitude`
- fields in float32 with the dimensions time, level (if the variable has levels), `ensemble_member` (if there are several members) and the spatial dimensions (`y, x` or `location`)
- a file `.bris.json` with the run that wrote the store, the conversions it asked for and a `format_version`

A chunk that has not been written reads as missing values. The format version (currently 0.1) is raised when the format changes in a way that older versions of bris cannot read, and a store with a later version than the installed bris knows is refused.