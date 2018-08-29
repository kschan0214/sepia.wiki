# Why do we need to remove background field?

The phase we measured in GRE acquisition is affected by not only the brain tissue but also sources like B0 inhomogeneity and air sinus. In order to compute the susceptibility sources only contributed by the brain tissue, it is important to remove all the non-local field effect. Fortunately, the characteristic of the local field is different from that of the non-local field, it is possible to separate the two fields from the unwrapped total field. This standalone application is designed to solve the field separation problem.

**Caution**: It is crucial that the background field contribution is removed accurately in this stage. Otherwise, the remaining field due to background sources will be treated as part of the local field, degrading the quality of QSM result.

# Structure of the application

This application consists of two panels:
* I/O panel, and
* Background field removal panel.

The detailed description of each panel is given below:

## I/O panel
***



- Input:  
	Directory contains total field map, (optional) field map standard deviation map NIfTI data and qsmhub
	header mat file (e.g. qsmhub_header.mat, optional).
	The total field map data filename must contain the string 'totalfield' (e.g.
	'squirrel_totalField.nii.gz') and the field map standard deviation data filename must contain the
	string 'fieldmapsd' (e.g. 'squirrel_fieldMapSD.nii.gz').  
	
- Output:  
	Directory to store local field map and final brain mask (default: /input/dir/output)  
	
- Brain mask file:
	NIfTI file that brain voxel > 0. QSM relies on brain mask thorough all processing steps. If the input
	directory also contains NIfTI file that contains string 'mask' in filename (e.g. 'mask.nii.gz'), it
	doesn't need to be specified and will be read automatically  
	
*Example  
A standard input directory contains the following files:  
- totalField.nii.gz		(unwrapped total field map)  
- fieldMapSD.nii.gz		(normalised field map standard deviation, optional)  
- mask.nii.gz 			(3D mask image)  
- qsmhub_header.mat 	(.mat file)*  

####	Background field removal panel
--------------------------------------------------
- Method:
	1. [**LBV**](https://doi.org/10.1002/nbm.3064)  
		Laplacian boundary value approach to removal background field  

	2. [**PDF**](https://doi.org/10.1002/nbm.1670)  
		Projection onto dipole field  

	3. [**RESHARP**](https://doi.org/10.1002/mrm.24765)  
		Regularisation enabled SHARP  

	4. [**SHARP**](https://doi.org/10.1016/j.neuroimage.2010.10.070)  
		Sophisticated harmonic artefact reduction for phase data  

	5. [**VSHARP STI suite**](https://doi.org/10.1016/j.neuroimage.2010.11.088)   
		STI suite v3.0 variable-kernel SHARP 

	6. [**VSHARP**](https://doi.org/10.1016/j.neuroimage.2010.11.088)  

	7. [**iHARPERELLA**](https://doi.org/10.1002/nbm.3056)   
		(not optimised with this toolbox)  
		
- Refine local field by 4th order 3D polynomial fit
	enable to remove residual B1(+ & -) contribution in the local field
	
*Output  
- squirrel_localField.nii.gz 	(background-field-removed local (or tissue) field, in Hz)  
- squirrel_mask_final.nii.gz	(final brain mask, might be eroded depended on background field removal
								algorithms and 'exclude unrelaiable voxels' threshold value)*  