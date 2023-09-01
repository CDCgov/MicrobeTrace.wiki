![image](https://user-images.githubusercontent.com/33426295/150436851-c33d5a74-1de6-43e1-aab6-3558f14a8be2.png)


MicrobeTrace canaccept multiple types of input files:

Molecular data 
* [FASTA Files](https://github.com/CDCgov/MicrobeTrace/wiki/FASTA-Files)
* NWK trees
* [Distance Matrices]()

Contact tracing data
* [Edge CSVs](https://github.com/CDCgov/MicrobeTrace/wiki/Edge-CSVs)

Demographic data
* [Node CSVs](https://github.com/CDCgov/MicrobeTrace/wiki/Node-CSVs)

Misc. file types
* JSON files
* URL ingests 

[Samples of all of these formats are available here.](https://github.com/CDCgov/MicrobeTrace/raw/master/demo/MicrobetraceDemoData.zip)

MicrobeTrace will theoretically render any combination of any number of these file types. In practice, however, you should generally only need one or two files: one containing either network information (like an Edge CSV or Distance Matrix) and possibly one containing information about the individuals in the network (like a Node CSV).
