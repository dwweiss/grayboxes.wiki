<div align="right">
<img src="https://github.com/dwweiss/grayboxes/blob/master/doc/fig/Mehrspaenner_quer.jpg" alt="Mehrspaenner">

<small>By <a href="//commons.wikimedia.org/w/index.php?title=User:Xocolatl&amp;action=edit&amp;redlink=1" class="new" title="User:Xocolatl (page does not exist)">Xocolatl</a> - <span class="int-own-work" lang="en">Own work</span>, <a href="https://creativecommons.org/licenses/by-sa/3.0" title="Creative Commons Attribution-Share Alike 3.0">CC BY-SA 3.0</a>, <a href="https://commons.wikimedia.org/w/index.php?curid=31476507">Link</a></small></div>

### Content

1. [Parallelization options](#1-parallelization-options)
2. [Method Model.predict()](#2-method-modelpredict)
3. [External function f(x)](#3-external-function-fx)

***

### 1. Parallelization options

Parallelization is supported in the following ways:

- Execution of _Model.predict_() on multiple cores when
    - performing multiple forward simulation
    - cross-wise scanning in sensitivity analysis 
    - calculating mean square sum in light gray box training
    - computing set of results for local training of medium gray box
    - computing difference between target and prediction with the theoretical model in dark gray box training

<!--
- Parallelization of external functions assigned to _Model.f(x)_
-->
- Parallelization of training of neural networks via _Model.train_()  [in progress]

***

<div align="right"><a href="Home">Home</a></div>


### 2. Method Model.predict()

MPI (message passing interface) is employed for execution of _f(x)_ on multiple cores, see [Fig. 2.1](#figure-21-parallelization-of-method-modelpredict) and the implementation in [parallel.py](https://github.com/dwweiss/grayboxes/blob/master/tests/test_parallel.py#L92).

    import mpi4py.MPI
    comm = MPI.COMM_WORLD
    rank = comm.Get_rank()
    nProc = comm.Get_size()

    # splits single 2D input array and distributes input to multiple cores
    if rank == 0:
        xAll = xSplit(x, nProc)
    else:
        xAll = None
    xProc = comm.scatter(xAll, 0)

    # excutes method f(x) on multiple cores 
    yProc = []
    for xPoint in xProc:
        yPoint = self.f(xPoint, **kwargs) if xPoint[0] != np.inf else [np.inf]
        yProc.append(yPoint)

    # collect output from multiple cores and merge to single 2D output array
    yAll = comm.gather(yProc, 0)
    y = yMerge(yAll)
 
###### Figure 2.1 Parallelization of method Model.predict()

<br>
<br>

Models implemented with _grayboxes_ are typically called via _mpiexec_ if parallel execution is required, see [Fig. 2.2](#figure-22--example-of-parallel-model-execution-on-12-cores).

    mpiexec -n 12 python3 parallel.py

###### Figure 2.2 : Example of parallel model execution on 12 cores  

<br>
<br>

The number of cores passed to _mpiexec_ should not exceed the number of physical cores as returned by  _psutils_.cpu_count(logical=False). Using the number of logical cores as returned by 
_mpi4py.MPI_.COMM_WORLD.Get_size_() or by _psutils_.cpu_count() is causing overhead without reducing the wall clock time. 

[Fig. 2.3](#figure-23--wall-clock-time-vs-process-number-2-for-loops) shows exemplary the wall clock time versus the number of processes for executing the snippet below 500 times on two Intel Xeon 5690 (3.5 GHz, 192 GByte RAM) with 12 physical cores and 24 logical cores, see full code [parallel.py](https://github.com/dwweiss/grayboxes/blob/master/grayboxes/parallel.py#L409). While the wall clock time decreases for a number of processes up to 12, the wall clock time remains almost constant for numbers between 13 and 24 due to the relatively small size of the passed messages of 8 kbytes.     

    def f(x, **kwargs):
        for i in range(10*1000):
            sum = 0
            for i in range(1000):
              sum += 0.001  
        return [sum * 2, sum**2]

![Wall clock times vs processes](https://github.com/dwweiss/grayboxes/blob/master/doc/fig/wall_clock_vs_proc_twoForLoops.png)

###### Figure 2.3 : Wall clock time vs process number (2 for-loops)

<br>

For comparison with an application with more message passing, in [Fig. 2.4](#figure-24--wall-clock-time-vs-process-number-incompressible-channel-flow) the wall clock time versus processes is presented for test case 
<a href="https://fenicsproject.org/pub/tutorial/html/._ftut1009.html#___sec75">ft07_navier_stokes_channel.py</a>
from the [FEniCS](https://github.com/dwweiss/grayboxes/wiki/References#fen03) tutorial.
The space step size is reduced to <em>1/nx = 1/100</em>  and the number of time steps to <em> num_steps = 50</em>. The increase in data transfer when employing more processes indicates an optimum of 8 to 10 processes even if the number of available physical cores is greater. Employing logical cores above the number of physical cores reduces the performance significantly. The wall clock time with 24 processes is longer than with 2 processes.

![Wall clock times vs processes](https://github.com/dwweiss/grayboxes/blob/master/doc/fig/wall_clock_vs_proc_ft07_navier_stokes_channel.py_x100_nt50.png)

###### Figure 2.4 : Wall clock time vs process number (incompressible channel flow)

***

<div align="right"><a href="Home">Home</a></div>


### 3. External function f(x)

Parallelization when executing external codes can be done with _subprocess_.check_output(). In [Fig. 3.1](#figure-31-call-of-external-function) _master.py_ calls _worker.py_ in a subprocess.

<br>

> worker.py
   
    x = np.loads(sys.stdin.buffer.read())
    nPoint, nInp = x.shape

    y = x * 1.1 + 2  # example function

    sys.stdout.buffer.write(pickle.dumps(y))
    
<br>
    
> master.py
    
    x = np.arange(6).reshape(2, 3)  # example input

    y = pickle.loads(subprocess.check_output(
        [sys.executable, 'worker.py'], input=pickle.dumps(x)))

    print('input x:', x, '\n', 'output y:', y)

###### Figure 3.1 Call of external function

***

<div align="right"><a href="Home">Home</a></div>

<!--
### 4. Training of Empirical Model

<div align="right"><a href="Home">Home</a></div>
-->