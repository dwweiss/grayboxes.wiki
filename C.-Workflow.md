### Content

This section describes the workflow for creation of the model pool, candidate selection and evaluation.

1. [Modelling objective](#1-modelling-objective)
2. [Analysis of observation](#2-analysis-of-observation-data-and-rules)
3. [Black box model](#3-black-box-model)
4. [Theoretical submodel pool](#4-pool-of-theoretical-submodels)
5. [Initial operation setup](#5-initial-operation-setup)
6. [Light gray box models](#6-light-gray-box-models)
7. [Dark gray box models](#7-dark-gray-box-models-if-no-unique-model-output)
8. [Medium gray box models](#8-medium-gray-box-models)
9. [Best box model candidate](#9-selection-and-evaluation-of-best-model-candidate)
10. [Optimization and inverse problem solution](#10-optimization-and-inverse-problem-solution)
 
***

#### 1. Modelling objective
   - Differentiation into inverse problem, optimization, failure analysis
   - Definition of objective function
   - Define a pool of operation setups
   - Select an initial operation setup

***

<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>

#### 2. Analysis of observation (data and rules)
   - Consistency check
   - [Definition of dimensionless groups](https://github.com/dwweiss/grayboxes/blob/master/doc/modelling/buckingham_pi.pdf)
   - Data normalization
   - Definition of unique model output (optional)

***

<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>

#### 3. Black box model
   - Removal of unique process output (optional)
   - Sensitivity of trained model with regard to process input
   - Limits of process input
   - Evaluation with process input of observed data

***

<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>

#### 4. Pool of theoretical submodels
Experimenting with multiple variants of _f_ (_x_) results in pool of theoretical submodels <em><b>f</b></em> (_x_).   
  - Sensitivity of models with regard to common input
  - Limits of common input
  - Evaluation with common input of observed data

***

<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>

#### 5. Initial operation setup
  - Assign best candidate from pool of theoretical submodels to initial white box model
  - Evaluate performance of initial white box model and trained black box model
  - 

***

<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>

#### 6. Light gray box models
  - Adding of tuning input to models from pool of theoretical submodels <em><b>f</b></em> (_x_)
  - Sensitivity of models with regard to tuning input
  - Limits of process input
  - Evaluation with process input of observed data
  - Estimation of degree of blackness

***

<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>

#### 7. Dark gray box models if no unique model output
  - Sensitivity of model with regard to process input
  - Limits of process input
  - Evaluation with process input of observed data
  - Estimation of degree of blackness

***

<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>

#### 8. Medium gray box models
  - Sensitivity of model with regard to process input
  - Limits of process input
  - Evaluation with process input of observed data
  - Estimation of degree of blackness

***

<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>

#### 9. Selection and evaluation of best model candidate

- Degree of blackness
- Recommendation for regularization of neural networks 

***

<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>

#### 10. Optimization and inverse problem solution

- Define constraints from modeling objective
- Define constraints from model sensitivity

***

<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>
