This wiki page is aimed at describing the specifications for the implementation of the GLM and associated statistical inference in Nirstorm. 
We would like Nirstorm to be able to compute a configurable, easy-to-use GLM for first (individual) and second (group) level analysis

# First level analysis

Y = XB + e

## Design matrix X

- Define regressors based on events convolved by pre-defined basis functions (canonical HRF, HRF + derivatives...)
- Define regressors based on external measures
- Orthogonalize regressors of non-interest onto the event-based ones. 

## Fit
- Estimate serial (temporal) correlations using pre-whitening models (AR(1), 1/f)  or pre-colouring (Gaussian filter) approaches and estimate effective degrees of freedoms (Satterthwaite approximation [1])
- Estimate the B parameters (ReMl algorithm [2])

![Example of a design matrix](https://image.ibb.co/j34TTn/Design_Matrix_Hr_F.png)

- Be able to define a contrast matrix (general case : for t-test it will be a vector) testing for specific effects of interest.  
We can use the basic input format used in SPM, ie a vector of weights. But it can introduce some error since the user has to do the mapping with the regressors indexes himself.  
A better way could be to rely on semantic expression. Example:  
Let's say we have 4 regressors named reg_name1, reg_name2 ...   
The SPM-like contrast between the 2nd and last column is `0 1 0 -1`.  
Here we would have: `reg_name2 - reg_name4`.
  
- Perform a t-test or F-test according to the contrast matrix.
- Offer the possibility to threshold test values either with a Bonferroni correction or a more sophisticated multiple testing correction approach [3]
- Represent the results either on a 2D representation of the scalp, or as a texture projection on a 3D brain rendering ( using existing Brainstorm feature ) 


# Second level analysis

Including covariates at the group level will be achieved by adding specific regressors to the design (gender, age, metric from neuropsychological assessment...), by using the same mechanism as in the 1st level.

Then the fit can be performed by simple ordinary least-squares (no autocorrelation here). 

Perform one-sample or two-sample (paired or not) t-tests on contrast values obtained at the first level on a group of subjects.


# Interface with SPM
 
_Is this interface with SPM mandatory? Maybe we should review the [recent paper from Ted Huppert](http://www.mdpi.com/1999-4893/11/5/73) who did a lot of work to better statistically ground the GLM analysis for NIRS._

# Version breakdown

## v1 (draft)
- rely on band-passed filtered data
- design matrix specification from the events, convolved with the canonical HRF
- OLS fit
- mapping of estimated beta values on the montage (channel-space)
- SPM-like contrast vector
- Bonferroni correction
- second-level as a simple test on the average

## v2 (draft)
- output of statistics with p-value thresholding mechanism

## v3
- flexible design matrix definition with external regressors (use AUX channels, define proper external format if needed)
- orthogonalization mechanism
- AR model + ReMl fit
- F-test contrasts

## v4
- semantic contrast definition
- advanced multiple comparison correction methods

## v5
- add cortical projection (before or after GLM, to work out)



[1]Satterthwaite, F. E.,
An Approximate Distribution of Estimates of Variance Components,
Biometrics Bulletin

[2] K.J. Friston, D.E. Glaser, R.N.A. Henson, S. Kiebel, C. Phillips, J. Ashburner,
Classical and Bayesian Inference in Neuroimaging: Applications,
NeuroImage 

[3] W. D. Penny and A. J. Holmes.
Statistical Parametric Mapping: The Analysis of Functional Brain Images
Chapter 12. Random Effects Analysis. Academic Press, 2007
