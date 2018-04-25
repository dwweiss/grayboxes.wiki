### Content

  - [Operations](#operations)
  - [Models](#models)
  - [Summary of operations](#summary-of-operations)
  - [Examples](#examples)
***
This section gives an overview of operations on models. It is structured into differentiation of the operations 
   ([_Forward_](https://github.com/dwweiss/grayBoxes/tree/master/src/Forward.py),
[_Sensitivity_](https://github.com/dwweiss/grayBoxes/tree/master/src/Sensitivity.py),
    [_Minimum_](https://github.com/dwweiss/grayBoxes/tree/master/src/Minimum.py),
    [_Maximum_](https://github.com/dwweiss/grayBoxes/tree/master/src/Maximum.py),
    [_Inverse_](https://github.com/dwweiss/grayBoxes/tree/master/src/Inverse.py)),
the options for model assignment and a summary of the operation options.

### Operations

The library _grayBoxes_ provides five top-level operations:

1. [_Forward_](https://github.com/dwweiss/grayBoxes/tree/master/src/Forward.py)
2. [_Sensitivity_](https://github.com/dwweiss/grayBoxes/tree/master/src/Sensitivity.py)
3. [_Minimum_](https://github.com/dwweiss/grayBoxes/tree/master/src/Minimum.py)
4. [_Maximum_](https://github.com/dwweiss/grayBoxes/tree/master/src/Maximum.py)
5. [_Inverse_](https://github.com/dwweiss/grayBoxes/tree/master/src/Inverse.py)

All operations have a similar syntax and can be written as one-liners, e.g.: 

    x, y = Inverse(color='white', f=lambda x:(x[0]+x[1]))(x=[(2, 3)], y=[1])
        
The following terminology is used in the following:
        
- **OPERATION** is a top level operation out of { _Forward, Sensitivity, Minimum, Maximum, Inverse_ }
- **MODEL** is an instance of a child class of [_Model_](https://github.com/dwweiss/grayBoxes/tree/master/src/Model.py), e.g. class [_Black_](https://github.com/dwweiss/grayBoxes/tree/master/src/Black.py)
- **COLOR** is a string indicating the model color, e.g. 'darkGray'
- **F** a method **f**(_self, x_) or an external function **f**(_x_)  
- **X** and **Y** are input and target for model training
- **x** is input to prediction/sensitivity, or start points for optimization/inverse forward
- **y** is returned prediction result or final optimum, or it is target in inverse forward 
- **OPT** is a dictionary with training options, see classes
   [_Black_](https://github.com/dwweiss/grayBoxes/tree/master/src/Black.py) and [_LightGray_](https://github.com/dwweiss/grayBoxes/tree/master/src/LightGray.py)
        
The class inheritance on operation level is shown in [Fig. 1](#figure-1--class-inheritance-on-operation-level).  The input and output of the operations are summarized in [Tab. 1](#table-1-input-and-output-of-operation-classes).

               Base
                 ^ 
                 |                                            
              Forward   <==aggregation==  White, LightGray,                               
              ^     ^                     MediumGray, DarkGray, Black
              |     |                                                    
     Sensitivity   Minimum            
                   ^     ^          
                   |     |
              Maximum   Inverse
    
###### Figure 1:  Class inheritance on operation level 
<br>

|Operation <br> class|Returned _x_|Returned _y_|Argument _x_| Argu- <br> ment _y_|_ranges_, _shape_, _n_|           
|:--|:--|:--|:--|:--|:--:|
| | 1D / 2D array| 1D / 2D array| 2D array| 1D array|list of pairs, string, list| 
|              | | | | | |
|_Forward_     | copy of para-<br>meter _x_ (2D)| predicted <br>_y_(_x_) (2D) | multiple <br> input points | - | &#x2714; &nbsp;&nbsp;&nbsp;   &#x2714; &nbsp;&nbsp;&nbsp;  &#x2714;| 
|_Sensitivity_ | reference <br> point _x_<sub>ref</sub> (1D)| gradient <br>_dy(x)_/_dx_ (2D)| multiple <br>input points| - | &#x2714;&nbsp;&nbsp;&nbsp;   &#x2714; &nbsp;&nbsp;&nbsp;  &#x2714;| 
|_Minimum_     |_x_<sub>min</sub> at <br>optimum (1D)|optimal <br>_y_<sub>min</sub> (1D)| multiple <br>start points | - | &#x2714;&nbsp;&nbsp;&nbsp;   &#x2714; &nbsp;&nbsp;&nbsp;  &#x2714; | 
|_Maximum_     |_x_<sub>max</sub> at <br>optimum (1D)|optimal <br>_y_<sub>max</sub> (1D)| multiple <br>start points | - | &#x2714;&nbsp;&nbsp;&nbsp;   &#x2714; &nbsp;&nbsp;&nbsp;  &#x2714; | 
|_Inverse_     |_x_<sub>inv</sub> at <br>optimum (1D)|optimal <br>_y_<sub>inv</sub> (1D)| multiple <br>start points | target <br> _y_<sub>inv</sub>| &#x2714;&nbsp;&nbsp;&nbsp;   &#x2714; &nbsp;&nbsp;&nbsp;  &#x2714; |

###### Table 1: Input and output of operation classes
<br>

The above mentioned operations operate on instances of children of the [_Model_](https://github.com/dwweiss/grayBoxes/tree/master/src/Model.py) class. These models provide model training, evaluation and prediction for multiple data points. There are two options for model definition:

1. Assigning an instance of a class derived from [_Model_](https://github.com/dwweiss/grayBoxes/tree/master/src/Model.py) (e.g. _DarkGray_) to the constructor of an operation class (e.g. [_Forward_](https://github.com/dwweiss/grayBoxes/tree/master/src/Forward.py)). The construction the model class requires the reference to a method _f_(_self, x_) with _self_-attribute,  or to an external function _f_(_x_).

       def f(x): return (x[0] + x[1])
       model = DarkGray(f=f)
       operation = Forward(model=model)
       x, y = operation(x=[[2, 3], [3, 4], [5, 6]])

2. Assigning a model color (e.g. 'darkGray'), and a method _f_(_self, x_) or function _f_(_x_). 

       def f(x): return (x[0] + x[1])
       operation = Forward(color='darkGray', f=f)
       x, y = operation(x=[[2, 3], [3, 4], [5, 6]])

[Fig. 2](#figure-2-arguments-of-the-operation-classes) shows the arguments of these two options. The assigment of the optional _trainer_ argument is indicated by the dashed line. This argument can overwrite the _train_() function if an alternative training should be employed.
        
                       OPERATION
                           |
                 --------------------- 
                |                     :
           ----------                 :
          |          |                :
          |       --------            :
          |      |        |           :    
        MODEL  COLOR + FUNCTION  TRAINER (optional)

##### Figure 2: Arguments of the operation classes
<br>

[_Operation_](https://github.com/dwweiss/grayBoxes/tree/master/src/Operation.py) is a convenience class proving a unified access to all operations ([_Forward_](https://github.com/dwweiss/grayBoxes/tree/master/src/Forward.py), [_Sensitivity_](https://github.com/dwweiss/grayBoxes/tree/master/src/Sensitivity.py), [_Minimum_](https://github.com/dwweiss/grayBoxes/tree/master/src/Minimum.py), [_Maximum_](https://github.com/dwweiss/grayBoxes/tree/master/src/Maximum.py), [_Inverse_](https://github.com/dwweiss/grayBoxes/tree/master/src/Inverse.py)), see [Fig. 3](#figure-3-convenience-class-operation). All operations return a 2-tuple of arrays of float (_x_, _y_) according to the third column of [Tab. 1]()

              Base
                ^
                |
           ===========
          | Operation | <==aggregation== Forward, Sensitivity,  
           ===========                   Minimum, Maximum, Inverse
           
##### Figure 3: Convenience class _Operation_

<div align="right"><a href="Home">Home</a></div> 


### Models

- The classes [_White_](https://github.com/dwweiss/grayBoxes/tree/master/src/White.py), [_LightGray_](https://github.com/dwweiss/grayBoxes/tree/master/src/LightGray.py), [_MediumGray_](https://github.com/dwweiss/grayBoxes/tree/master/src/MediumGray.py), [_DarkGray_](https://github.com/dwweiss/grayBoxes/tree/master/src/DarkGray.py) and [_Black_](https://github.com/dwweiss/grayBoxes/tree/master/src/Black.py) are children of class [_Model_](https://github.com/dwweiss/grayBoxes/tree/master/src/Model.py), see  [Fig. 4](#figure-4-inheritance-of-model-classes). Class _Black_ is an aggregate of the classes  _MediumGray_ and _DarkGray_.  Class [_Neural_](https://github.com/dwweiss/grayBoxes/tree/master/src/Neural.py) is an aggregate of class _Black_, see [Tab. 2](#table-2-features-of-model-classes)

                Base
                  ^
                  |
                Model
                  ^
                  |
        --------------------------------------------
        ^         ^         ^          ^           ^ 
        |         |         |          |           |
      -----   ---------     |          |         -----
      White   LightGray     |          |         Black   <==aggregation== Neural
      -----   ---------     |          |         -----
                            |       --------
                            |       DarkGray   <==aggregation== Black
                            |       --------
                        ----------
                        MediumGray   <==aggregation== Black
                        ----------
                      
#### Figure 4: Inheritance of _Model_ classes
<br>

|Model <br> class| Model color <br>| Needs theoretical <br> model | Needs training <br> data| Aggregation <br> of classes|           
|:-----------|:------------|:-----------------:|:--------:|:---------| 
|_White_     | 'white'     | &#x2714;          |          |          | 
|_LightGray_ | 'lightGray' | &#x2714;          | &#x2714; |          |
|_MediumGray_| 'mediumGray' <br>'medium-local1' <br> 'medium-global1' <br> 'medium-global2' | &#x2714; | &#x2714; | _Black_  |
|_DarkGray_  | 'darkGray'  | &#x2714;          | &#x2714; | _Black_  |
|_Black_     | 'black'     |                   | &#x2714; | _Neural_ |

###### Table 2: Features of model classes
<br>

- Class _Model_ provides the methods _train_(_X_, _Y_), _predict_(_x_), 
  _error_(_X_, _Y_) and employs the theoretical model _f_. &nbsp;&nbsp; _X_, _Y_ and _x_ are 2D arrays. 
  
- Class _Model_ can set a method or function _f_. It computes a single data point from the theoretical model _y=f(x)_.  &nbsp;&nbsp;_x_ and _y_ are 1D arrays.
   
- Classes [_Base_](https://github.com/dwweiss/grayBoxes/tree/master/src/Base.py), [_Loop_](https://github.com/dwweiss/grayBoxes/tree/master/src/Loop.py) and [_Move_](https://github.com/dwweiss/grayBoxes/tree/master/src/Move.py) provide service for implementation of the theoretical model _f_. They can be used for creation of complex object structures which can coexist in space, time or abstract contexts. _f_ can be non-linear, transient and/or distributed, see [model distribution](A.-Model-distribution).

               Base
                ^
                |
               Loop
                ^
                |
               Move   <==aggregation== xyz
              
#### Figure 5: Implementation of theoretical model y=f(x) for single data point
<br>

- Instead of passing _x_-arrays to an operation, the operation input can be generated by passing _ranges_, _shape_ and _n_-attributes to the operation, e.g.:
  
      def f(x): 
          return (x[0] + x[1])

      x, y = Inverse(color='white', f=f)(ranges=[(0,1),(2,5)], n=[2,3])
      x, y = Forward(color='white', f=f)(ranges=[(0,1),(2,5)], rand=8)

- Training data are passed via the attributes _X_ and _Y_. Alternatively, a 2-tuple _XY_ = (_X_, _Y_) can be passed, e.g.:

      def f(x): 
          return (x[0] + x[1])
      X = [[2, 3], [3, 4], [5, 6]]
      Y = [[2], [3], [6]]
      x = [[2.1, 3.2]]  
          
                   model       theoretical  training  prediction
                color|                  |    |    |    |
                     v                  v    v    v    v
      x, y = Forward(color='lightGray', f=f)(X=X, Y=Y, x=x)
      x, y = Forward(color='lightGray', f=f)(XY=(X,Y), x=x)

<div align="right"><a href="Home">Home</a></div> 

     
### Summary of operations
 
Create operation, assign instance of _Model_ or function _f_(_x_) with model color:

    op = OPERATION(model=MODEL) or
    op = OPERATION(color=COLOR, f=F)
  ***
 Model training (excluding instances of class _White_)
  
    kwargs = {'key0': val0, 'key1': val1, ..}
    norm = op(X=X, Y=Y, **kwargs) or 
    norm = op(XY=(X,Y), **kwargs) 
 ***     
  Operation (prediction or optimization) on created model:
  
    x, y = op(x=x, y=y)
 ***       
 Compact form of creation, training and operation (excluding class _White_)
  
    x, y = OPERATION(model=MODEL, f=F, X=X, Y=Y, x=x, y=y, **kwargs)
    x, y = OPERATION(color=COLOR,      X=X, Y=Y, x=x, y=y, **kwargs)
 ***
 Compact form of creation and operation (only class _White_)

    x, y = OPERATION(model=MODEL, f=F, x=x, y=y, **kwargs)
    x, y = OPERATION(color=COLOR,      x=x, y=y, **kwargs)

<div align="right"><a href="Home">Home</a></div> 
      
### Examples
   
    def f(x): 
        y0 = x[0] + x[1]
        return [y0]

    model=LightGray(f=f)

    X = [[x00, x01], [x10, x11], ..]    # training input
    Y = [[y0], [y1], ..]                # training target
    xStart = [[0,1, [2,3]]              # two start points 
    yInv = [0.5]                        # target of inverse forward

    x, y = Forward(model=model)(     X=X, Y=Y, x=x)
    x, y = Forward(model=model)(               x=x)
    x, y = Forward(f=f, color=color)(X=X, Y=Y, x=x)
    x, y = Forward(f=f, color=color)(          x=x)
        
    x, y = Minimum(model=model)(     X=X, Y=Y, x=xStart)
    x, y = Minimum(model=model)(               x=xStart)
    x, y = Minimum(f=f, color=color)(X=X, Y=Y, x=xStart)
    x, y = Minimum(f=f, color=color)(          x=xStart)
        
    x, y = Inverse(model=model)(     X=X, Y=Y, x=xStart, y=yInv)
    x, y = Inverse(model=model)(               x=xStart, y=yInv)
    x, y = Inverse(f=f, color=color)(X=X, Y=Y, x=xStart, y=yInv)
    x, y = Inverse(f=f, color=color)(          x=xStart, y=yInv)
        
    x, y = Sensitivity(model=model)(     X=X, Y=Y, ranges=[(0,1), (2,3)], grid=5) 
    x, y = Sensitivity(model=model)(               ranges=[(0,1), (2,3)], grid=5)
    x, y = Sensitivity(f=f, color=color)(X=X, Y=Y, ranges=[(0,1), (2,3)], grid=5)
    x, y = Sensitivity(f=f, color=color)(          ranges=[(0,1), (2,3)], grid=5)
    
<div align="right"><a href="Home">Home</a></div> 




<!-- -------------------------

### 2 Properties and matter

#### 2.1 Class Parameter

Defines a parameter with:
- actual value,
- reference value,
- absolute/relative flag,
- unit,
- range (operational and certified values),
- identifiers (raw string and and latex version),
- accuracy (absolute, relative to reading '%', rel. to full scale '%FS'),
- repeatability,
- sampling rate,
- rate-of-change (d(Parameter)/dt)

#### 2.2 Class Property

Adds temperature and pressure Parameter to a Parameter and provides call of
Property value as function of temperature, pressure etc.

    class Property(Parameter):
        def __init__(self, identifier='Property', ... )
            super().__init__(identifier=identifier, ... )
            self.T = Parameter(identifier='T', unit='K', absolute=True)
            self.p = Parameter(identifier='p', unit='Pa', absolute=True)


#### 2.3 Class Matter 

    Metal, NonMetal, Liquid, Gas and Mixture:
    -----------------------------------------------------------------------
    
                               Parameter
                                   ^
                                   |
                                Property  <==aggregation=== Parameter
                                   ^
                                   |
                              GenericMatter
                               ^         ^
                               |         |
                             Solid     Fluid
                             ^   ^     ^   ^
                             |   |     |   |
      -----------------------    |     |   |
     |                -----------      |    -------------------------
     |              |                  |                |            |         
    Metal          NonMetal           Liquid           Gas          Mixture
     ^              ^                  ^                ^            ^
     |- Copper      |- R4_230NA        |- Water         |-Air        |
     |- AISI304     :                  |- Diesel        :            :
     :              :                  :                :            :
       

    Convenience class:
    --------------------------------------------------------------------------

              Base
                ^
                |
             ======
             Matter  <==aggregation== [Air, Copper, Diesel, ..., Water]
             ======                    (all children of: Metal, NonMetal, 
                                        Liquid, Gas and Mixture) 

###### Figure 3 : Class dependency

<div align="right"><a href="Home">Home</a></div>

--> 
