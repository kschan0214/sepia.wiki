In this tutorial, I will demonstrate the differences between two major methods: (1) region growing and (2) Laplacian-based for phase unwrapping in QSM - an important processing step to reveal the true phase of MRI gradient echo data.

# Data preparation
The _in vivo_ test data was downloaded from [Cornell MRI lab](http://pre.weill.cornell.edu/mri/pages/qsm.html) and converted to NIfTI format by [dicm2nii](https://github.com/xiangruili/dicm2nii).  
FSL's BET was used to extract the brain mask to improve the processing result.

# Processing
To begin with, let have a look of the phase image from the 1st echo GRE data
