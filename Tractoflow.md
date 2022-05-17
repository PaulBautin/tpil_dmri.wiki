The TractoFlow pipeline is a fully automated and reproducible dMRI processing pipeline. TractoFlow takes raw DWI, b-values, b-vectors, T1 weighted image (and a reversed phase encoded b=0 if available) to process DTI, fODF metrics and a whole brain tractogram.

## To pay attention
* The singularity.conf file is not necessary for newer versions of singularity: 
`nextflow -c singularity.conf run <COMMAND>`

* When using tractoflow use `--input <DATASET_ROOT_FOLDER>` instead of `--root <DATASET_ROOT_FOLDER>`