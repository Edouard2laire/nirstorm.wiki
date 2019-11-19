#  Statistics in fNIRS - General Linear Model

Contributors : 
Edouard Delaire, Zhengchen Cai, Tomas Vincent, Christophe Grova (* TODO*) 

## Introduction 

This tutorial illustrates how to determine what region is activated when a subject is performing a specific task using the so-called "General Linear Model" in NIRSTORM. This tutorial will cover both subject and group level analysis.  This tutorial will be composed of three part. First, we will cover the theory of the General Linear Model and how to compute statistics from it. Then, in a [second part](https://github.com/Edouard2laire/nirstorm/wiki/Statistics-in-fNIRS---Part-II.-General--Linear-Model-in-the-channel-space) we will explain how to perform this analysis in NIRSTORM in the channel space. Finally, we will see how to perform the same analysis but along the cortical surface.

## Requirements 

* you have already completed the [brainstorm introduction tutorials #1 to #6](http://neuroimage.usc.edu/brainstorm/Tutorials) and be able to run the basic fNIRS analysis ( see [Nirstorm tutorial](http://neuroimage.usc.edu/brainstorm/Tutorials/NIRSFingerTapping))
* you have read the [statistics brainstorm advanced tutorial](https://neuroimage.usc.edu/brainstorm/Tutorials/Statistics) 
* The [NIRSTORM plugin](https://github.com/Nirstorm/nirstorm#installation) has been installed.


## Theory : Description of the General Linear Model 

The main objectives of the GLM is to model our signal which are the HbO and HbR variation obtained from the MBLL by a series of function called regressor that modeled our conditions such as task or rest and regressors that model nuisance components (for example related to heart beat or respiration).
This model is the standard model use to analyze functional MRI data[11] and consists in finding the contribution of each regressor to the measured signal. To do so, in each channel we considered the following multiple linear regression equation:
Y = Xβ + E, 
where Y is a vector (t × 1) that contains the haemodynamics data for a specific channel for t times, X is a matrix (t × ncond) called the design matrix where each column corre- sponds to a specific regressor, β is a vector (ncond × 1) that contains the weight associated to each regressor and E is an additive noise.

The design matrix X is obtained using the standard hemodynamic response as detailed by Scholkmann et al. (2014). This typical hemodynamic response is then convolve with the experimental design. 

![Design matrix X](https://i.imgur.com/QMc1XBL.png)

Here we 





## Utilization of the General Linear Model in the channel space

https://github.com/Edouard2laire/nirstorm/wiki/Statistics-in-fNIRS---Part-II.-General--Linear-Model-in-the-channel-space

## Utilization of the GLM along the cortical surface 

https://github.com/Edouard2laire/nirstorm/wiki/Statistics-in-fNIRS---Part-III-.--Utilization-of-the-GLM-along-the-cortical-surface