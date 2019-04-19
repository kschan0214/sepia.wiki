In this demonstration, I will try to show the differences between two major phase unwrapping methods: (1) region growing and (2) Laplacian-based for QSM - an important processing step to reveal the (true) phase of MRI gradient echo data.

# Data preparation
The _in vivo_ test data was downloaded from [Cornell MRI lab](http://pre.weill.cornell.edu/mri/pages/qsm.html) and converted to NIfTI format by [dicm2nii](https://github.com/xiangruili/dicm2nii).  
FSL's BET was used to extract the brain mask to improve the processing result.

# Processing
## Test 1: unwrapping the phase from 1st echo  
To begin with, let have a look of the phase image from the 1st echo GRE data

[[tutorial/phase_unwrap_method/wrap-phase_e-1.png]]  

Under a linear model assumption the phase of each voxel over time can be expressed by the following equation:  
``phase = angular frequency * time``  
However, this phase value is constrained in the interval of [-pi,pi) in the MRI phase data. Any value that is outside of this interval will be wrapped back to this interval (see red arrows). For QSM processing, it is important to unwrap the phase such that the true frequency shift inside the voxel can be computed using the above equation.

To unwrap the phase images, there are two main methods being used: (1) **region growing** and (2)**Laplacian operator**. In Sepia, you can use the following commands to access the methods:  
```
% region growing  
unwrappedPhase = UnwrapPhaseMacro(wrappedPhase,matrixSize,voxelSize,'method','rg','magn',magn,'mask',mask);  
% Laplacian  
unwrappedPhase = UnwrapPhaseMacro(wrappedPhase,matrixSize,voxelSize,'method','laplacian');
unwrappedPhase = UnwrapPhaseMacro(wrappedPhase,matrixSize,voxelSize,'method','laplacian_stisuite');  
```  

### Region growing   
[[tutorial/phase_unwrap_method/unwrap-phase_rg_e-1.png]]  
### Laplacian  
[[tutorial/phase_unwrap_method/unwrap-phase_laplacian_e-1.png]]  

Both methods can unwrap the 1st echo phase successfully, but they show different brightness under the same dynamic range (-2pi,2pi). **Where does this difference come from?**  

Let's compare the unwrapped phase with the original wrapped phase. In Matlab this can be done by:  
``phase_residual = angle(exp(1i*wrappedPhase) .* conj(exp(1i*unwrappedPhase)));``  

Here are the residual phase maps form  
### Region growing  
[[tutorial/phase_unwrap_method/phase-diff_rg_e-1.png]]  
The residual map shows 0s everywhere. This means that the unwrapped phase image is just an alternative version of the original wrapped phase map (which is unwrapped in this case).  

### Laplacian  
[[tutorial/phase_unwrap_method/phase-diff_laplacian_e-1.png]]  
This shows that the unwrapped phase from the Laplacian method is not an alternative phase map version. It is due to the fact that the Laplacian operator removes some of the harmonic field components from the original phase image (which is the slowly-varying field in this image). Since the harmonic field will be also be removed from later on processing steps in QSM processing, Laplacian unwrapping is still good method to unwrap the signal phase in this case (we didn't see any brain structure in the residual map except veins). 