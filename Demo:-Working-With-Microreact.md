Microreact is a similar web appliction to MicrobeTrace, albeit with a focus on Trees, rather than networks. Because MicrobeTrace can ingest trees, MicrobeTrace can seamlessly interact with Microreact files. It's isn't perfect or complete--Microreact enables better interactive filtering for each of its views, but MicrobeTrace takes a wider variety of inputs and provides a wider variety of visualizations. By working with both, we can leverage the strengths of each.

## Migrating from Microreact to MicrobeTrace

MicrobeTrace is able to work with [Microreact](https://microreact.org/showcase) files. Here's how to do it:

1. Launch your Microreact project. For this demo, let's use the [Streptococcus pneumoniae PMEN2
](https://microreact.org/project/N1TRn11L).

2. Microreact gives you a Map on the left, a Tree on the Right, and a timeline across the bottom. It looks like this:

![](https://i.imgur.com/2baO53q.png)

In the top-right corner, there's a Download button. If you click it, it gives you options to download [the data](https://microreact.org/api/viewer/data?project=N1TRn11L) or [the tree](https://microreact.org/api/viewer/tree?project=N1TRn11L). Let's download each of those.

3. Now, let's launch [MicrobeTrace](https://microbetrace.cdc.gov/MicrobeTrace/). Load up both the Tree file and the CSV data file. Be sure to set the data file to "Node". It should looks like this:

![](https://i.imgur.com/ixVeAe2.png)

4. MicrobeTrace will launch the 2D Network by default. The first thing I notice is that the Nodes should be colored! Let's click Settings > Styling, and set "Color Nodes By" to "Country Colour".

5. From here, we can click View > Phylogenetic Tree to launch a Phylogenetic Tree. Click the Gear icon at the top-left of the Tree view to toggle the Tree View's controls. Set Branches > Length Labels to "Hide" and Leaves > Labels to "Hide". Also, pump up the Leaf Node Size to taste.

(From here, if your system starts to lag, click the 'x' on the Network tab to close it, since the Network view chews up a lot of system resources.)

6. Similarly, click View > Map to launch the map view. Drag the Map tab to the left edge of the screen to display the views in the left-right layout used by Microreact. Click the Gear at the top-left of the Map view to toggle the Map View's controls. Select "Latitude" in the Latitude dropdown, and "Longitude" in the Longitude dropdown. This should put the nodes onto the Map. Because Microreact doesn't display network links, let's also click Components > Network and "Hide" the Links.

7. Click View > Timeline to add a Timeline View to the mix. Then Drag the timeline to the bottom of the screen to dock it below the Map and Phylogenetic Tree. Click the Gear icon at the top-left of the Timeline view to toggle the Timeline view's controls. Select the "Year" variable from the dropdown.

8. Bonus points: Load the Table View in MicrobeTrace and dock it on the bottom along with the timeline view to enable Table/Timeline switching like Microreact.

Congratulations! MicrobeTrace and Microreact should now have effectively identical layouts. MicrobeTrace subsumes the visuals and majority of the functionality of Microreact. You can continue to tune the visuals by, e.g. matching the colors in the MicrobeTrace Color table to those used in the Microreact project.