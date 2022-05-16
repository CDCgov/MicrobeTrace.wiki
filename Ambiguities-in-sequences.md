![image](https://user-images.githubusercontent.com/33426295/150403131-0468f0be-2539-4f2d-88ee-0fb7d4fd411c.png)

## Handling ambiguities in sequences
By default, MicrobeTrace averages ambiguities i.e. it counts any resolutions that match as a perfect match. However, you can select the following options from a drop down menu. Once you choose this option, it will become your default setting for future sessions.

![](https://user-images.githubusercontent.com/33426295/129962332-7daaba38-e1d3-4142-90c7-f5306252458a.JPG)

-resolve (count any resolutions that match as a perfect match)

-average (average all possible resolutions)

 -skip (skip all positions with ambiguities)

-GapMM (count character-gap positions as 4-way mismatches, otherwise same as average) 

-HIV-Trace-g (Any sequence with no more than the selected proportion [0 - 1] will have its ambiguities resolved [if possible], and ambiguities in sequences with higher fractions of them will be averaged. This mitigates spurious linkages due to highly ambiguous sequences.)
