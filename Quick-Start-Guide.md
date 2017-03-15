# Overview

***[DeepCell Web](http://deep-cell.ucsd.edu/)*** has two main features, which are:

1. **Ontology DAG (tree) browser** - for visualizing structure of the neural networks
1. **Gene deletion translator** - for calling DeepCell neural network service to simulate gene deletion

These two features are independent to each other and you can use any of these during your session with the DeepCell Web.


# Basic User Interface

DeepCell Web is a single page web application and you can access all of its features from the following interface: 

![](https://github.com/idekerlab/deep-cell/blob/master/docs/images/overview-annotated.png)

# How to Use

## 1. Use DeepCell Web as an Ontology Browser

The main view of this application is designed for browsing GO/CLIXO ontology.  This visualized ontology tree is the neural network used for the translator and users can see the actual structure of the ANN visually with this feature.

### **Browsing**

The main visualization section is interactive. You can use the following actions to zoom/pan the view, just like map applications (e.g., Google Map).

* **Zoom** - Mouse wheel
* **Pan** - Left-click and drag
* **Fit the entire tree** - Click the **Fit Content** button on the left

To show the details about the term, just click it to open the property panel.

#### Select an ontology (neural network)

In this version, DeepCell Web contains the following ontologies:

* [Gene Ontology](http://www.geneontology.org/)
* [CLIXO](https://academic.oup.com/bioinformatics/article/30/12/i34/389066/Inferring-gene-ontologies-from-pairwise-similarity) 

By default, *Gene Ontology* is displayed in the main view.  You can switch the view by selecting one of these from the Neural Network Selector menu on the upper right hand side.  Note that it takes 10-20 seconds to switch the neural network since it downloads and render new data from the server. 

#### **Locate Terms**

![](https://github.com/idekerlab/deep-cell/blob/master/docs/images/go-details.png)

If you are interested in specific terms or biological functions, you can use the term locator to find the terms of your interest. Just type in the keywords/term name to find them.


### 2. Use as Gene Deletion Translator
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

