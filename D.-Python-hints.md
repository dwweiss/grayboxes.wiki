### Content

This section presents few hints for model implementation.

- [Replace a method](#replace-class-method) of a class instance
- Numpy arrays: [Merge](#merge-rows) rows, [Merge](#merge-columns) columns, [Split](#split-columns) columns
- Call [external code](#call-external-code)
- [Execute script](#execution-of-scripts-in-windows-file-manager) in Windows file manager
<!-- - [Plotting](#plotting) -->


***

### Replace class method

Assignment of a new method to a class instance with access to _self_.* members. Note that the change is only active in instance _foo_ of class _Test_. Other instances of class _Test_ will not be affected.

    class Test(object):
        def __init__(self, x=0):
            self.x = x
        def execute(self):
            print("ORIGINAL execute(), y=x,   y:", self.x)

    # defines external function execute() 
    def execute(self):
        print("REPLACED execute(), y=2*x, y:", 2 * self.x) 
.

    # creates instance 'foo' of class 'Test'
    foo = Test(x=4)
    foo.execute()                            # calls ORIGINAL method

    # assigns externally defined execute() to instance 'foo' of class 'Test'
    foo.execute = execute.__get__(foo, Test)
    foo.execute()                            # calls REPLACED method  
 
    Output:
    -------
        ORIGINAL execute(), y=x,   y: 4
        REPLACED execute(), y=2*x, y: 8

***

### Numpy arrays

#### Merge rows 
    x = np.array([[1, 2],  y = np.array([[5, 6]])  z = np.r_[x, y] ==> [[1, 2], 
                  [3, 4]])                                              [3, 4],
                                                                        [5, 6]]
#### Merge columns 
    x = np.array([[1, 2],  y = np.array([[11, 22, 33],  z = np.c_[x, y] ==> [[1,2, 11,22,33],
                  [3, 4]])               [44, 55, 66]])                      [3,4, 44,55,66]]
    
#### Split columns
    # '1' column and '5' columns exclusive the first one 
    x0, x1 = np.hsplit(z, [1, 4]),  x0 = [[1],  x1 = [[2, 11,22,33],
                                          [3]]        [4, 44,55,66]]
    # '3' columns, and '5' columns exclusive the first three ones 
    x0, x1 = np.hsplit(z, [3, 5]),  x0 = [[1,2,11],  x1 = [[22,33],
                                          [3,4,44]]        [55,66]]

***

### Call external code

#### Call subprocess with *subprocess.check_output()*

    This script contains both master and worker process code
    ---------------------------------------------------------------------------

    import numpy as np
    import os
    import pickle
    import subprocess
    import sys

    if __name__ == '__main__':
        function = os.path.basename(__file__)

        if 'worker' in sys.argv:
            x2D = pickle.loads(sys.stdin.buffer.read())

            y2D = []
            for x in x2D:
                y = x[0] + x[1] * x[2]
                y2D.append(y)

            sys.stdout.buffer.write(pickle.dumps(np.array(y2D)))
        else:
            x = np.arange(30).reshape(10, 3)

            y = pickle.loads(subprocess.check_output(
                  [sys.executable, function, 'worker'], input=pickle.dumps(x)))

            print('x:', x, '\ny:', y)

The script shown above contains both the functionality of the master and of the follower process. In the _else_-branch,
the master creates an array _X2D_, dumps _X2D_ to string _s_, gets its own filename _function_ from the operating system, calls the follower with input _s_ and program argument _'follower'_, and reads the output _Y2D_ of the follower from _sys.stdout_ : 

    X2D = np.arange(30).reshape(10, 3)
    s = pickle.dumps(X2D)
    function = os.path.basename(__file__)
    result = subprocess.check_output([sys.executable, function, 'follower'], input=s)
    Y2D = pickle.loads(result) 

In the inner _if_-branch of the script, the follower reads its input as string _s_ from _sys.stdin_. String _s_ is converted to array _x2D_, the output _y2D_ is computed, _y2D_ is dumped to a string _s_, and string _s_ is written to _sys.stdout_ :

    s = sys.stdin.buffer.read()
    x2D = pickle.loads(s)
    y2D = np.array([x[0] + x[1] * x[2] for x in x2D])
    s = pickle.dumps(y2D)
    sys.stdout.buffer.write(s)

***

### Execution of scripts in Windows file manager

1. Install Python 3.0 or newer
2. Find location of "python.exe" employing windows command _where_:

       > where /R c:\ python*.exe

3. In file manager: [Properties] -> [Change] -> [Browse] to: 'python*.exe'
4. Now this python script starts with double-click in file manager

***
<!--
### Plotting

##### Line color

Line colors can be chosen out of different color lists. The default color cycle is T10 from the categorical palette:
 
    {'tab:blue', 'tab:orange', 'tab:green', 'tab:red', 'tab:purple', 
     'tab:brown', 'tab:pink', 'tab:gray', 'tab:olive', 'tab:cyan'}

Example:

    plt.plot(x, y, c='tab:gray')
-->