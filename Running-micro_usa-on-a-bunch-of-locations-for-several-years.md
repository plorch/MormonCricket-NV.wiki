## From the .pdf that explains the micro_usa data store on KNB:

* generate_grid.R – function to make the grid of points at which the simulations were done.
    * If you already have coordinates, this step can be skipped.
* run_sim.R – loop through all sites in longlats.csv and compute and save microclimates.
* make_ncdfs.R – function to construct NetCDF files from output matrices produced by run_sim.R.

## From Mike Kearney's early emails:

* You need to set up a big loop – I did this on a cluster. Write out a big text file with rows for the results of each location for a given time. That’s what the ‘make_ncdfs.R’ script does. What I now realise that I neglected to include in the supplementary information is the code that converts the table into a netcdf file. That’s attached as doyear.R (as the name suggests, it creates a netcdf for a given year).
* These are the .nc files we will use later to extract metiorological data for niche modeling (using my micro_bioclim function) and predictive modeling down the road.
    * [If I groc this it means we would run run_sim using the coordinates for the project]
    * [Then you run make_ncdfs.]
    * [Then you rund doyear to set up nice .nc files.]