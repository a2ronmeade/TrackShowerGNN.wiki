The goal of this project is to create a Graph Neural Network (GNN) that can distinguish between track and shower clusters. Track and shower classification is important because it separates tracks from muons, protons, and charged pions from showers made by electrons, positrons and photons.  
  
DUNE uses LArTPCs which produce high resolution 3D pixel-like data of particle hits. The advantage of using a GNN for this project over something like a Convolutional Neural Network (CNN, a classic machine learning classifcation tool for pixel-like structured objects or images) is that while CNNs operate on ALL pixels, a GNN only operates on the actual hits measured by treating them as nodes.<sup>1</sup> This allows GNN models to perform much more efficiently on objects such as LArTPC clusters as they tend to be very sparse, and a CNN would waste computational power on empty space. 

The notebook provides a comprehensive workflow starting from Pandora output root files all the way to track/shower classification scores and plots for analysis. The layout of the GNN is in **Data and GNN Structure** and description of all the sections is discussed further in **Notebook Overview**. 

&nbsp;  
&nbsp;  
&nbsp;  
References:

**[1]** Aurisano, A., Hewes, V., Cerati, G., Kowalkowski, J., Lee, C. S., Liao, W., Grzenda, D., Gumpula, K., & Zhang, X. (2024). Graph neural network for neutrino physics event reconstruction. Physical Review D, 110(3), 032008. https://doi.org/10.1103/PhysRevD.110.032008 

**[2]** Fourier Features Let Networks Learn High Frequency Functions in Low Dimensional Domains, M. Tancik, P. P. Srinivasan, B. Mildenhall, S. Fridovich-Keil, N. Raghavan, U. Singhal, R. Ramamoorthi, J. T. Barron, and R. Ng, arXiv 2006.10739 (2020). 