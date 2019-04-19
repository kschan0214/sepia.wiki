# Prerequisite  
To use **Sepia** you need three QSM toolboxes which are freely available for the research community, namely MEDI toolbox, STI Suite and FANSI toolbox. You can download these toolboxes with the following links:
* [MEDI toolbox](http://pre.weill.cornell.edu/mri/pages/qsm.html) (version 25 June 2018)
* [STI Suite](https://people.eecs.berkeley.edu/%7Echunlei.liu/software.html) (version 3.0)
* [FANSI toolbox](https://gitlab.com/cmilovic/FANSI-toolbox) (commit d33759b9)

If you encounter any difficulty when downloading these toolboxes please let me know.  

# Installing Sepia
Once you have all the toolboxes in place, then you have to specify the directory of each toolbox in [SpecifyToolboxesDirectory.m](https://github.com/kschan0214/sepia/blob/master/SpecifyToolboxesDirectory.m), e.g.
```
MEDI_dir = '/path/to/MEDI/toolbox/';  
STISuite_dir = '/path/to/STISuite/toolbox/';   
FANSI_dir = '/path/to/FASI/toolbox/'; 
```  
**Please do not modify the original structure of these toolboxes, Sepia searches the path of the related functions based on the original folder structure.**   

Finally, you have to add the directory containing [sepia.m](https://github.com/kschan0214/sepia/blob/master/sepia.m) to your MATLAB PATH

This can be done by:
'Set Path' -> 'Add Folder' -> /your/sepia/directory/ -> 'Save'  
(**Caution**: To ensure only the selected algorithm is used for the QSM processing, please do not manually add any subfolder(s) of Sepia or any other QSM toolboxes to the Matlab PATH, the `sepia_addpath` function will do the job for you:).)  

or

with MATLAB's command: ``addpath('/your/sepia/directory')``  

Now you can start the GUI by entering ``sepia`` in the MATLAB's command window.

# Compatibility
Sepia is developed mainly in MATLAB R2016b in Linux. In general, all methods should compatible with earlier MATLAB versions. Most of the methods should also compatible with MATLAB R2017a or later, and other OS, except the following functions/algorithms
* DICOM reader
* Laplacian Boundary Value (LBV) for background field removal
* Graphcut for phase unwrapping