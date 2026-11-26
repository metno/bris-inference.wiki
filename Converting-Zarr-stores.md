`bris-convert` converts [[Zarr]] stores written by bris to NetCDF or Grib. It is installed together with bris and does not need a GPU, so the conversion can be done in a job of its own, e.g. when the GPUs are released.

```bash
# one store
bris-convert 20230319T00Z.zarr --netcdf 20230319T00Z.nc

# many stores, four at a time
bris-convert *.zarr --netcdf "%Y%m%dT%HZ.nc" -w 4

# what the config of the run asked for (e.g. after a run that was interrupted)
bris-convert *.zarr
```

Each store holds one forecast and gives one file. With several stores the filename must hold time tokens, which are expanded with the forecast initialization time of each store.

Options:
- `--netcdf FILENAME`: Write this NetCDF file.
- `--grib FILENAME`: Write this Grib file. Can be combined with `--netcdf`. See [[Grib]] for what can be written.
- `--compression`: Compress the NetCDF file.
- `--remove_zarr` / `--keep_zarr`: Remove or keep each store when it has been converted. Default: as the config of the run asked for (`remove_after_convert`).
- `-w N`: Number of stores to convert at the same time. Default 1.
- `--debug`: Show debug messages.

Without `--netcdf` or `--grib`, each store is converted to what the `convert` key of its output asked for (see [[Zarr]]). This also applies to the stores that a [[NetCDF]] or [[Grib]] output left in `workdir`.

## Incomplete stores

A store can lack data, e.g. when the run was killed or an ensemble member never arrived. The data that is missing is reported with a warning and written as missing values. A store with fields that were only written in part is kept also with `--remove_zarr`.

A store that was not written by bris, or by a later version of bris than the installed one, is refused (see [[Error messages]]).