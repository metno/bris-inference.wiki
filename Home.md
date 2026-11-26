Bris-inference is a package used to run data-driven weather forecasting models trained with the [Anemoi framework](https://github.com/ecmwf/anemoi-core/tree/main). It is designed to be a common tool used both in model development and operational use through the following features:
- Model / ensemble-member / init-date - parallel over multiple gpus
- In-memory interpolation to output locations - used in combination with [the verif package](https://github.com/WFRT/verif/wiki) for an efficient and robust verification pipeline.
- Asynchronous input reading and output writing during sequential model forward calls. 
- Forecast output in NetCDF, Zarr 2 or Grib - with a command line tool to convert from Zarr 2 to the two others.
