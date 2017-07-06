## activpal_utils package
All code is contained in the activpal_utils package.
The advantage of this is that it creates a separate namespace which prevents clashes with other function or variable names. 

There are two methods to call functions contained within activpal_utils:
```matlab
activpal_utils.func();
```
or
```matlab
import activpal_utils.func;
func();
```

For more information on packages in Matlab see [Matlab Packages](https://uk.mathworks.com/help/matlab/matlab_oop/scoping-classes-with-packages.html#brfynt_-2).


## Opening your first file
Use the following code to open your first activpal&trade; raw data file:
```matlab
import activpal_utils.load_datx

[fileName, fileDir] = uigetfile( ...
    {'*.datx; *.dat', 'activPAL Files (*.dat, *.datx)'}, ...
    'Select an activPAL data file' );

filePath = fullfile(fileDir, fileName);
Data = load_datx(filePath);
```

`import activpal_utils.load_datx` adds the function load_datx to your Matlab path.  
`uigetfile` will open a GUI interface to select a file to open.  
`filePath = fullfile(fileDir, fileName)` simply merges the result from `uigetfile` into a single path string.  
`Data = load_datx(filePath)` opens the chosen file and stores the contents in `Data`.  

|[Contents](https://github.com/R-Broadley/activpal_utils-matlab/wiki/Documentation) | [Next](https://github.com/R-Broadley/activpal_utils-matlab/wiki/load_datx) |
|:-------------|------------:|