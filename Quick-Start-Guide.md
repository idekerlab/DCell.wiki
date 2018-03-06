## News
* 3/5/2018 - Quick Start Guide updated for DCell version 1.4.0.
* 8/28/2017 - Quick Start Guide updated for DCell version 1.2.0.

## Example genotype-phenotype translation of cyt1Δcox7Δ 

<img src="https://github.com/idekerlab/DCell/blob/master/docs/images/1.4_overview.PNG" width="75%">

***

The following steps will simulate the cell growth phenotype for the genotype cyt1Δcox7Δ, producing the above screenshot.

1. **Start DCell application**. Go to http://d-cell.ucsd.edu in your browser. Click on the "Start App" button.

1. **Search for genes.** In the _Genotype Builder_ search box, type in "CYT1 COX7" and click the search symbol. The search result will show the genes CYT1 and COX7.

   In general, you may search for genes by their symbol (e.g. CYT1), the systematic name in the Saccharomyces Genome Database (e.g. YOR065W), or by keywords matching the gene's description (e.g. Cytochrome c1). You may also search for the description of GO term, such as "mitochondrial respiratory chain", to get all genes that function in that term. 

1. **Define genotype by selecting genes to delete.** In the search results, select the check boxes for CYT1 and COX7 to indicate that these genes are deleted in the genotype to be simulated.

1. **Simulate genotype-phenotype translation.** Click on the _Simulate_ button to simulate a genotype-phenotype translation.

   Once simulation is done, an interactive network is displayed.  It shows routes from the deleted genes through cellular subsystems (e.g. mitochondrial respiratory chain) to eventually the root node representing cell growth. The color of each node represents the change in state of a cellular subsystem (or growth) from its state in a wildtype genotype.
