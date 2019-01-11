MicrobeTrace contains a small dataset of useful geographic data. This enables it to plot data points on maps, even if the location information is generic and imprecise (e.g. US State).

MicrobeTrace's geospatial data catalog includes:
* [Countries](https://github.com/CDCgov/MicrobeTrace/blob/master/data/countries.json) (Boundaries and Centroids)
* [US States](https://github.com/CDCgov/MicrobeTrace/blob/master/data/states.json) (Boundaries and Centroids)
* [US Counties](https://github.com/CDCgov/MicrobeTrace/blob/master/data/counties.json) (Boundaries and Centroids)
* [Zipcodes](https://github.com/CDCgov/MicrobeTrace/blob/master/data/zipcodes.json) (Centroids only)
* [Census Tracts](https://github.com/CDCgov/MicrobeTrace/blob/master/data/tracts.json) (Centroids only)

If your dataset contains latitudes and longitudes, you should select those. Selecting additional geospatial data fields will *not* improve the accuracy or precision of the map. However, if your data are incomplete (e.g., you have lat/lons for some datapoints but not for others, but zipcodes for all), then setting additional fields may increase the number of data points available to be plotted on the map. Note that these additional data points will have a different degree of accuracy than the initial set, and MicrobeTrace will make no indication to warn the user which is which (or even that this disparity exists). Thus, **MicrobeTrace should not be treated as a high-precision GIS platform.**