Bris inference can calculate spatial metrics on the fly and store these in NetCDF files with dimensions `[forecast_time, leadtime, ensemble_member, **metric_specific_dimensions]`. List of supported spatial metrics:

## Power-spectrum
Calculate the isotropic spectral power as a function of wave-number for a given variable. Different methods are used to calculate the isotropic power-spectrum for global and regular LAM output grids - and it is up to the user to select the appropriate method through the config.

### Global power-spectrum
Config:
```yaml
outputs:
  - powerspectrum_global:
       filename: output_filename.nc
       variable: z_500
       delta_degrees: ?? 
```

       

