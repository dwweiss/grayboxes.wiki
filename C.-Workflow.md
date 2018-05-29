### Content

This section describes the workflow for creation of the model pool, candidate selection and evaluation.

1. [Modelling objective](#1-modelling-objective)
2. [Analysis of observation](#2-analysis-of-observation-data-and-rules)
3. [Black box model](#3-create-black-box-model)
4. [White box model pool](#4-create-pool-of-white-box-model-pool)
5. [Light gray box models](#5-create-light-gray-box-models)
6. [Dark gray box models](#6-create-dark-gray-box-models-if-no-unique-model-output)
7. [Medium gray box models](#7-create-medium-gray-box-models)
8. [Selection and evaluation of best model candidate](#8-selection-and-evaluation-of-best-model-candidate)
9. [Optimization and inverse problem solution](#9-conduct-optimization-and-inverse-problem-solution)
 
***

#### 1. Modelling objective

   - Differentiation into inverse problem, optimization, failure analysis
   - Definition of objective function

***

<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>

#### 2. Analysis of observation (data and rules)

   - Consistency check
   - [Definition of dimensionless groups](https://github.com/dwweiss/grayboxes/blob/master/doc/modelling/buckingham_pi.pdf)
   - Data normalization
   - Specification of unique model output (optional)

***

<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>

#### 3. Create black box model

   - Removal of unique process output (optional)
   - Sensitivity of trained model with regard to process input
   - Limits of process input
   - Evaluation with input of observed data

***

<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>

#### 4. Create pool of white box models

Experimenting with different models is needed if unusual problems are modeled. The white box model pool <em><b>f</b></em> (_x_) can hold multiple variants of _f_ (_x_).   

  - Sensitivity of models with regard to common input
  - Limits of common input
  - Evaluation with common input of observed data

***

<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>

#### 5. Create light gray box models
  - Adding of tuning input to model from pool of white box models
  - Sensitivity of model with regard to tuning input
  - Limits of process input
  - Evaluation with process input of observed data
  - Estimation of degree of blackness

***

<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>

#### 6. Create dark gray box models if no unique model output
  - Sensitivity of model with regard to process input
  - Limits of process input
  - Evaluation with process input of observed data
  - Estimation of degree of blackness

***

<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>

#### 7. Create medium gray box models
  - Sensitivity of model with regard to process input
  - Limits of process input
  - Evaluation with process input of observed data
  - Estimation of degree of blackness

***

<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>

#### 8. Selection and evaluation of best model candidate

- Degree of blackness
- Recommendation for regularization of neural networks 

***

<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>

#### 9. Conduct optimization and inverse problem solution

- Define constraints from modeling objective
- Define constraints from model sensitivity

***

<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>
