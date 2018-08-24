### Content

This section describes the workflow for operations on box models with theoretical submodels

- [Modelling objective](#modelling-objective)
- [Analysis of observation](#analysis-of-observation)
- [Black box model](#black-box-model)
- [Initial operation setup](#initial-operation-setup)
- [Initial white box model](#initial-white-box-model)
- [Second operation setup](#second-operation-setup)
- [Pool of theoretical submodels](#pool-of-theoretical-submodels)
- [Select gray box model type](#select-gray-box-model-type)
- [Light gray box models](#light-gray-box-model)
- [Dark gray box models](#dark-gray-box-model)
- [Medium gray box models](#medium-gray-box-model)
- [Final operation setup](#final-operation-setup)
***

#### Modelling objective
   - Differentiate into inverse problem, optimization, failure analysis
   - Define cost function for optimizations
***

#### Analysis of observation
   - Check data consistency
   - [Define dimensionless groups](https://github.com/dwweiss/grayboxes/blob/master/doc/modelling/buckingham_pi.pdf)
   - Normalize data
   - Define unique model output (optional)
***

#### Black box model
   - Remove unique process output (optional)
   - Train model with variation of model complexity
   - Measure sensitivity with regard to process input
   - Define applicable process input ranges
   - Evaluate with process input of observed data
***

#### Initial operation setup
_repeat_
  - Perform variations of forward/optimization/inverse operations
  - Check optimizer performance with regard to the expectations defined in work item [[Modelling objective]](#modelling-objective) 
  - Correct objective setup in work item [[Modelling objective]](#modelling-objective) if objective definition fails

_until_ initial white box model from work item [[Initial white box model]](#initial-white-box-model) is available

_Delivery_: Initial operation result
***

#### Initial white box model 
  - Make an easy basic theoretical submodel _f_<sub>0</sub> (_x_) 
  - Measure sensitivity of model with regard to common input
  - Define applicable common input ranges
  - Evaluate with common input of observed data
  - Assign this _f_<sub>0</sub> (_x_) to initial white box model
***

#### Second operation setup

_repeat_
  - Perform variations of forward/optimization/inverse operations on
      - initial white box model and 
      - black box model
  - Check optimizer performance with regard to the expectations defined in work item [[Modelling objective]](#modelling-objective) 
  - Correct objective setup in work item [[Modelling objective]](#modelling-objective) if objective definition fails
  - Select best preliminary box model    

_until_ gray box models from work items [[Light gray box model]](#light-gray-box-model), [[Dark gray box model]](#dark-gray-box-models-if-no-unique-model-output) and [[Medium gray box model]](#medium-gray-box-models) are released  

_Delivery_: Second iteration operation result
***

#### Pool of theoretical submodels
  - Experiment with multiple variants of _f_ (_x_) 
  - Collect pool of theoretical submodel candidates <em><b>f</b></em> (_x_) = { _f_<sub>1</sub>, _f_<sub>2</sub>, ... , _f_<sub>n</sub> }  
  - Measure sensitivity of models with regard to common input
  - Define applicable common input ranges
  - Evaluate with common input of observed data
***

#### Select gray box model type
Chose
1. Light gray box &nbsp;&nbsp;&nbsp;&nbsp; : &nbsp; _if only fine-tuning of theoretical model_
2. Dark  gray box &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : &nbsp; _if theoretical model does not have unique output_
3. Medium  gray box : &nbsp; _otherwise_
***

#### Light gray box model
  - Add tuning parameter to input of models from pool of theoretical submodels <em><b>f</b></em> (_x_)
  - Measure sensitivity of models with regard to tuning input
  - Train model with observation data
  - Define limits of process input
  - Evaluate with process input of observed data
  - Estimate degree of blackness
***

#### Dark gray box model
  - Train model with observation data
  - Define limits of process input
  - Evaluate with process input of observed data
  - Estimate degree of blackness
***

#### Medium gray box model
  - Add tuning parameter to input of models from pool of theoretical submodels <em><b>f</b></em> (_x_)
  - Measure sensitivity of model with regard to process input
  - Train model with observation data
  - Define limits of process input
  - Evaluate with process input of observed data
  - Estimate degree of blackness
***

#### Final operation setup
  - Evaluate performance of black box and gray box models with multiple _f_(_x_) from theoretical submodel pool 
  - Select final box model    
  - Perform operation according to model objective [[obj]](#modelling-objective)  

_Delivery_: Final operation result and optimal model composition
***

<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>
