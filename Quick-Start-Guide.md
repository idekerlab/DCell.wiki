# Overview

## News
* 8/28/2017 - Updated for Deep-Cell version 1.2.0.

***[DeepCell Web](http://deep-cell.ucsd.edu/)*** has two main features, which are:

1. **Subsystem browser** - for visualizing structure of the subsystem used as the neural networks
1. **Gene deletion translator** - for calling DeepCell neural network service to simulate gene deletion

These two features are independent to each other and you can use any of these during your session with the DeepCell Web.

# Basic User Interface

DeepCell Web is a single page web application and you can access all of its features from the following interface: 

![](https://raw.githubusercontent.com/idekerlab/deep-cell/1.2.0/docs/images/1.2-overview.png)

The image above is the overview of the DeepCell web application.  There are three sections:

1. Subsystem View - a visualization of cellar system used as the neural network.
1. Search Panel - Search genes and terms, and build query for simulation
1. Command buttons - Pan/Zoom and show/hide setting panel

![](https://raw.githubusercontent.com/idekerlab/deep-cell/1.2.0/docs/images/1.2-searchpanel.png)
(Search Panel)

# How to Use

## 1. Use DeepCell Web as a subsystem browser

The main view of this application is designed for browsing GO/CLIXO representation of the subsystems.  This visualized tree (internally, it's a DAG) is the neural network used for the translator and users can see the actual structure of the ANN visually with this feature.

### Browsing Subsystem

The main visualization section is interactive. You can use the following actions to zoom/pan the view, just like map applications (e.g., Google Map).

* **Zoom** - Mouse wheel
* **Pan** - Left-click and drag
* **Fit the entire tree** - Click the **Fit Content** button on the left

To show the details about the term, just click it to open the property panel.

#### Select Model (neural network)

In this version, DeepCell Web contains the following models:

* [Gene Ontology](http://www.geneontology.org/)
* [CLIXO](https://academic.oup.com/bioinformatics/article/30/12/i34/389066/Inferring-gene-ontologies-from-pairwise-similarity) 

By default, *Gene Ontology* is displayed in the main view.  You can switch the model from the Search Panel:

1. Click **BROWSE CELL STRUCTURE** tab
1. Select a model from **Structural Hierarchy** selector

Note that it takes 10-20 seconds to switch the model since it downloads and render new data from the server and redraw the new subsystem tree. 

### Browse Cell Structure

If you are interested in specific terms or biological functions, you can use the Subsystem Search to find those.

#### Run Sample search
To run some sample search, you can just select one of the examples from the drop-down list under **Subsystem Search**.

#### Search Subsystem
1. Click ***BROWSE CELL STRUCTURE*** tab in the search panel on the upper left
1. Type keywords (e.g. DNA repair), gene names (e.g. REV7) or subsystem ID (e.g. GO:0006282) you are interested in
1. Click search button (magnifier icon)

![](https://raw.githubusercontent.com/idekerlab/deep-cell/1.2.0/docs/images/1.2-subsystem-search.png)

Now you can see the terms found by the query.  Click the term name to zoom in.  If you click the term in the main view, it shows the details for the terms in a separate panel.  Click a gene name to expand the details for the gene.


## 2. Use as Gene Deletion Translator

In addition to subsystem browser, this web application can run the translator service from Search Panel. 

### Run Examples

![](https://raw.githubusercontent.com/idekerlab/deep-cell/1.2.0/docs/images/1.2-example-search.png)

You can build a sample queries by selecting examples from **Simulation Examples** drop-down list.  Just select one of the examples, select those genes, and press **RUN**.

### How to run the simulation

1. Click ***SEARCH GENES*** tab
1. Type keywords or exact gene ID for searching genes you want to use for the translation.
1. Select *TWO genes* from the list.  Note that you need to select exactly two genes.
1. Click the ***RUN*** button.  This send the pair of genes to the DeepCell server and run the simulation.  Usually, it takes few seconds to finish.
1. Browse the result.  This is just like the main ontology viewer.  Use your mouse/trackpad to zoom/pan the result view.

#### Limitations
For this version, you can choose up to two genes for the simulation.  

### Result Viewer
When the simulation finishes, the app displays simulation result as an interactive network view.  It has two modes: basic and neural network views.

#### Basic Network View
This view shows routes from the pair of genes to the root of the ontology tree.  Size of the term represents importance of the term in the result.

![](https://github.com/idekerlab/deep-cell/blob/master/docs/images/result-view.png)

Once you click the term, the internal neurons used in the ANN will be displayed.

![](https://github.com/idekerlab/deep-cell/blob/master/docs/images/neuron-expanded.png)

##### Neural Network View

In the DeepCell service, the ontology DAG is used as a neural network.  This view represents the hidden neurons in the terms.  If you choose _Show Neurons_ option, it expands all nodes to show the internal neurons.

![](https://github.com/idekerlab/deep-cell/blob/master/docs/images/neural-network-view.png)

