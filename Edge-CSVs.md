![image](https://user-images.githubusercontent.com/33426295/150403131-0468f0be-2539-4f2d-88ee-0fb7d4fd411c.png)

An Edge CSV is a list of links, for which each link represents some relationship between two individuals or between a person and a place. In the example below from a dummy COVID-19 dataset, each row represents contact between two people, and the type of contact. 


![image](https://github.com/user-attachments/assets/2c91a999-7c5e-4227-b026-1cb1ca2568fc)
    

Each row represents an edge (or a link)in the network. The `source` and `target` columns represent the individuals (or *nodes*). These columns are *mandatory*: a network cannot be built without them. Any other columns with information about the nodes are optional.

You can also have a distance edge list which is essentially the same concept where each row represents the genetic distance between two pathogen sequences. This type of edgelist would be used to build a molecular network. Useful for pathogens with larger genomes, or for large datasets where genetic distances are computed outside of MicrobeTrace and saved as an edgelist which is then used as input into MicrobeTrace. Example below.

![image](https://github.com/user-attachments/assets/90ac1f9e-e3c6-4fd0-9f61-f6ea8675df47)
