***[DCell](http://d-cell.ucsd.edu/)*** allows you to simulate the translation of genotype to phenotype. Given a genotype consisting of a set of deleted genes in S. cerevisiae, DCell will predict the cell growth phenotype and explain how this phenotype arises from changes in the state of cellular subsystems. For example, changes to the states of mitochondrial respiratory chain and its sub-components explain the cell growth phenotype for cyt1Δcox7Δ.

## News
* 8/28/2017 - Quick Start Guide updated for DCell version 1.2.0.

## Simulating genotype-phenotype translation for cyt1Δ cox7Δ

![](https://github.com/idekerlab/DCell/blob/master/docs/images/1.4_overview.PNG?raw=true)

1. In the "Genotype Builder" search box, type in the names of genes that you want to delete and click on the search symbol. You may search for genes by symbol (e.g. CYT1), the systematic name in the Saccharomyces Genome Database (e.g. YOR065W), or by keywords matching the gene's description (e.g. Cytochrome c1). Clicking on the "Example" button (lower-left corner of the page) will run a search for the CYT1 and COX7 genes.

2. In the search results, select the check boxes for the genes you want to delete. For example, selecting the check boxes for "CYT1 (YOR065W)" and "COX7 (YMR256C)" will create the cyt1Δcox7Δ.

3. Click on the "Simulate" button to simulate a genotype-phenotype translation. Once simulation is done, an interactive network is displayed.  It shows routes from the deleted genes through cellular subsystems (e.g. mitochondrial respiratory chain) to eventually the root node representing cell growth. The color of each node represents the change in state of a cellular subsystem (or growth) from its state in a wildtype genotype.