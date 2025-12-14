## **Visualization and distribution of activation values in an 'autism spectrum' meta-analysis map** 

**Author:** Tamara Letková  
**Completed:** 4th December 2025  
**Data source:** https://neurosynth.org/analyses/terms/autism%20spectrum/  

**Overview**  
This project explores a meta-analytic fMRI map for the term 'autism spectrum' downloaded from Neurosynth. Using tools like Nilearn and NiBabel, it loads the statistical and anatomical images, visualizes the activation pattern on the brain, and chooses informative cut coordinates. It then analyzes the underlying voxel values by plotting a histogram of positive 'autism spectrum' related activations. 

|**File**|**Description**|
|--------|---------------|
|assignment.ipynb|Jupyter notebook with all analysis and figures|
|anatomical.nii.gz|anatomical reference image|
|autism spectrum_uniformity-test_z_FDR_0.01.nii.gz|meta-analytic statistical map for the term 'autism spectrum'|

**Python packages used**  
–	nilearn  
–	nibabel  
–	numpy  
–	matplotlib  
(built-in Python modules used: os, glob, math)  
