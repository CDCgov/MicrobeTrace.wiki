![image](https://user-images.githubusercontent.com/33426295/150436851-c33d5a74-1de6-43e1-aab6-3558f14a8be2.png)


To load data into MicrobeTrace, [Open MicrobeTrace](http://microbetrace.cdc.gov/) and click "Add Files". This will open a file selection dialog. Select the file(s) you wish to load.

At this point, MicrobeTrace should show the list of selected files on screen, along with some controls for each file. The first control, in-line with the filename, is the file-type selector. MicrobeTrace will make a guess about which type of file you have loaded, but you should double-check it (it often gets this wrong, especially between node and link CSVs).

Each file type requires its own inputs. Link CSVs require their `source` and `target` columns to be explicitly identified, and optionally their `distance` field. Node CSVs require their `id` field to be explicitly identified, and optionally their `sequence` field (though this seems to be unusual). FASTA, Distance Matrices and NWK trees presently require no additional information.

If you have sequence information (either a FASTA file or a Node CSV with a `sequence` column), you'll see a "Settings" button next to the "Add Data" button. Clicking this will open a new dialog window containing options concerning the handling of sequence data. The first tab concerns the [alignment](https://github.com/CDCgov/MicrobeTrace/wiki/Alignment) of your sequences. The second tab manages the genetic [distance metrics](https://github.com/CDCgov/MicrobeTrace/wiki/Distance-Metrics) you would like MicrobeTrace to compute on your data. Presently, there are two available: TN93 and SNPs. The third tab contains only the control for the number of system cores you would like to devote to running MicrobeTrace. More cores may yield faster results, but may also result in slowing your computer down, sometimes drastically.

In order to load a JSON file, you will need to select **File- Open** from the main menu and navigate to the folder where your JSON file is stored

Once you've loaded any data (in any format), the "Launch" button will appear. Click it to compute your network

The image below shows three files loaded- a distance edgelist to build a genetic network (distance metric set to SNPs), another link list with contact tracing links, to build an overlaid epi network, and finally  a nodelist with demographic data

![image](https://github.com/user-attachments/assets/c61eed12-dd3c-4ae9-8535-fad5e63825d8)
