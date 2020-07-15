### Content

This section describes the workflow for development of box models with theoretical submodels and application of operation on box models, see [Fig. 1](#figure-1-workflow).


- [Modelling objective](#modelling-objective)
- [Analysis of observation](#analysis-of-observation)
- [Black box model](#black-box-model)
- [Initial operation run](#initial-operation-run)
- [Initial white box model](#initial-white-box-model)
- [Intermediate operation run](#intermediate-operation-run)
- [Pool of theoretical submodels](#pool-of-theoretical-submodels)
- [Select box model type](#select-box-model-type)
- [Gray box models](#gray-box-models)
- [Final operation run](#final-operation-run)

***
<br>

<div align="center">

![](https://github.com/dwweiss/grayboxes/blob/master/doc/fig/workflow.png)
###### Figure 1: Workflow

</div>

***

#### Modelling objective
   - Differentiate into inverse problem, optimization, failure analysis
   - Define cost function for optimizations
***

#### Analysis of observation
   - Check data consistency
   - [Define dimensionless groups](https://github.com/dwweiss/grayboxes/blob/master/doc/modelling/buckingham_pi.pdf), see [dimensionless_quantities](https://en.wikipedia.org/wiki/List_of_dimensionless_quantities)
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

#### Initial operation run
_repeat_
  - Perform variations of forward/optimization/inverse operations
  - Check optimizer performance with regard to the expectations defined in work item [[Modelling objective]](#modelling-objective) 
  - Correct objective setup in work item [[Modelling objective]](#modelling-objective) if objective definition fails

_until_ initial white box model from work item [[Initial white box model]](#initial-white-box-model) is released

_Delivery_: Initial operation result
***

#### Initial white box model 
  - Make an easy basic theoretical submodel _f_<sub>0</sub> (_x_) 
  - Measure sensitivity of model with regard to common input
  - Define applicable common input ranges
  - Evaluate with common input of observed data
  - Assign this _f_<sub>0</sub> (_x_) to initial white box model
***

#### Intermediate operation run

_repeat_
  - Perform variations of forward/optimization/inverse operations on
      - initial white box model and 
      - black box model
  - Check optimizer performance with regard to the expectations defined in work item [[Modelling objective]](#modelling-objective) 
  - Correct objective setup in work item [[Modelling objective]](#modelling-objective) if operation fails
  - Select best preliminary box model    

_until_ initial gray box models from work item [[Gray box models]](#gray-box-models) are released  

_Delivery_: Intermediate operation result
***

#### Pool of theoretical submodels
_repeat_

  - Experiment with multiple variants of _f_ (_x_) 
  - Collect pool of theoretical submodel candidates <em><b>f</b></em> (_x_) = { _f_<sub>1</sub>, _f_<sub>2</sub>, ... , _f_<sub>n</sub> }  
  - Measure sensitivity of models with regard to common input
  - Define applicable common input ranges
  - Evaluate with common input of observed data

_until final time reached_

_Note:_ work item [[Pool of theoretical submodels]](#pool-of-theoretical-submodels) is ongoing as a parallel activity   
***

#### Select box model type
Chose
1. Light gray box &nbsp;&nbsp;&nbsp;&nbsp; : &nbsp; _if only fine-tuning of theoretical submodel_
2. Dark  gray box &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : &nbsp; _if theoretical submodel does not have unique output_
3. Medium  gray box : &nbsp; _otherwise_

_if not dark gray box_:
  - Add tuning parameter to input of models from pool of theoretical submodels <em><b>f</b></em> (_x_)
  - Measure sensitivity of models with regard to tuning input
***

#### Gray box models
_repeat_
  - Train model with observation data
  - Define limits of process input
  - Evaluate with process input of observed data
  - Estimate degree of blackness

_until final time reached_

_Note:_ work item [[Gray box models]](#gray-box-models) is ongoing as a parallel activity   
***

#### Final operation run
_repeat_
  - Perform operation according to model objective with actual gray box model variants from ongoing work item [[Gray box models]](#gray-box-models)

_until final time reached_
  - Select best box model    

_Delivery_: Final operation result and optimal model composition
***

<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>
