Bris inference can calculate spatial metrics on the fly and store these in NetCDF files with dimensions `[forecast_time, leadtime, ensemble_member, **metric_specific_dimensions]`. List of supported spatial metrics:

## Power-spectrum
We use different methods to calculate the isotropic power-spectrum for global and regular LAM output grids. 

### Global power-spectrum