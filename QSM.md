####	I/O planel
--------------------------------------------------
- Input:  
	Directory contain local field map and (optional) magnitude mGRE NIfTI data and qsmhub header mat file
	(e.g. qsmhub_header.mat, optional)  
	The total field map data filename must contain the string 'totalfield' (e.g. 'squirrel_totalField.nii.gz')
	and the field map standard deviation data filename must contain the string 'fieldmapsd' (e.g.
	'squirrel_fieldMapSD.nii.gz')  
- Output:  
	Directory to store local field map and final brain mask (default: /input/dir/output)  
- Brain mask file:  
	NIfTI file that brain voxel > 0. QSM relies on brain mask thorough all processing steps. If the input
	directory also contains NIfTI file that contains string 'mask' in filename (e.g. 'mask.nii.gz'), it doesn't
	need to be specified and will be read automatically    
	
*Example  
A standard input directory contains the following files:  
- localField.nii.gz 	(3D local field map, in Hz)  
- magn.nii.gz			(4D real image used to cerate weighting map for some QSM algorithm, [x,y,slice,time],
						optional)  
- mask_final.nii.gz 	(3D mask image)  
- qsmhub_header.mat 	(.mat file)*  

####	QSM panel
--------------------------------------------------
- Method:
	1. [**TKD**](https://doi.org/10.1002/mrm.22334)  
		Thresholded k-space division

	2. [**Closed-form solution**](https://doi.org/10.1002/jmri.24365)  
		closed-form solution with L2-norm regularisation

	3. [**STI suite iLSQR**](https://doi.org/10.1016/j.neuroimage.2010.11.088)  
		STI suite v3.0 implementation of iterative LSQR approach

	4. [**iLSQR**](https://doi.org/10.1016/j.neuroimage.2010.11.088)

	5. [**FANSI**](https://doi.org/10.1002/mrm.27073)  
		Fast algorithm for nonlinear susceptibility inversion

	6. [**Star**](https://doi.org/10.1002/nbm.3383)  
		STI suite v3.0 Star-QSM (recommended)

	7. [**MEDI**](https://doi.org/10.1002/mrm.26946)  
		Morphology enabled dipole inversion (MEDI+0)   

*Output     
- squirrel_QSM.nii.gz 			(quantitative susceptibility map, in ppm)*  