# Prerequisite  
To use **qsm_hub** you need three QSM toolboxes which are freely available for the research community, namely MEDI toolbox, STI Suite and FANSI toolbox. You can download these toolboxes with the following links:
* [MEDI toolbox](http://pre.weill.cornell.edu/mri/pages/qsm.html) (version 25 June 2018)
* [STI Suite](https://people.eecs.berkeley.edu/%7Echunlei.liu/software.html) (version 3.0)
* [FANSI toolbox](https://gitlab.com/cmilovic/FANSI-toolbox) (commit d33759b9)

If you encounter any difficulty when downloading these toolboxes please let me know.  

# Installing qsm_hub  
Once you have all the toolboxes in place, then you have to specify the directory of each toolbox in [SpecifyToolboxesDirectory.m](https://github.com/kschan0214/qsm_hub/blob/master/SpecifyToolboxesDirectory.m), e.g.
```
MEDI_dir = '/path/to/MEDI/toolbox/';  
STISuite_dir = '/path/to/STISuite/toolbox/';   
FANSI_dir = '/path/to/FASI/toolbox/'; 
```  

Finally, you have to add the directory containing [qsm_hub.m](https://github.com/kschan0214/qsm_hub/blob/master/qsm_hub.m) to your MATLAB PATH

This can be done by:
'Set Path' -> 'Add Folder' -> /your/qsm_hub/directory/ -> 'Save'

or

with MATLAB's command: ``addpath('/your/qsm_hub/directory')``  

Now you can start the GUI by entering ``qsm_hub`` in the MATLAB's command window.

# Compatibility
qsm_hub is developed mainly in MATLAB R2016b in Linux. In general, all methods should compatible with earlier MATLAB versions. Most of the methods should also compatible with MATLAB R2017a or later, except the following functions/algorithms
* DICOM reader
* Laplacian Boundary Value (LBV) for background field removal
* Graphcut for phase unwrapping
