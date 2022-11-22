## Questions
### dMRI
* The fODF metrics are computed using Single Shell Single Tissue Constrained Sperical Deconvolution (SSST-CSD) method. How come i can input multiple shells in Tractoflow with flag `--fodf_shells`?
* Does the manual FRF need to be changed when using different fODF_shells?
* Should the Atlas be registered from FA template to FA subject or from T1-template to anisotropic power map (APM).
* Is it interesting to change the FRF comparing CLBP patients and healthy controls because we the use fODF amplitude for AFD. 

### Registration
* Should ROI segmentation for bundle segmentation be done with Freesurfer (surface based parcellation) or ANTs (volume based parcellation)? [article](https://www.pnas.org/doi/10.1073/pnas.1801582115)
* NAC sub-divisions do not have the same function in pain encoding. Could subdividing be possible to extract only relevant bundle?

### Pain
* Does chronic pain develop in children and adolescents (Connection between limbic system and PFC is not as well estblished...)
* Do certain genes correlate with chronic pain (genetic aspect of chronic pain..)
* What is the role of the amygdala in chronic pain?

### Segmentation
* Use similarity metrics to evaluate bundle segmentation.
* Use similarity metrics to filter bundle
* Redefine the ROI based on bundle segmentation?
* Bundle identification with machine learning
* Non-atlas based projection of white matter metrics to the cortex
* 

## Ideas

* Using diffusion MRI for the spinal cord [application to pain](https://www.sciencedirect.com/science/article/pii/S1053811920309241?fbclid=IwAR1_ozsTHDwCpYWpga7-50AsQ-Uc3BmBXdFaH5YqnTwK4FFxBZEL_8oiDL0), [toolbox](https://www.researchgate.net/publication/316630544_HARDI_dMRI_imaging_of_cervical_spinal_cord)
* Using diffusion MRI to enhance fMRI.
* Looking into connectivity with diffusion MRI. [Connectflow](https://github.com/scilus/connectoflow)
* NAC parcellation because NAC sub-divisions do not have the same function in pain encoding.
* Using neuromaps for structural and functional interpretation of brain maps. [Neuromaps](https://github.com/netneurolab/neuromaps). Relate neurotransmitter receptors and transporters to patterns of cortical abnormality
* project all streamlines from the limbic system to the cortex, to map the structural connectivity differences in chronic pain patients.
