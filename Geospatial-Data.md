MicrobeTrace contains a small dataset of useful geographic data. This enables it to plot data points on maps, even if the location information is generic and imprecise (e.g. US State).

MicrobeTrace's geospatial data catalog includes:
* [Countries](https://github.com/CDCgov/MicrobeTrace/blob/master/data/countries.json) (Boundaries and Centroids)
* [US States](https://github.com/CDCgov/MicrobeTrace/blob/master/data/states.json) (Boundaries and Centroids)
* [US Counties](https://github.com/CDCgov/MicrobeTrace/blob/master/data/counties.json) (Boundaries and Centroids)
* [Zipcodes](https://github.com/CDCgov/MicrobeTrace/blob/master/data/zipcodes.json) (Centroids only)
* [Census Tracts](https://github.com/CDCgov/MicrobeTrace/blob/master/data/tracts.json) (Centroids only)

Nodes in the data can be displayed in a global, geographic map using Map View if geo-coordinates are included in the node file. The map allows you to zoom to the geolocation indicated in the node list. Although latitude and longitude give you the most precise location, zip codes and other geopolitical demarcations (counties, and states) are also rendered on the map if latitude longitude data is unavailable.
Select View and select Map to display the Map View, which by default will just display an empty map.

![Opening map view, settings unselected](https://i.ibb.co/Scrb8MP/Map-openingview.jpg) 

In the example below, we would like to visualize data by latitude and longitude. *NOTE*: The map display is hierarchical, so if your data set has all the data columns listed below, and you select multiple properties, the map displayed will default to the highest available level of geographic precision. Please ensure you select only the variable that works best for your dataset, and leave the others as None. In this example of a dataset of Atlanta area HIV-1 pol sequences, we have latitude and longitude (lat lon) information in the node list, and have selected these as the geographic parameters to use.

![selecting lat long from the Data tab](https://i.ibb.co/rxZbLFK/Map-settings-data-Tab-Lat-lon.jpg)


If your dataset contains latitudes and longitudes, you should select those. Selecting additional geospatial data fields will *not* improve the accuracy or precision of the map. However, if your data are incomplete (e.g., you have lat/lons for some datapoints but not for others, but zipcodes for all), then setting additional fields may increase the number of data points available to be plotted on the map. Note that these additional data points will have a different degree of accuracy than the initial set, and MicrobeTrace will make no indication to warn the user which is which (or even that this disparity exists). Thus, **MicrobeTrace should not be treated as a high-precision GIS platform.**