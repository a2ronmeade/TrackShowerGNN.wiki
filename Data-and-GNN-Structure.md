The classification model is a custom made GNN designed to classify LArTPC detector hit clusters by learning from both hit-level features as well as cluster-level summary features. 

<u>Graph Creation</u>
* Each detector hit is represented as a node with its spatial and time coordinates, as well as energy deposited as features. 
* Before graphs are processed, the spatiotemporal coordinates are transformed by Fourier feature encodings to provide a representation of high-frequency patterns.
* Edges between the hits are created through Delauney Triangulation (which in 3D would be more aptly described as Delauney Tetrahedronalization). 

<u>Model Structure</u>
* These graphs are then passed through four RelativeEdgeConv layers, where each convolution uses node features and relative feature and spatial differences to capture geometric and feature structures and variations. Each layer includes normalization, Tanh activation, and dropout to enhance generalization. 
* Node embeddings are aggregated into graph-level representations with a combination of global mean and max pooling, and multi-head attention pooling.
* The cluster-level features are also passed through a MLP before being combined with the graph representations. 

<u>Outputs</u>
* This combined feature vector is passed through a fully connected classifcation model with GELU and Tanh activations and eventually produces a single binary classification score ranging between 0 and 1. 

<u>Training</u>
* The network is trained using binary cross-entropy and class weighting (since the dataset consisted of about 1/3 showers and 2/3 tracks). 
* Optuna trial runs were used to find optimal hyperparameters. More on that is discussed in **Setup and Configuration**

