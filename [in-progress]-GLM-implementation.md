This page is aimed to describe our specific implementation of the GLM in Brainstorm.

# Processes


## process_nst_compute_design_matrix

![](http://i65.tinypic.com/qswor7.png)

This process return the design matrix specification from the events, convolved with the canonical HRF.
Inputs : 
* Hb data
* Basis function ( Hrf, Gamma ...) 
* Trend function ( Constant ) 

Output : 
* Design matrix

## process_nst_compute_glm
This process aimed to determine the weight for the B matrix. Such as Y = XB +e. This process also return the error e that is made when using this model.

Inputs : 
* Hb data
* Design matrix or a design_matrix_mat structure. 

Output : 

* B and the standard error e
or a ChannelStats structure 

# Data Structure
Our first process works by saving our data into a 'matrixmat' structure but for a better implementation we propose to implement new data structure in order to hold GLM parameters and data. having our own data structure will also let us define our own visualisation process ( eg visualisation of the design matrix, or the B parameters )  

## design_matrix_mat : 
This structure will hold information about the design matrix  such as : 
* Regressors name 
* Basis function 
* Trend function 
* X : the design matrix

## ChannelStats
Similarly to Huppert's toolbox ( see [ChannelStats](https://bitbucket.org/huppertt/nirs-toolbox/src/default/%2Bnirs/%2Bcore/%40ChannelStats/ChannelStats.m) ), ChannelStats holds subject and group level channel statistics info such as : 

* description  - description of data (e.g. filename)
* variables    - a table containing w/ source, detector, type, cond for each regression coefficient

* beta         - regression coefficients
* covb         - covariance of beta
* dfe          - degrees of freedom

* e            - standard error
* cove         - covariance of the standard error 


* demographics - Dictionary containing demographics info (e.g. demographics('age') returns 28)
* conditions   - (dependent) list of stim conditions

* tstat        - (dependent) t-stats of beta
* p            - (dependent) p-values of beta
* q            - (dependent) q-values of beta (false discovery rate)
