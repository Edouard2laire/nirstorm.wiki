* Warning : This tutorial describe a Work In Progress feature and might be subject of change. Please don't hesitate to give us feedback and questions by submitting new issues.


This tutorial illustrates how to apply the General Linear Model in nirstorm to perform statistical analysis in the channel space. This tutorial will cover both individual analysis and group analysis



Authors:
* Edouard Delaire, PERFORM Centre and physics dpt., Concordia University, Montreal, Canada
* Thomas Vincent, PERFORM Centre and physics dpt., Concordia University -- EPIC Center, Montreal Heart Institute, Montreal, Canada

## Presentation of the experiment
* 12 right-handed subject 
* 5 minutes of baseline followed by a block-design dominate hand grasping task.
* Block design : 15 to 20 secs rest followed by 15 secs of task. Repeated 15 times
* 60 channels covering the visual area and the two motor cortex [ see figure 1]
* 2 wavelengths: 685nm and 830nm
* Sampling rates : 12.5Hz 

![Fig. 1 Montage](https://i.ibb.co/n064dgm/montage.png )

*Fig. 1 Montage*


## Data setup 
* From the menu of the Brainstorm main panel:
File > Load protocol > Load from zip file > Select the downloaded protocol file: protocol_nirs_glm_channel_space.zip

## Pre-processed functional data

Please refer to [this tutorial](http://neuroimage.usc.edu/brainstorm/Tutorials/NIRSFingerTapping) for details on how to perform pre-processings.

The functional view of the protocol should consist of:

![Fig. 2 Functional view of the protocol](https://i.ibb.co/PhwSzn5/protocol.png) 

* **GraspingRight** contains the raw data
* **GraspingRight_Hb** contains the  contains pre-processed data:
  * Hb [Topo] contains the variations of concentration of oxy-hemoglobin (HbO), deoxy-hemoglobin (HbR) and total hemoglobin (HbT) from the measured light intensity time courses at different wavelengths.  The MBLL should be computed using the 5 first minutes of measurement as baseline windows.
   * Hb [Topo] | band(0.01-0.15Hz) contains the filtered data use later as the input of the GLM when using a pre-coloring strategy. 
   * AvgStd: GraspingRight (14) contains a windows-average of the data centered on each motor task [ see figure 3]

![Fig. 3 Visualization of the haemodynamic response](https://i.ibb.co/sgCsZRH/Nirs-response-visualisation.png)

*Fig. 3 Visualization of the haemodynamic response* 


## First Level Analysis (subject level)

The first level analysis relies on the so-called General Linear Model.  In a first time, we will explain the GLM using the pre-coloring method. The difference between pre-coloring and pre-whitening will be explained at the end of this tutorial.

The statistical analysis is done in 3 steps : 
* First, fitting the GLM model to the data using 'GLM - 1st level design and fit'
* then, compute the contrast using 'GLM - 1st level contrast'
* and finally, compute the ttest using 'GLM - contrast t-test'

### Fitting the GLM model to the data 

Drag and drop "Hb [Topo] | band(0.01-0.15Hz)" into the process field and press "Run". In the process menu, select "NIRS-wip > GLM - 1st level design and fit.

![Fig. 4 GLM parameters](https://i.ibb.co/Vqd92Bt/pre-coloring-GLM-fit.png)

*Fig. 4 GLM parameters*

This process takes the following parameters 
* Signal Information
   * Applied High-pass filter : enter the value of the low-cutoff frequency used to remove low-frequency drift ( 0.01 here)  
   * Ignore starting signal : enter the windows of time that you want to ignore from the beginning of the file. This can be useful if you want to ignore motion in the beginning of your recording or to separate the baseline from the actual task.
* Optimization Method
    * 
* Serial Correlation Pre-processing
    * Method : Select the method to handle serial correlation in the noise. Pre-coloring will filter the data with the canonical HRF as define in NIRS-SPM. Pre-whitenning will fit a specific model to the noise and remove it. Pre-whitenning is more detailed at the end of this tutorial.

* Design Matrix
   * Stimulation events : enter the name of the events used to compute the sign matrix. 
   * HRF model : select the model of the haemodynamic response that will be convoluted with your experimental design
   * Add constant regressor : if checked, a constant regressor will be added to the design matrix

#### Outputs : 

The process will output a file called 'Hb [Topo] | band(0.01-0.15Hz) | GLM OLS_precoloring fitted model'. This file contains all the information about the model that have been fitted : - the B map, the design matrix, the covariance matrix, the residual mse, and the associate degree of freedom that will be used to perform the student-test. 

You can display the B-map by double-clicking on the file. Each time point correspond to a specific regressor. You can also export this structure to Matlab to review the design matrix or the other parameters of the model.

![*Fig. 5 GLM outputs*](https://i.ibb.co/CwRW95K/Bmap.png)

*Fig. 5 Review of the fitted model*

You can also ask the process to store the following additional information : 
* Residual : contains the residual data that cannot be explained by the model (eg noise)
* Fit : contains the signal explained by the model (X*B) 

### Compute contrast
![](https://i.ibb.co/0pbbWrN/contrast.png)

The goal of this process is to compute a contrast and its variance from a GLM result before computing the student test.
Drag and drop "Hb [Topo] | band(0.01-0.15Hz) | GLM OLS_precoloring fitted model" into the process field and press "Run". In the process menu, select "NIRS-wip > GLM - 1st level contrast.

This process take the contrast vector as input. 
You can either enter it as a SPM-like vector (eg '[ 1 -1]') or as a human-readable
strings (eg '+ GraspingRight - Rest').

This will output a file called 'GLM con  + GraspingRight  - Rest' that contains the contrast matrix (eg cB) and its associate covariance matrix.

### Compute student test

![](https://i.ibb.co/T2vc5pk/ttest.png)

Drag and drop "GLM con  + GraspingRight  - Rest" into the process field and press "Run". In the process menu, select "NIRS-wip > GLM - contrast t-test.

This will produce a file called 't-stat <> 0 : GLM con  + GraspingRight  - Rest'. To view the result, double click on this file. This will open a windows showing the t-value contains into the file, you can then right-click on this figure and chose 'View topography'.  You can then review the results for HbO or HbR by right-clicking on this new figure and selecting Montage > HbO > HbO or Montage > HbR > HbR as described in the next figure.

![](https://i.ibb.co/Q8Y3ym2/GLM-view.png)

You can also use brainstorm panel to chose the statistical threshold and the method for multiple comparison correction that you want to use as described in the next figure.
![](https://i.ibb.co/GJvFKwV/GLM-panel.png) 

## Second Level Analysis (group level)
In order to process the group level analysis, you have to do the subject analyssi for each suject. You should end up with 11 files named "Hb [Topo] | band(0.01-0.15Hz) | GLM OLS_precoloring fitted model" (one file per subject)

In order to compute the group level analysis, drag and drop tem into the process field and press "Run". In the process menu, select "NIRS-wip > GLM - MFX group t-test.

**Note** : In this process, we assume that the montage is consistent across subject. (eg the montage is the same for each subject). This process will only keep the non-bad channel from all the subject. If you are using a different montage for each subject or have missing channels, we recommend you to project the concentration variation on the cortex before doing the GLM. For more information see [this tutorial](add)

## GLM Using pre-whitenning 

The pre-whitening method implemented here will remove the noise auto-correlation by iteratively fit an AR(1) model to the noise.

There is two major difference in the data processing when using pre-whitening : 
- You should resample the data to 5hz. This is needed because the pre-whitening process can be very long to run when the sampling rate is high. (approximately 30 minutes for one subject of this dataset after the resampling)
- You should not use a low-pass filter as it will increase the auto-correlation of the noise. You can then replace the band-pass filter by a high-pass filter  with low cutoff frequency of 0.01Hz.

You can then use the 'GLM - 1st level design and fit' process with the following parameters : 



The rest of the pipeline is then similar between pre-whitening and pre-coloring
 

 