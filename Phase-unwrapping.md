####	I/O panel
--------------------------------------------------
- Input:  
	(Option 1) 	Directory contains all and only mGRE DICOM data, including both magnitude and phase
			images  
	(Option 2) 	Directory contains both magnitude and phase 4D-NIfTI data([x,y,slice,time]) and qsmhub
			header mat file (e.g. qsmhub_header.mat, optional), the magnitude data filename must
			contain the string 'magn' (e.g. 'magn.nii.gz') and the phase data filename must contain
			the string 'phase' (e.g. 'phase.nii.gz')  
  
- Output:  
	Directory to store all qsm_hub output (default: /input/dir/output/)  
  
- FSL brain extraction (optional):  
	Simple FSL's BET script, which can roughly extract a brain yet not too accurate.
	User is recommended to perform accurate brain extraction outside the qsm_hub app (e.g. using
	FSL's bet which allows fine tuning for more accurate result)  
  
- Brain mask file:  
	NIfTI file that brain voxel > 0.
	QSM relies on brain mask thorough all processing steps.
	If the input directory also contains NIfTI file that contains string 'mask' in filename (e.g.
	'mask.nii.gz'), it will be read automatically so you might skip this steps  

####	Total field recovery and phase unwrapping panel
--------------------------------------------------
- Method:
	1. [**Laplacian**](https://doi.org/10.1016/j.neuroimage.2010.11.088)  
		very reliable method for phase unwrapping yet the output values are not accurate
		
	2. [**Laplacian STI suite**](https://doi.org/10.1016/j.neuroimage.2010.11.088)  
		Laplacian unwrapping implementation from STI Suite v3.0  
		
	3. [**3D best path**](https://doi.org/10.1364/AO.46.006623)   
		very robust region growing method yet only works in the DCCN cluster 
		(recommended if you use this toolbox in the DCCN cluster)
		
	4. **Region growing**  
		MEDI toolbox implementation, might not work well with DICOM phase data  
  
	5. [**Graphcut**](https://doi.org/10.1109/TMI.2014.2361764)  
		graph-cut algorithm 
		(not optimised with this toolbox) 
		
- Bipolar readout eddy current correction:  
	enable to correct the phase inconsistence between odd and even echoes and gradient field
	contribution by eddy current effect due to bipolar readout  
	
- Exclude unreliable voxels, Threshold:  
	enable to exclude low SNR voxels that can create strong artefact in susceptibility map (you may
	check with 'squirrel_fieldmapSD.nii.gz' to adjust the threshold)    
	
*Output    
- squirrel_phase_EC.nii.gz 		(eddy current corrected phase, optional)  
- squirrel_magn_EC.nii.gz		(eddy current corrected magnitude, optional)  
- squirrel_totalField.nii.gz 	(unwrapped total (background+local) field, in Hz)  
- squirrel_fieldMapSD.nii.gz 	(normalised field map standaed deviation)*    
