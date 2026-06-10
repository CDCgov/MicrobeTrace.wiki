![image](https://user-images.githubusercontent.com/33426295/150436851-c33d5a74-1de6-43e1-aab6-3558f14a8be2.png)


Nodes in the data can be displayed in a global, geographic map using Map View if geo-coordinates are included in the node file. The map allows you to zoom to the geolocation indicated in the node list. Although latitude and longitude give you the most precise location, zip codes and other geopolitical demarcations (counties, and states) are also rendered on the map if latitude longitude data is unavailable. MicrobeTrace uses CARTO Voyager as our base map provider; the map tiles are based on OpenStreetMap data and are served/managed by CARTO.

## IMPORTANT ATTRIBUTION NOTE
### If you use a screenshot of your data in Map View for a journal publication, please add the following attribution note "“Basemap © CARTO and © OpenStreetMap contributors; OpenStreetMap data licensed under ODbL. Overlaid MicrobeTrace data © [authors/year]."
___

## Map settings
Use the various settings as described below.
The settings dialog box has four tabs: **Data, Components, Nodes, and Links.**

## **Data**
In this example, we would like to visualize node data by zip code. ***NOTE*: The map display is hierarchical**, so if your data set has all the data columns listed below, and you select multiple properties, the map displayed will default to the highest available level of geographic precision. Please ensure you select only the variable that works best for your data set, and leave the others as None. 

![image](https://github.com/user-attachments/assets/24264dc6-b54a-4a94-9631-c7002d02caa8)


## **Components tab** 
Selecting Components will enable making changes to the actual network that will be displayed, including nodes and links. You can also choose whether to would like to use Map View while online or offline. This option will determine which features are displayed. When offline, you can choose to show or hide countries, states and counties. When online, you can choose to display either base map or satellite view layers that are not available offline in MicrobeTrace. If you select these options, MicrobeTrace will download the base map and satellite geographic data (called tiles) from the internet, which are similar to the Google map features. 

![image](https://github.com/user-attachments/assets/a1987f63-b1b0-4ef5-8b92-ff1b9358aa59)

## **Nodes tab** 
Select Nodes to change the appearance of nodes on the map. Nodes can be colored by any variable in your node file. Selecting Color Options opens up the Global Settings menu, and you can customize the Style settings, background, etc. as in other views. If you have colored nodes by a specific variable in the 2D network, those colors (and the key table will transfer over to the Map View as well.
You can turn node collapsing on or off. If node collapsing is on, then all nodes sharing the same zip code will be collapsed. Clicking on a collapsed node will show you the component nodes arranged in a spiral (see image) 

<img width="1637" height="1270" alt="Image" src="https://github.com/user-attachments/assets/0f673c9f-c089-4e10-b786-71d25c8a1870" />

The transparency and jitter speed of the nodes can be changed using the respective slider bars. ***PLEASE NOTE**: In many datasets, there can be many nodes that share the same geographic co-ordinates causing a very high node density in the map such that these nodes appear as a single large dot. In order to separate nodes with the same geographic coordinates, use the jitter slider bar to increase the jitter level to separate or jitter the nodes so they are visible.  Use Tooltip to change which variables are displayed when the mouse pointer is placed (“hovers”) over a node. For example, if you choose ID from the Tooltip drop-down menu, the node ID will be displayed when the mouse pointer is over that node.

![image](https://github.com/user-attachments/assets/e5ac5812-f8c6-45ff-b6be-804f68110b5e)


## **Links tab** 
Select Links to change the link settings. The features are identical to those in the Node tab. You can adjust color, transparency and tooltip settings.

![image](https://github.com/user-attachments/assets/288c3379-f23d-4014-af67-45d919005b03)

The image below shows the map with nodes colored by risk factor, and links hidden. When viewing a map, the scroll bar on your mouse can be used to pan around or zoom in and out. By default, the map is zoomed out, and you see a circle with a number that represents the number of nodes. When you zoom in, the nodes pop out to form smaller, more discrete groups. Individual or multiple nodes can be selected or de-selected by using the mouse pointer. These selections will propagate to the Network and Table Views. This enables tracking of particular individuals between multiple visualization windows. As with other views, map images can be exported and saved as .png, .svg, or .jpg image files.

![image](https://github.com/user-attachments/assets/89d4cf25-86e4-4504-b615-7c99c8fb8ffe)


MicrobeTrace contains a small dataset of useful geographic data. This enables it to plot data points on maps, even if the location information is generic and imprecise (e.g. US State).

MicrobeTrace's geospatial data catalog includes:
* [Countries](https://github.com/CDCgov/MicrobeTrace/blob/master/data/countries.json) (Boundaries and Centroids)
* [US States](https://github.com/CDCgov/MicrobeTrace/blob/master/data/states.json) (Boundaries and Centroids)
* [US Counties](https://github.com/CDCgov/MicrobeTrace/blob/master/data/counties.json) (Boundaries and Centroids)
* [Zipcodes](https://github.com/CDCgov/MicrobeTrace/blob/master/data/zipcodes.json) (Centroids only)
* [Census Tracts](https://github.com/CDCgov/MicrobeTrace/blob/master/data/tracts.json) (Centroids only)
