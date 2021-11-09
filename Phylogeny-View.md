[![MicrobeTrace](https://raw.githubusercontent.com/CDCgov/MicrobeTrace/master/img/android-chrome-192x192.png "MicrobeTrace")](https://microbetrace.cdc.gov/MicrobeTrace/)

The Phylogeny View is used to generate a phylogenetic tree using the sequences in your FASTA file and the TN93 (genetic distance) -based neighbor-joining (NJ) method. Like genetic distance networks, a phylogenetic tree represents the evolutionary relationships among a set of sequences from a group of organisms. 

Phylogenetic trees can be rooted or unrooted. Rooted trees provide information about the order of nodes in the tree. The root of the tree is the oldest ancestral lineage of the dataset examined. Unrooted trees show the relationships of the taxa without making assumptions about ancestry. The NJ method used for Phylogeny View infers a rooted tree.  
The length of the horizontal branch in a tree is directly proportional to the amount of genetic change in your dataset. The scale bar in the Phylogeny View provides the number of nucleotide substitutions/site in the dataset for the branch lengths in the inferred tree. The vertical lines have no meaning but are used to evenly display the taxa in the tree.

To display the phylogenetic tree, select Phylogenetic Tree from the View menu; the tree opens in a new view tab. You can use the mouse to zoom in and out and use the Center and Scale icon ![](https://user-images.githubusercontent.com/33426295/93273006-c8831900-f784-11ea-8399-b6046780ec65.png)   to re-orient the tree to its default size and position.

## Tree Settings
Tree settings can be customized using the Toggle Phylogeny Settings button ![](https://user-images.githubusercontent.com/33426295/93273195-52cb7d00-f785-11ea-8a78-42ae2a32a622.png)  to access the menu. There are three tabs within this menu: Tree, Branches and Leaves.

![tree settings menu](https://user-images.githubusercontent.com/33426295/93273488-f61c9200-f785-11ea-9ab5-4af9f3bd8fae.png)

### Tree tab: 
Modify tree settings using three tabs: Layout, Actions and Meta
_Layout_: Select the Layout tab to change the type of tree, layout, and whether you would like the ruler (scale bar) displayed. You can also stretch the tree vertically or horizontally. This feature is helpful when you have a large tree with many taxa. The stretch feature spreads the branches out and allows for greater clarity.
The default is a vertical weighted dendrogram, which is a tree with the branch lengths scaled. The length of the branch is proportional to the number of nucleotide substitutions. A dendogram is a diagram representing a phylogenetic tree that shows how ancestors are related to descendants. A weighted dendogram infers a rooted tree that reflects the structure present in the genetic distance matrix.
The figure below shows a horizontal, weighted dendrogram with the scale bar displayed. You can use the horizontal and vertical stretch bars to expand the tree, especially useful for tree with many taxa.

![](https://user-images.githubusercontent.com/33426295/93273618-4a277680-f786-11ea-967a-4f024b96570f.png)

The figure below shows a different layout- a circular weighted dendrogram.

![](https://user-images.githubusercontent.com/33426295/93273854-e9e50480-f786-11ea-8e9c-0dbce3364894.png)



