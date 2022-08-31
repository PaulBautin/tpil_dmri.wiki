## Tractoflow

MRI processing was done using TractoFlow, which is a fully automated and reproducible diffusion MRI processing pipeline used to reconstruct the whole brain white matter architecture. TractoFlow takes raw DWI, b-values, b-vectors, T1 weighted image (and a reversed phase encoded b=0 if available) to process DTI, fODF metrics and a whole brain tractogram.

### How
Tractoflow output can be decomposed in 2 main 

### Robustness and reproducibility
leveraging Nextflow and Singularity for robustness and reproducibility.
takes raw Diffusion-weighted and T1-weighted images as input and outputs diffusion metrics and a whole brain tractogram. 


## To pay attention
* The singularity.conf file is not necessary for newer versions of singularity: 
`nextflow -c singularity.conf run <COMMAND>`

* When using tractoflow use `--input <DATASET_ROOT_FOLDER>` instead of `--root <DATASET_ROOT_FOLDER>`