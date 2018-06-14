This page is aimed to describe our specific implementation of the GLM in Brainstorm.

# Processes


## process_nst_compute_design_matrix
This process return the design matrix specification from the events, convolved with the canonical HRF.
Inputs : 
* Hb data
* Basis function ( Hrf, Gamma ...) 
* Trend function ( Constant ) 

Output : 
* Design matrix

## process_nst_compute_ols
This process aimed to determine the weight for the B matrix. Such as Y = XB +e. This process also return the error e that is made when using this model.

Inputs : 
* Hb data
* Design matrix

Output : 
* B 
* Error : e 

# Data Structure
Our first process work by saving our data into datamat structure but for a better implementation we propose to implement new data structure in order to hold GLM parameters and data. 





