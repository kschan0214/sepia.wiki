#### I/O panel
--------------------------------------------------
- Input:  
	(Option 1) 	Directory contains all and only mGRE DICOM data, including both magnitude and phase
			images  
	(Option 2) 	Directory contains both magnitude and phase 4D-NIfTI data([x,y,slice,time]) and qsmhub
			header mat file (e.g. qsmhub_header.mat, optional), the magnitude data filename must
			contain the string 'magn' (e.g. 'magn.nii.gz') and the phase data filename must contain
			the string 'phase' (e.g. 'phase.nii.gz')  

- Output:
	Directory to store all qsm_hub output (default: '/input/directory/output')  
  
- FSL brain extraction (optional):
	Simple FSL's BET script, which can roughly extract a brain yet not too accurate.
	User is recommended to perform accurate brain extraction outside the qsm_hub app (e.g. using
	FSL's bet which allows fine tuning for more accurate result)  
  
- Brain mask file:
	NIfTI file that brain voxel > 0.
	QSM relies on brain mask thorough all processing steps.
	If the input directory also contains NIfTI file that contains string 'mask' in filename (e.g.
	'mask.nii.gz'), it will be read automatically so you might skip this steps  

*Example
A standard input directory contains the following files:
- magn.nii.gz			(4D real image)  
- phase.nii.gz			(4D real image)  
- mask.nii.gz 			(3D mask image)  
- qsmhub_header.mat		(.mat file)*