**qsm_hub** requires a specific MAT-file (.mat) that stores some header information of the input 
data. The header file contains the following variables (case-sensitive):
````
	'B0'			: magnetic field strength, in Tesla (e.g. B0=3; % 3T)
	'B0_dir'		: main magnetic field direction, [x,y,z] (e.g. B0_dir=[0,0,1];)
	'CF'			: imaging frequency, in Hz (e.g. CF=3*42.58*1e6; %water 1H at 3T)
	'TE' 			: echo times, in s (e.g. TE=[te1,te2,te3,te4,te5];)
	'delta_TE'		: echo spacing, in s (e.g. delta_TE=TE(2)-TE(1);)
	'matrixSize'	: image matrix size (e.g. matrixSize=size(img);)
	'voxelSize'		: spatial resolution of the data (e.g. voxelSize=[2,2,2]; % 2 mm isotropic)
````  
If your input is DICOM images, this file will be generated automatically with **qsm_hub**. If your 
input is NIfTI images, you can use the utility function provided called 'Get qsm_hub header' in the 
'Utility' tab of the GUI to generate this header file. Once this file is generated, make sure its 
name contains the string 'header' (e.g. 'qsmhub_header.mat') and put it in the same directory of 
your **qsm_hub** input data. 

**Tip**:
If you use MRIConvert to convert DICOM images to NIfTI format, a text file will also be generated 
alongside with the NIfTI data. This text file contains some basic header information including the 
echo times. When you use the 'Get qsm_hub header' utility function, you can load this text file as 
the 'TE file' so that the correct echo time information can be extracted and stored in the MAT-file 
header.  

(20180613 update) You can now also select multiple json files to extract the echo time information.  