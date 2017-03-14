# DeepCell Web v1.0

## Introduction

![](https://github.com/idekerlab/deep-cell/blob/master/docs/images/overview.png)

***DeepCell Web*** provides simple user interface to browse ontology DAG and access to the DeepCell neural network service for translating gene deletion.

* [Quick Start Guide](Quick-Start-Guide) - Please read this first!

### Overview
There are two main features in this application:

* Ontology DAG (tree) browser
* Gene deletion translator

### Ontology DAG Browser

The main view is designed for browsing GO/CLIXO ontology as a tree.  The tree visualization is interactive, and you can use the following actions to zoom/pan the view:

* Zoom-in/out - Mouse wheel
* Pan - Left-click and drag

To show the details about the term, just click it to open the property panel.

#### Term Search

![](https://github.com/idekerlab/deep-cell/blob/master/docs/images/go-details.png)

If you are interested in specific terms or biological functions, you can use the term locator to find the terms of your interest. Just type in the keywords/term name to find them.


### Gene Deletion Translator
1. Search genes - you can use keywords or exact gene ID for searching genes you want to use for the translation.
1. Select genes - To select genes you want to send to the DeepCell server, just click the check box on the left of the gene name.
1. Click RUN - This send the pair of genes to the DeepCell server and run the simulation.  Usually, it takes few seconds to finish. 

#### Limitations
For this version, you can choose up to two genes for the simulation.  

#### Result Viewer
After few seconds, the app displays the result of the translation as an interactive network view.

##### Basic Network (DAG) View
Size of the term represents importance of the term in the result.

![](https://github.com/idekerlab/deep-cell/blob/master/docs/images/result-view.png)

Once you click the term, the internal neurons used in the ANN will be displayed.

![](https://github.com/idekerlab/deep-cell/blob/master/docs/images/neuron-expanded.png)

##### Neural Network View

If you choose _Show Neurons_ option, it expands the nodes to show the internal neurons.

![](https://github.com/idekerlab/deep-cell/blob/master/docs/images/neural-network-view.png)


## Developer's Guide
(TBD)

### Deploy your own DeepCell Server
(TBD)

### License
MIT

## Questions?

Please send your kono ucsd edu