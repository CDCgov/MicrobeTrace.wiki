MicrobeTrace can ingest Phylogenetic Trees (as Newick Files). It does this by computing a patristic distance matrix, which it then translates into a link list. This is exactly backwards from the original Microbetrace pipeline, which took a set of sequences, computed a link list and then assembled that into a distance matrix (which could then be used to compute a phylogenetic tree with neighbor joining). To show this process, let's look at [the Tree of life](https://www.jasondavies.com/tree-of-life/).

To start, let's consider the Tree of life as, well, a Tree:

![Phylogenetic Tree of Life](https://i.imgur.com/wCmtAjx.png)

*Screenshot from https://observablehq.com/@mbostock/tree-of-life.*

What we see here is a phylogenetic tree, colored by [Domain](https://en.wikipedia.org/wiki/Domain_(biology)). It will be useful to note the distribution: The Bacteria (in blue) dominate the tree, constituting roughly 3/4 of the represented species. The remaining quare is split between the Archaea and Eukaryota, with slightly more representatives of Eukaryota (orange) than Archaea (green).

Now, let's load [the same data](https://gist.githubusercontent.com/mbostock/c034d66572fd6bd6815a/raw/98778537e42f5605d9eddae5fba3329d969b813c/life.txt) into MicrobeTrace.

![Default Network](https://i.imgur.com/UxTWaQW.png)

*Note that I've set Node Labels to "ID". All other settings are default.*

Under MicrobeTrace's default settings (which will cut off all links with a distance greater than 0.015), we see a little bit of clustering amongst highly related species. However, we can do better. Let's look at the distance histogram:

![Distribution of Distances Between Species](https://i.imgur.com/8oq5vGF.png)

*This is taken from the MicrobeTrace Histogram View. However, to actually change the threshold, you'll view the much smaller threshold histogram, which looks like this:*

![MicrobeTrace Filtering Settings](https://i.imgur.com/90Ih82K.png)

What we see here is, writ large, distances sorted into two big humps. So, what does the network look like if we include all the links from the first hump, but none from the second hump?

![Two Clusters](https://i.imgur.com/geyCCS1.png)

Cool. We can see that the second set of distances represents the genetic distances between two disparate clusters. This distinction is, generally, between Bacteria and everything else. But "everything else" is sort of a weird group. Let's see of we can find the distance threshold which can separate the Archaea from the Eukarya.

In general, when looking for meaningful breaks in genetic distances, you should set your thresholds to local minima. So, some good candidates in the histogram look like:

![Good Breakpoints in Genetic Distribution of Species](https://i.imgur.com/A9pL4SX.png)

We spun off the two clusters by setting the distance threshold around A (a Patristic Distance between roughly 2.7 and 3.6). So, the next thing to try would be the Patristic Distance corresponding to B, or roughly 2.1. When we do that...

![Domain Clusters](https://i.imgur.com/Tzsc2Oy.png)

Voila! One cluster for Each Domain. *(Note that I set Color Nodes By to "Cluster", and set the colors to match the corresponding groups in the Original Tree of Life.)* This is not, however, especially interpretable. There are twp things we can try here. We can either ratchet down the genetic distance threshold to the next minima, or we can prune the links using Nearest Neighbor. Let's give Nearest Neighbor a try:

![Network Tree of Life](https://i.imgur.com/k46thKQ.png)

Ah, cool! Showing only the Nearest Neighbor Links, we can see long branches of highly related species, as indicated by the names. For example, the a Blue Branch in the center right representing species of [Streptococcus](https://en.wikipedia.org/wiki/Streptococcus), and an adjacent sub-cluster of [Lactobacillus](https://en.wikipedia.org/wiki/Lactobacillus).

So, the punchline it that *what we could see from the Tree, we can also see from the Network.* Trees and Networks are two different routes up the same analytical mountain, and sometimes one is easier than the other. That's why MicrobeTrace enables both, and interoperability between them. So, go make Networks of Trees! Go make Trees of Networks! And, as always, go make me some new [Bug Reports and Feature Requests](https://github.com/CDCgov/MicrobeTrace/issues/new)!