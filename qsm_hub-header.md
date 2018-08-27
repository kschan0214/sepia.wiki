To obtain a frequency shifted map or magnetic susceptibility map with meaning values, it is important to inform the corresponding algorithm(s) with header information including the main magnetic field strength (B0) of the scanner, the main magnetic field direction with respect to the field of view (FOV) and the echo times (TEs) used in the acquisition. Unfortunately, such information may not be (directly) stored in the NIfTI header after the DICOM conversion. As a result, if you are using NIfTI files with **qsm_hub**, you have to also supply a special header file alongside with your multi-echo GRE data.

**qsm_hub** requires a specific MAT-file (.mat) that stores some header information of the input data. The following example shows the variables (case-sensitive) must be stored in the header file:
````
	B0 = 3;			% magnetic field strength, in Tesla
	B0_dir = [0;0;1];	% main magnetic field direction, [x,y,z]
	CF = 3*42.58*1e6;	% imaging frequency, in Hz 
	TE = [te1,te2,te3,te4]; % echo times, in second 
	delta_TE = te2-te1;	% echo spacing, in second
	matrixSize = [64,64,64]	% image matrix size
	voxelSize = [1,1,1]	% spatial resolution of the data, in mm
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