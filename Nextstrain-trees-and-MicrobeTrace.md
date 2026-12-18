Nextstrain users can now directly view Nextstrain tree data in MicrobeTrace with the click of a button. 

* Navigate to the pathogen of your choice on [nextstrain.org](nextstrain.org) and display the tree you want. 
* Scroll to the bottom with the download options.
* You will see View this dataset on other platforms; click MicrobeTrace.
* The data instantly opens in MicrobeTrace as a 2D network.
* Updates to MicrobeTrace now allow it to import trees larger than 500 nodes.

![Image](https://github.com/user-attachments/assets/c200f64d-f322-4790-a7b2-5e2528aeb0c8)


CDC users who have their own Nextstrain build on Scicomp will be able to use this feature with their data, since Scicomp has the latest version of Auspice which incorporates the View in MicrobeTrace button.



Alternatively, Nextstrain trees can be downloaded in Auspice (Nextstrain) JSON or in Newick format and used as input into MicrobeTrace.

When you select for tree branch lengths to be displayed as **Divergence**, Nextstrain trees show the number of mutations on the x-axis under the tree.

![](https://user-images.githubusercontent.com/33426295/129970527-f19cee43-04f4-42c3-8fa2-a6e58c0027d7.JPG)

When you download this Newick tree, branch lengths are expressed as the number of mutations between taxa.
Use this information to set SNP thresholds in MicrobeTrace. Start by setting the SNP threshold to 6 to see if the network mimics the Newick tree.

![](https://user-images.githubusercontent.com/33426295/129970719-645b7be9-104d-43be-89ed-805af4f964c4.JPG)

Depending on question being asked in the investigation or analysis and how closely related the sequences are in the dataset, you may need to adjust the SNP setting. To do this, open **Settings** on the main menu, go to **Filtering** tab, and then increase or decrease the SNP threshold 

![](https://user-images.githubusercontent.com/33426295/129970106-482ba67d-8252-4f6f-9cc7-c03db9487d96.jpg)