Bris inference can calculate spatial metrics on the fly and store these in NetCDF files with dimensions `[forecast_time, leadtime, ensemble_member, **metric_specific_dimensions]`. List of supported spatial metrics:

## Power-spectrum
Calculate the isotropic spectral power as a function of wave-number for a given variable. Different methods are used to calculate the isotropic power-spectrum for global and regular LAM output grids - and it is up to the user to select the appropriate method through the config.

### Global output grid power-spectrum
```yaml
outputs:
  - powerspectrum_global:
       filename: output_filename.nc
       variable: z_500
       delta_degrees: null #For instance 0.1 (not required)
```
One NetCDF file is produced for one `variable` and will contain the metric for all forecast times, leadtimes and ensemble members. The power-spectrum is calculated using spherical harmonics, and given as a function of the wave-number `l`. `delta_degrees` can be used to specify the spatial resolution of the regular interpolated lat-lon grid (in degrees) used in the calculation. If not provided, `delta_degrees` will be set based on the output grid resolution. 

### Regular output grid (LAM) power-spectrum
```yaml
outputs:
  - powerspectrum_gridded:
       filename: output_filename.nc
       variable: z_500
       n_bins: null #For instance 200 (not required)
```
One NetCDF file is produced for one `variable` and will contain the metric for all forecast times, leadtimes and ensemble members. The power-spectrum is calculated using the Discrete Cosine Transform, and given as a function of the wavenumber `k` with units rad/meter. The output resolution of the wave-number can be set through `num_bins` (number of k-values). If not provided `num_bins` will be set based on the output grid size. 
       

