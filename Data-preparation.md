**qsm_hub** provides two main options for data input:  

1. DICOM images    
2. NIfTI images (.nii and .nii.gz)  

You can find the specific requirements of the input files in the 'standalone description' section.

# DICOM images

If you are running MATLAB R2016b or earlier, the simplest way to start with **qsm_hub** is to input DICOM images, as they contain all the essential header information such as B0 direction and echo times. The DICOM reader implemented in **qsm_hub** is based on MEDI toolboxes. To prepare the data for **qsm_hub**, you have to put all the multi-echo DICOM images, including both phase and magnitude images, into a single directory. 


Most of the QSM methods require accurate brain mask to avoid artefacts, from which **qsm_hub** can only provide a limited function of FSL's BET tool to do the job. Alternatively, if you have a brain mask in NIfTI format you can specify the mask together with your DICOM directory input in the GUI.   

# NIfTI images

## Data conversion
NIfTI data is a handy way to work with **qsm_hub**. **qsm_hub** is mainly designed for multi-echo GRE (mGRE) data. Therefore, the main standalone of **qsm_hub** can only work with 4D (row, column, slice, time) NIfTI data (3D for some standalone). One way to convert DICOM images into 4D NIfTI data is to use [MRIConvert](https://lcni.uoregon.edu/downloads/mriconvert) with the following setting checked:  
'Option' -> 'Save multivolumes series as 4D files'  
In this way, your mGRE data will be stored as 4D FSL NIfTI data that is a valid input of **qsm_hub**.  

Alternatively, you can also use [dcm2niix](https://github.com/neurolabusc/dcm2niix) to convert your data. Please make sure the 'merge' option (-m) is set to 'no' for the conversion (i.e. ``dcm2niix -m n``). In this way, multiple 3D volumes (the number of volumes depends on the number of echoes acquired) will be created together with the json files containing the TE of each echo (if you enable the merge option of dcm2niix you will only have one json file containing one TE). You can then merge the echo images into 4D using tools like [fslmerge](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/Fslutils).  

## Data input
Once you have the NIfTI files ready, **qsm_hub** provides two options to load the data: 
* select the required files directly, or  
* prepare the data with specific names and put all of them in a common directory, from which you can specify the input directory in **qsm_hub**. The name requirement depends on the standalone you are working on. For more specific details please check the wiki pages of each standalone applications. 
