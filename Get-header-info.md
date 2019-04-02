This file will be automatically generated if your input is a directory containing DICOM images. 

If your input is DICOM images, this file will be generated automatically with **Sepia**. If your 
input is NIfTI images, you can use the utility function provided called 'Get sepia header' in the 
'Utility' tab of the GUI to generate this header file. Once this file is generated, make sure its 
name contains the string 'header' (e.g. 'qsmhub_header.mat') and put it in the same directory of 
your **Sepia** input data. 

**Tip**:
If you use MRIConvert to convert DICOM images to NIfTI format, a text file will also be generated 
alongside with the NIfTI data. This text file contains some basic header information including the 
echo times. When you use the 'Get sepia header' utility function, you can load this text file as 
the 'TE file' so that the correct echo time information can be extracted and stored in the MAT-file 
header.  

(20180613 update) You can now also select multiple json files to extract the echo time information.  