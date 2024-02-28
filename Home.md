<img src="https://github.com/dwweiss/grayboxes/blob/master/doc/logo/logo_colored.png"
alt="IMAGE ALT TEXT HERE" width="50" height="50" border="10" />
&nbsp;  &nbsp; <em><b><font size="20"> grayboxes </font></b></em>


Implementation of gray box models in process modelling

***

### Abstract

Data-driven modelling is gaining interest due to the availability of machine learning tools such as TensorFlow, Torch, Neurolab etc. The success of data-driven tools is bound to the availability of large data sets. Estimations beyond the original observation range are very limited.

In contrast, multi-purpose packages employing finite element or finite volume methods are not dependent on data. They are often limited in reproducing the behavior of processes with chaotic elements as for instance in welding.

A remedy is the combination of theoretical (white box) with empirical (black box) models. Such gray box models lower the expenses of theoretical model development and can be calibrated to observed data, however it is still difficult to estimate the split in the share of the empirical submodel relative to the theoretical one. 

The availability of such an estimate is essential for evaluation of the model reliability and its further development.  _grayboxes_ contributes to both the creation and the evaluation of hybrid models. A Python framework for implementation of
white box, gray box and black box models is provided. The generic box model concept and the possibility to distribute theoretical submodels over subdomains supports collaboration.





