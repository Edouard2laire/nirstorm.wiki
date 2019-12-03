#  Statistics in fNIRS - General Linear Model

Contributors : 
* Edouard Delaire, PERFORM Centre and physics dpt., Concordia University, Montreal, Canada
* Mélanie Pélégrini-Issac, Sorbonne Université, CNRS, INSERM, Laboratoire d’Imagerie Biomédicale, LIB, F-75006, Paris, France 
* Fida Najjar, Sorbonne Université, CNRS, INSERM, Laboratoire d’Imagerie Biomédicale, LIB, F-75006, Paris, France
* Laurent Hugueville, Institut du Cerveau et de la Moelle épinière – ICM, Sorbonne Universités, UPMC Univ Paris 06, Inserm U1127, CNRS UMR 7225, Paris, France
* Denis Schwartz, Institut du Cerveau et de la Moelle épinière – ICM, Sorbonne Universités, UPMC Univ Paris 06, Inserm U1127, CNRS UMR 7225, Paris, France
* Thomas Vincent, PERFORM Centre and physics dpt., Concordia University -- EPIC Center, Montreal Heart Institute, Montreal, Canada
* Christophe Grova, PERFORM Centre and physics dpt., Concordia University, Montreal, Canada


## Introduction 

This tutorial illustrates how to determine what region is activated when a subject is performing a specific task using the so-called "General Linear Model" in NIRSTORM. This tutorial will cover both subject and group level analysis.  This tutorial will be composed of three part. First, we will cover the theory of the General Linear Model and how to compute statistics from it. Then, in a [second part](https://github.com/Edouard2laire/nirstorm/wiki/Statistics-in-fNIRS---Part-II.-General--Linear-Model-in-the-channel-space) we will explain how to perform this analysis in NIRSTORM in the channel space. Finally, we will see how to perform the same analysis but along the cortical surface.

## Requirements 

* you have already completed the [brainstorm introduction tutorials #1 to #6](http://neuroimage.usc.edu/brainstorm/Tutorials) and be able to run the basic fNIRS analysis ( see [Nirstorm tutorial](http://neuroimage.usc.edu/brainstorm/Tutorials/NIRSFingerTapping))
* you have read the [statistics brainstorm advanced tutorial](https://neuroimage.usc.edu/brainstorm/Tutorials/Statistics) 
* The [NIRSTORM plugin](https://github.com/Nirstorm/nirstorm#installation) has been installed.


## Theory : Description of the General Linear Model 

In order to use General Linear Model two main steps are required : first, modeling the expected response and using a multiple linear regression to detect the importance of each expected response in the acquired signal, then using student t-test to detect significant responses. 


The model used here is the standard model use to analyze functional MRI data and consists in finding the contribution of each regressor to the measured signal. To do so, in each channel we considered the following multiple linear regression equation:  Y = Xβ + E, 
where Y is a vector (t × 1) that contains the haemodynamics data for a specific channel for t times, X is a matrix (t × ncond) called the design matrix where each column corresponds to a specific regressor, β is a vector (ncond × 1) that contains the weight associated to each regressor and E is an additive noise.

The design matrix X is obtained using the standard hemodynamic response as detailed by Scholkmann et al. (2014). This typical hemodynamic response is then convolve with the experimental design. 

![Design matrix X](https://i.imgur.com/QMc1XBL.png)

In order to deal with the serial correlation of the residual, two options are implemented here : pre-whitening that use an AR(1) model to model the residuals, and pre-coloring that apply a filter to the data with a well-known auto-correlation structure to overwrite the unknown correlation of the noise. 

We then detect the significant activation by doing the two following hypotheses : 

![hypothesis](https://i.ibb.co/d4xdTk2/Capture-d-cran-2019-11-19-15-03-37.png) 

which lead to the following student t-test : 

![student t-test](https://i.ibb.co/KKx32Hs/Capture-d-cran-2019-11-19-15-04-06.png)
with sigma the corresponding variance. 


## Utilization of the General Linear Model in the channel space

https://github.com/Edouard2laire/nirstorm/wiki/Statistics-in-fNIRS---Part-II.-General--Linear-Model-in-the-channel-space

## Utilization of the GLM along the cortical surface 

https://github.com/Edouard2laire/nirstorm/wiki/Statistics-in-fNIRS---Part-III-.--Utilization-of-the-GLM-along-the-cortical-surface