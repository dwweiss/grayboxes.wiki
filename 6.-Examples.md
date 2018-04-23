### Content

- [Sine Curve](#sine-curve)
- [Pressure drop in pipes](#pressure-drop-in-pipes)

<!--
- [Boiling water](#boiling-water)
- [Correction of error of measurement instrument](#correction-of-error-of-measurement-instrument)
- [Temperature distribution in welding](#temperature-distribution-in-welding)
- [Delay of thermocouple](#delay-of-thermocouple)
-->

***
<!-- ==================================================================================== -->


## Sine Curve

### Problem

Considered is the compensation of both the 1) modelling error and 2) the random error artificially added to the known true output of the system under observation. A wrong theoretical model is employed for investigating the compensation properties of black, gray and white box models. The performance of several forms of the generic function [_&phi;_(_x_)](1.-Introduction#table-12--feature-table) is discussed. 


### True result

The true result is calculated from the known function <!-- ![](https://latex.codecogs.com/svg.latex?f_{tru}) --> _f_<sub>tru</sub>(_x_):

<div align="center">

![](https://latex.codecogs.com/svg.latex?f_{tru}(x)=\sin(2x)+x+1)

</div>

### Observed result

The observed result _Y_ is simulated by adding normally distributed noise out of the range [-_&delta;_, _&delta;_] to the true result. _Z_ is interpreted as the disturbance of the observation:

<div align="center">

![](https://latex.codecogs.com/svg.latex?F(X,Z)=f_{tru}(X)+\textrm{rnd}(-\delta,\delta))

![](https://latex.codecogs.com/svg.latex?Y(X)=F(X,Z)\hspace{5mm}X\in[-{\textstyle\frac{1}{2}}\pi,\pi])

</div>


### White box model 

The result of the theoretical model differs on purpose from the true result in order to simulate an error of a human modeler:

<div align="center">

![](https://latex.codecogs.com/svg.latex?f(x)=0+x+\textstyle{\frac{1}{2}}x^2)

</div>


### Light gray box model 

The tuning parameter set _x_<sub>tun</sub> = { _c_<sub>0</sub>, _c_<sub>1</sub>, _c_<sub>2</sub> } is introduced to derive the light gray box model. With a constant _x_<sub>tun</sub> reads the light box model as:

<div align="center">

![](https://latex.codecogs.com/svg.latex?\lambda(x)=c_0+c_1x+c_2x^2)

</div>


### Medium gray box model 

The medium gray box model is similar to the [light gray box](#light-gray-box-model) model:

<div align="center">

![](https://latex.codecogs.com/svg.latex?\mu(x)=c_0(x)+c_1(x)x+c_2(x)x^2)

</div>

The difference is that the dependency of the tuning parameter _x_<sub>tun</sub> from the process parameter _X_ is not predefined.   


### Dark gray box model 

The dark gray box model is employing the same function _f_(_x_) as the [white box](#white-box-model) model. The empirical model is estimating the absolute error between the white box model output and the observation. After that this difference is subtracted from the white box model output.

<div align="center">

![](https://latex.codecogs.com/svg.latex?\delta(x)=f(x)-\Delta\hspace{0mm}y(x,f(x)))

</div>


### Analysis

The trained model is tested for process parameters _x_ inside and outside the training interval (see [source code](/dwweiss/grayBoxes/blob/master/doc/fig/example_sine.py)). The test range of _x_ is:

<div align="center">

![](https://latex.codecogs.com/svg.latex?x\in[-\pi,{\textstyle\frac{3}{2}}\pi])

</div>

A neural network with a single hidden layer with two neurons served as the empirical model in the gray boxes and in the black box model.
[Fig. 2](#figure-2-results-for-all-models) shows the results for the (wrong) white box, the gray box and the black box models. The absolute error &Delta;_y_ is depicted in [Fig. 3](#figure-3-absolute-error-for-all-models). 

<br>
<div align="center">

![](https://github.com/dwweiss/grayBoxes/blob/master/doc/fig/example_sine_hidden2_results.png)

###### Figure 2: Results for all models
</div>

<br>
<div align="center">

![](https://github.com/dwweiss/grayBoxes/blob/master/doc/fig/example_sine_hidden2_absErr.png)

###### Figure 3: Absolute error for all models
</div>


### Conclusion

- All models perform poorly when extrapolating outside the training interval [_X_<sub>min</sub>, _X_<sub>max</sub>]
- The dark gray box model has the lowest absolute error, closely followed by the black box model
- The light gray box cannot compensate the feed of wrong knowledge about the observed process
- If a modelling error is suspected, the gray box model type is recommended

***

<div align="right"><a href="Home">Home</a></div>

<!-- ==================================================================================== -->



## Pressure drop in pipes

### Problem

The flow of an incompressible liquid trough a part of a pipework comprising straight pipes, a pipe reduction and a pipe expansion is considered. The reduction and the expansion cause a drop of the static pressure between inflow and outflow bound of the pipework, see [Fig. 2.1]()

    Pressure drop of the pipework combination:

        k1: straight pipe --> k1/2: square reduction --> k2: thin straight pipe -->
            --> k2/3: square expansion --> k3: straight pipe

            k1     k12   k2    k23     k3
        ------------+           +------------
                    |           |
             v1     +-----------+
        D1   --->        D2            D3
                    +-----------+
                    |           |
        ------------+           +------------

        v1: axial component of velocity at inlet [m/s]
        D1: inner pipe diameter at inlet [m]
        L1: length of inlet section [m]
        D2: inner pipe diameter of middle section [m]
        L2: length of middle section [m]
        D3: inner pipe diameter at outlet [m]
        L3: length of outlet section [m]
        nu: kinematic viscosity [m^2/s]
        rho: density [kg/m^3]
        eps_rough: inner pipe roughness [m]
        a, b, c, d: tuning parameters


### White box model

The pressure drop model is implemented as function [dp_inlet_reduce_middle_expand_outlet()](/dwweiss/coloredlids/blob/master/src/flow/pressureDropEmpirical.py#L436-L511).

<div align="center">

![](https://latex.codecogs.com/svg.latex?\Delta\hspace{0}p=f(v,\nu))

</div>

 is the flow speed at the pipework inlet and ![](https://latex.codecogs.com/svg.latex?\nu) the kinematic viscosity of the liquid.

### Light gray box model

The light gray box model is implemented in [Fit2DPressureDrop.py](/dwweiss/coloredlids/blob/master/src/flow/Fit2DPressureDrop.py). 


***

<div align="right"><a href="Home">Home</a></div>

<!-- ==================================================================================== -->

<!--

## Boiling water

- Placeholder

***

<div align="right"><a href="Home">Home</a></div>
-->
<!-- ==================================================================================== -->

<!--
## Correction of error of measurement instrument

In measurement instrument modelling, _x_ is depicted as the **conventional true** value of the measurand and _y_ as the **indication** of exactly the same measurand. The observed system _F_ is:

<div align="center">

_Y_ = _F_(_X_, _Z_)

</div>

with _X_ and _Y_ as input and output of the observation. _Z_ is the unknown disturbance of the observation. _X_ is seen as the best experimental result achievable with the current state of the art.   

- Placeholder

***

<div align="right"><a href="Home">Home</a></div>

<!-- ==================================================================================== -->
-->
<!--
## Temperature distribution in welding

- Placeholder

***

<div align="right"><a href="Home">Home</a></div>
-->
<!-- ==================================================================================== -->

<!--
## Delay of thermocouple

- Placeholder
-->

***

<div align="right"><a href="Home">Home</a></div>

<!-- ==================================================================================== -->