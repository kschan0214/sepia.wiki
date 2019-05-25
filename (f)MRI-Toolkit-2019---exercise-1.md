# Understanding multi-echo GRE data

As mentioned in the introduction, water protons resonate in different frequencies because of the tissue magnetic susceptibility. The frequency difference in brain tissues can be detected as the difference in phase accumulation (see Eq.1) over time. Therefore, measuring the phase accumulation of MRI signal allows us to map the magnetic susceptibility of brain tissues.

``` phase = frequency x time [Eq.1] ``` 

To compute a QSM map, multi-echo gradient-echo images are usually used because it can provide phase images. Now, please go to the exercise directory which is located in ~/qsm_tutorial/. You can use the following command in the terminal:

``` cd ~/qsm_tutorial/ ```

To view the content of the directory using the command:

``` ls ```

There are two NIfTI images (.nii.gz) and a few JSON files (.json) in the directory. The two NIfTI images correspond to the magnitude (mag) and the phase MR signal (phase). Both of them are 4D data, with echo time (i.e. the time we sample data) in the 4th dimension. The JSON files contain important information such as the echo time and magnetic field strength, which allows us to compute the magnetic properties with correct units.

Let's take a look of the magnitude images. You can call the image viewer FSLeyes by:

``` fsleyes mag.nii.gz ```

Once you opened the magnitude images in the viewer, you can press ```ctr+3``` to see the signal evolution over time. Select a few data points in the brain, how do you describe the signal curve? 

You should observe the signal is decaying over time in general, which results from water protons lose phase coherence over time. It can be due to field inhomogeneity/diffusion/imperfect shimming etc. Magnitude images can be very useful to improve the quality of QSM map and right now let's have a look of the phase images. You can close the viewer and use the following command:

``` fsleyes phase.nii.gz ```

The phase images look different compared to the magnitude images and with the current viewing window it is hard to see any contrast of brain tissues. Adjust the window to [-3,1], you should be able to identify some brain structures. Before answering why the tissue contrasts are somehow 'hidden' in the data, let's focus us the phase evolution over time which is the main objective of this exercise. Let press ```ctr+3``` again to see the phase curve in different positions of the brain. Meanwhile, you can also click the movie button to see the phase accumulation over time. 

Based on Eq.1, it is expected the phase increases/decreases monotonically. In other words, we should observe the phase images become brighter/dimmer over time but it is certainly not the case in some regions. What is the cause of the problem?

A. Somebody screwed up the acquisition  
B. The subject moved during the scan  
C. The phase is bounded to certain values  
D. Fast switching gradient introduced extra phase  

[Answer]()
