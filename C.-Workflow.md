### Content

This section describes the workflow for operations on box models with theoretical submodels

- [Modelling objective](#modelling-objective)
- [Analysis of observation](#analysis-of-observation)
- [Black box model](#black-box-model)
- [Initial operation setup](#initial-operation-setup)
- [Theoretical submodel pool](#pool-of-theoretical-submodels)
- [Second operation setup](#second-operation-setup)
- [Light gray box models](#light-gray-box-models)
- [Dark gray box models](#dark-gray-box-models-if-no-unique-model-output)
- [Medium gray box models](#medium-gray-box-models)
- [Best box model candidate](#selection-and-evaluation-of-best-model-candidate)
- [Optimization and inverse problem solution](#optimization-and-inverse-problem-solution)
 
***

#### Modelling objective
   - Differentiate into inverse problem, optimization, failure analysis
   - Define cost function for optimizations
***
<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>

#### Analysis of observation
   - Check data consistency
   - [Define dimensionless groups](https://github.com/dwweiss/grayboxes/blob/master/doc/modelling/buckingham_pi.pdf)
   - Normalize data
   - Define unique model output (optional)
***
<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>

#### Black box model
   - Remove unique process output (optional)
   - Train model with variation of model complexity
   - Measure sensitivity with regard to process input
   - Define applicable process input ranges
   - Evaluate with process input of observed data
***
<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>

#### Initial operation setup
  - Perform variations of forward/optimization/inverse operations until initial white box model from work item [[wht]](#pool-of-theoretical-submodels) is ready
  - Check optimizer performance with regard to the expectations defined in work item [[obj]](#modelling-objective) and correct objective setup if needed  
***
<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>

#### Initial white box model 
  - Make an easy basic theoretical submodel _f_<sub>0</sub> (_x_) 
  - Measure sensitivity of model with regard to common input
  - Define applicable common input ranges
  - Evaluate with common input of observed data
  - Assign this _f_<sub>0</sub> (_x_) to initial white box model
***
<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>

#### Second operation setup
  - Evaluate performance of 
      - initial white box model and 
      - black box model
    by performing selected operation trials  
  - Select preliminary box model    
  - Repeat operation until gray box model candidates from work items [[lgr]](#light-gray-box-models), [[dgr]](#dark-gray-box-models-if-no-unique-model-output) or [[mgr]](#medium-gray-box-models) are released for operations  
***
<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>

#### Pool of theoretical submodels
  - Experiment with multiple variants of _f_ (_x_) 
  - Collect pool of theoretical submodel candidates <em><b>f</b></em> (_x_)  
  - Measure sensitivity of models with regard to common input
  - Define applicable common input ranges
  - Evaluate with common input of observed data
***
<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>

#### Select gray box model type
  - Chose
    1. Light gray box if only fine-tuning of theoretical seems to be required
    2. Dark gray box if theoretical model does not have unique output
    3. Medium  gray box otherwise
***
<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>

#### Light gray box models
  - Add tuning parameter to input of models from pool of theoretical submodels <em><b>f</b></em> (_x_)
  - Measure sensitivity of models with regard to tuning input
  - Define limits of process input
  - Evaluate with process input of observed data
  - Estimate degree of blackness
***
<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>

#### Dark gray box models if no unique model output
  - Measure sensitivity of model with regard to process input
  - Define limits of process input
  - Evaluate with process input of observed data
  - Estimate degree of blackness
***
<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>

#### Medium gray box models
  - Measure sensitivity of model with regard to process input
  - Define limits of process input
  - Evaluate with process input of observed data
  - Estimate degree of blackness
***
<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>

#### Selection and evaluation of best model candidate
- Estimate degree of blackness
- Recommend regularization parameter of neural networks 
***
<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>

#### Second operation setup
  - Evaluate performance of 
      - initial white box model and 
      - black box model
    by performing selected operation trials  
  - Select preliminary box model    
  - Repeat operation until gray box models from work items [[lgr]](#light-gray-box-models), [[dgr]](#dark-gray-box-models-if-no-unique-model-output) or [[mgr]](#medium-gray-box-models) are ready  
***
<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>


#### Optimization and inverse problem solution
- Define constraints from modeling objective
- Define constraints from model sensitivity
***
<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>
