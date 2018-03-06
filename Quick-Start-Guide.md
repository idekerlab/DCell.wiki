***[DCell](http://d-cell.ucsd.edu/)*** is a neural network model of budding yeast, a basic eukaryotic cell. The model structure corresponds exactly to the hierarchy of 2,526 cellular subsystems. Given this neural network structure, DCell has been trained to translate genotype to phenotype. Given a genotype consisting of a set of deleted genes in _S. cerevisiae_, DCell will predict the cell growth phenotype and explain how this phenotype arises from changes in the state of cellular subsystems. For example in the screenshot, changes to the states of mitochondrial respiratory chain and its sub-components explain the cell growth phenotype for the genotype cyt1Δcox7Δ.

![](http://chianti.ucsd.edu/~mikeyu/1.4_overview.png)

The following steps will simulate the cell growth phenotype for the genotype cyt1Δcox7Δ, producing the above screenshot.

1. **Start DCell application**. Go to http://d-cell.ucsd.edu in your browser. Click on the "Start App" button.

1. **Search for genes.** In the _Genotype Builder_ search box, type in "CYT1 COX7" and click the search symbol. The search result will show the genes CYT1 and COX7.

   In general, you may search for genes by their symbol (e.g. CYT1), the systematic name in the Saccharomyces Genome Database (e.g. YOR065W), or by keywords matching the gene's description (e.g. Cytochrome c1). You may also search for the description of GO term, such as "mitochondrial respiratory chain", to get all genes that function in that term. 

1. **Define genotype by selecting genes to delete.** In the search results, select the check boxes for CYT1 and COX7 to indicate that these genes are deleted in the genotype to be simulated.

1. **Simulate genotype-phenotype translation.** Click on the _Simulate_ button to simulate a genotype-phenotype translation.

   Once simulation is done, an interactive network is displayed.  It shows routes from the deleted genes through cellular subsystems (e.g. mitochondrial respiratory chain) to eventually the root node representing cell growth. The color of each node represents the change in state of a cellular subsystem (or growth) from its state in a wildtype genotype.

The DCell application uses a hierarchy of cellular subsystems defined by the Gene Ontology to simulate cell growth phenotype. The DCell paper ([Ma et al. 2018](https://www.nature.com/articles/nmeth.4627)) describes the results of using a hierarchy of cellular subsystems, known as CliXO, that was inferred by integrating 'omics networks, including protein-protein interactions and gene co-expression. The paper also describes the simulation of genetic interaction phenotypes.

## News
* 3/5/2018 - Quick Start Guide updated for DCell version 1.4.0.
* 8/28/2017 - Quick Start Guide updated for DCell version 1.2.0.

### License
DCell is open-source software distributed under an [MIT License](https://opensource.org/licenses/MIT)

### Questions?

Please send your questions to kono@ucsd.edu.

&copy; 2017 UC, San Diego
[Trey Ideker Lab](https://healthsciences.ucsd.edu/som/medicine/research/labs/ideker/Pages/default.aspx)

Developed and maintained by [Keiichiro Ono](http://keiono.github.io/).