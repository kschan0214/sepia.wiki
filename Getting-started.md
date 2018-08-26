A standard QSM data processing piepline usually consists of the following procedures:

* convert DICOM phase values (4096,4095) to wrapped phase values (-pi,pi) (may not be neccessary)  
* phase unwrapping and total field recovery  
* background field removal  
* quantitative susceptibility mapping  

**qsm_hub** provides 4 standalone applications for the above procedures:  

1. **QSMHub (One-stop QSM processing)**  
	one-stop processing platform from loading the GRE data(either NIfTI or DICOM) to generate a susceptibility map  
2. **Phase unwrapping**  
	standalone that converts complex-valued mGRE data (DICOM or NIfTI) to unwrapped total field map  
3. **Background field removal**  
	standalone that removes background field contribution from a total field map to produce a local field map  
4. **QSM**  
	standalone that maps magnetic susceptibility sources from a local field map  
