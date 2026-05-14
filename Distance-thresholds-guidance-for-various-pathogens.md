## 
The distance threshold (either SNPs or TN93) cut-off in MicrobeTrace is an important factor in determining the composition of the molecular network. This value should be based on apriori knowledge of the pathogen, its mutation rate, as well as the question being asked about the outbreak. When you first load your files into MicrobeTrace use the settings (gear) button to select the distance metric (SNPs or TN93) and to enter the initial cut-off value for your pathogen (Link Threshold field).

![image](https://github.com/user-attachments/assets/f78fb8a7-d009-4391-ace2-30391d87735d)

Once the network is rendered, you can adjust the distance threshold values, making them less or more stringent to look at the effect on your network. The more stringent the threshold, fewer the links. This is done using Global Settings menu; accessed by selecting Settings on the main menu bar in the upper left window. This menu option has three tabs: the Filtering tab, used to modify cut-off values and other features of the network, the Styling tab used to color nodes, links and background, and the Timeline tab, which gives you a time player to track cluster growth over time.

Select Filtering tab, increase or decrease your threshold value using the arrows, and use the mini histogram as a guide. (hovering over bars in the histogram tells you the distance threshold at that point)

![Image](https://github.com/user-attachments/assets/82503f3a-2948-4f1d-912f-3c34bb48c195)


<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/ikb6/AppData/Local/Temp/1/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/ikb6/AppData/Local/Temp/1/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{text-align:center;}
.xl66
	{font-weight:700;
	text-align:center;}
.xl67
	{font-weight:700;
	text-align:center;
	border-top:1.0pt solid windowtext;
	border-right:none;
	border-bottom:none;
	border-left:1.0pt solid windowtext;}
.xl68
	{font-weight:700;
	text-align:center;
	border-top:1.0pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:none;
	border-left:none;}
.xl69
	{text-align:center;
	border-top:none;
	border-right:none;
	border-bottom:none;
	border-left:1.0pt solid windowtext;}
.xl70
	{mso-number-format:"d\\-mmm";
	text-align:center;
	border-top:none;
	border-right:1.0pt solid windowtext;
	border-bottom:none;
	border-left:none;}
.xl71
	{text-align:center;
	border-top:none;
	border-right:1.0pt solid windowtext;
	border-bottom:none;
	border-left:none;}
.xl72
	{text-align:center;
	border-top:none;
	border-right:none;
	border-bottom:1.0pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl73
	{text-align:center;
	border-top:none;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:none;}
-->

The table below is a compilation of suggested starting thresholds for various pathogens based on SME knowledge. These are only guidelines and users should establish the correct threshold based on your specific use-case.

Pathogen | Distance metric | Cut-off
-- | -- | --
SARS-CoV-2 | SNP | 6-16
MPOX | SNP | 0-1
HIV | TN93 | 0.005-0.015
HCV | TN93 | 0.052
Cyclospora | TN93 | 0.11
N. Gonorrhoea | SNP | 16
HAV | SNP | 0
Acinetobacter (CRAB) | SNP | 2
N. meningitidis | SNP | 35
Group A streptococcus | SNP | 20
TB | SNP | 5 or 15 |

## **Guidance from Pulsenet for enteric pathogens**

cgMLST or wgMLST are the primary cluster detection methods used in PulseNet. Allele differences within a cluster may be larger or smaller depending on the organism and the more clonal species/serotypes may have smaller allele differences whereas zoonotic or person-to-person outbreaks may have larger allele differences. Basic rules by organism are as follows:

* Campylobacter, Escherichia, and Salmonella: identify local clusters of 3 or more human cases with no more than 10 cgMLST allele differences (exception: 5 allele differences for serotypes Typhi, Newport and Javiana, and 3 allele differences for serotype Enteritidis) in the last 60 days. 
* Shigella: Identify local clusters of 5 or more human cases with no more than 10 cgMLST allele differences, with two being no more than 5 alleles different (cgMLST) in the last 60 days.
* Listeria: Look for local clusters of sequences of three or more human cases within 25 wgMLST allele differences, with two being no more than 10 alleles different (wgMLST), within the last 120 days. 
* Vibrio: Look for local clusters of sequences representing three or more human cases within 15 wgMLST allele differences in the last 60 days. 
* Yersinia: Look for local clusters of sequences of two or more human cases within 5 cgMLST allele differences in the last 60 days.

Source: Pulsenet SMEs (Pers. Comm.)



</body>

</html>

### References
* MPOX- Pers. Comm : SME deployed to CDC's Mpox response
* SARS CoV-2 Pers. Comm: Assistance with various state PHLs during pandemic response
* N. Gonorrhoea [Exploring and Comparing the Structure of Sexual Networks Affected by Neisseria gonorrhoeae Using Sexual Partner Services Investigation and Genomic Data - PubMed (nih.gov)](https://pubmed.ncbi.nlm.nih.gov/34310528/)
* https://pubmed.ncbi.nlm.nih.gov/34310528/
* N. meningitidis- Pers. Comm. with SME (VA DOH)
* HAV Pers. Comm. FL DOH
* HCV- Pers. Comm. CDC/NCHHSTP/DVH
* TB - [https://journals.asm.org/doi/10.1128/spectrum.00418-24](https://journals.asm.org/doi/10.1128/spectrum.00418-24)



