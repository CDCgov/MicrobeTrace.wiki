![image](https://user-images.githubusercontent.com/33426295/150436851-c33d5a74-1de6-43e1-aab6-3558f14a8be2.png)


The default view of the data loaded by MicrobeTrace is the Network view. Immediately after loading the data, you should see a network appear on-screen. From this view, you can:

* pan around, and zoom in and out,
* hover over nodes to see their IDs,
* click to select or de-select individual nodes,
* Ctrl-click to select multiple nodes, and
* right-click nodes to get a context menu, allowing you to copy a node's ID or sequence (if known).

## Network Configuration
You can modify multiple visual characteristics of the displayed network. First we will describe the Global Settings menu, and then describe settings specific to nodes, links and networks.
The Global Settings menu is accessed by selecting Settings on the main menu bar in the upper left window. This menu option has three tabs: 
1. Filtering tab: Used to modify cut-off values, view a minimum spanning network by using the nearest neighbor algorithm, set minimum cluster size and other features of the network.
2.Styling tab: Used to color nodes, links and background, to save style attributes as a "style file" that can be applied to other datasets with the same variables
3. Timeline: Use any date field in your data (example- diagnosis date) to track the growth of the network over time using a time player. This gives valuable temporal visuals of the outbreak data.

![image](https://github.com/user-attachments/assets/a88cd7c9-e3ca-4470-a1a0-633e282c3013)

 
## Filtering
This tab lets you set thresholds, prune links, show or hide singletons (nodes that are not connected to any others), and show or hide the network statistics that are automatically generated during the analysis and shown in the box in the lower right of the window.

### Filtering Threshold 
Genetic links or edges are typically generated using a defined nucleotide distance cut-off. For HIV-1 pol sequences, the default is 0.015 nucleotide substitutions/site (genetic distance of 1.5%), which represents ~15 years of combined intra-host viral evolution in a mono-infected person. Depending on your data, you can increase or decrease this threshold either by using the arrows, or by using the mini histogram peaks generated from your data. If you use the histogram, simply use your pointer to select the bar in the histogram you wish to use as the cutoff. Oftentimes, the cutoff is the threshold that best segregates a bi-modal distribution of the genetic distances. You can determine how this affects the network structure (e.g., a higher, or less stringent cutoff value will link more nodes and a lower, more stringent cutoff will prune links from the network)
### Filter Links On 
You can also choose other variables to filter links; the number of single nucleotide polymorphisms (SNPs), for example, if that information was included in your data.

## Node and Link Settings
Select the Toggle Network Settings icon mentioned earlier to display a context menu. You can choose from three tabs: “Nodes”, “Links”, "Network" and "Grouping" to adjust the settings of the various network components.  Using your mouse, hover over each property name to see what it represents.

## Node Properties 
### Labels and tooltips 
You can change labels and tooltips of the node by selecting from drop down menus for each parameter. You can use the slider bar to change label size.
### Shape and size 
You can select Shapes and Sizes to map shapes to the nodes and change sizes of the nodes to demographic characteristics picked from the drop down menu. You can pick from 46 custom node icons/shapes, like persons, various facilities, environmental icons, vectors, viruses etc. for intuitive visuals  which will transfer across 2D Network, Map, and Tree views.

### Colors
Selecting the Colors button takes you to the styling tab of the Global Settings menu where you can use drop down menus to map the color of nodes or links to demographic data. You can also change background color. 

Below is an image of the settings options: 

![image](https://github.com/user-attachments/assets/f787e5d8-fedc-4190-aa51-2850132ee73b)

Below is a 2D network with nodes colored by whether or not they are co-infected with flu.Nodes are shaped by node type, and sized by degree. See key on top right corner.

![image](https://github.com/user-attachments/assets/6e8fbeb2-48b0-4aa2-b8c6-b02856f2e383)

## Docked tables versus floating
For visual appeal and orderly arrangement, all key tables are docked in a side panel. This panel can be closed if needed using the X on the top left corner. Individual key tables can toggle between floating and docked using the icon highlighted in the image below. In this image the node color table is floating while the others are docked.

![MicrobeTrace screenshot](https://github.com/user-attachments/assets/0f63b112-8ec3-477a-bb75-4df8087e41dc)

## Link properties
You can color links by a variable, adjust transparency, or set link width by a numerical variable such as distance

![image](https://github.com/user-attachments/assets/87ac40ea-440e-480d-ab41-3c60c20103cb)

## Network properties
You can highlight nearest neighbors or display gridlines

![image](https://github.com/user-attachments/assets/b59d4bd9-af37-47c8-ae7f-04fd61238bb7)

## Grouping
You can group nodes by any variable in your dataset e.g. subtype, lineage etc. You can label and color the groups.

![image](https://github.com/user-attachments/assets/1dc6e2dd-c46f-4e23-8030-28fc7ff0340c)






