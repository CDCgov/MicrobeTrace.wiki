## The nearest neighbor algorithm models a minimum spanning tree in the context of a network.

Networks with large numbers of edges (links between nodes) can be difficult to view and analyze. In such cases, applying Minimum Spanning Tree logic to the network might be helpful. In the context of a network, we call this the Nearest Neighbor method.
**IMPORTANT CAVEAT** Please make sure you use this feature only with networks containing molecular data. MicrobeTrace is unable to correctly process epi links if this feature is turned on. If you would like to visualize both molecular and epi data, please apply NN to just the molecular network, and then add on your epi data.
This algorithm connects the closest nodes together, giving a view of genetic relatedness. Thus for each node, the shortest link to its neighbor is preserved. When there are ties in link-lengths, all links with the same minimum length, i.e., equally close neighbors, are included. 

The epsilon parameter allows us to include the 2nd closest and 3rd closest neighbors and so on. Its default value is 0.001, and increasing it allows more distant neighbors to be linked.

![NearetNeighborWiki](https://github.com/user-attachments/assets/545214e9-ebdd-443e-b493-ba4a839a8050)
