## Tractoflow

MRI processing was done using TractoFlow, which is a fully automated and reproducible diffusion MRI processing pipeline used to reconstruct the whole brain white matter architecture.

### How
TractoFlow first outputs diffusion metrics. 
1. DTI metrics were computed from the b=1000 mm2/s shell using `scil_compute_dti_metrics.py` which is based on `dipy.reconst.dti` ([tutorial](https://dipy.org/documentation/1.5.0/examples_built/reconst_dti/#example-reconst-dti)). The tensor fit method: weighted least squares (WLS)
2. fODF were computed from b=2000 mm2/s (>50 direction -> HARDI) shell using `scil_compute_ssst_fodf.py` which is based on `dipy.reconst.csdeconv`([tutorial](https://dipy.org/documentation/1.5.0/examples_built/reconst_csd/#example-reconst-csd)). The FRF were by default. fODF metrics were then computed using `scil_compute_fodf_metrics.py` see [Raffelt et al. NeuroImage 2012] and [Dell'Acqua et al. HBM 2013] for the definitions.
Tractoflow then outputs tractograms
4. PFT tractogram are computed from fODF maps using `scil_compute_pft.py` based on `dipy.tracking.local_tracking.ParticleFilteringTracking` ([tutorial](https://dipy.org/documentation/1.5.0/examples_built/tracking_pft/#example-tracking-pft)). We use a probabilistic tracking algorithm, the stopping criterion is  based on partial volume estimation (PVE) maps outputed by FSL-FAST and the continuous map criterion (CMC).
5. Local tracking tractogram are computed from fODF maps using `scil_compute_local_tracking.py` based on `dipy.tracking.local_tracking.LocalTracking` ([tutorial](https://dipy.org/documentation/1.5.0/examples_built/tracking_probabilistic/#example-tracking-probabilistic)). We use a probabilistic tracking algorithm, the stopping criterion is based on a FA map treshold mask
5. Free Water maps were computed from b=300 mm2/s and b=1000 mm2/s shells using `scil_compute_freewater.py` which is based on Accelerated microstructure imaging via convex optimization (AMICO). Instructions can be found [here](https://github.com/daducci/AMICO/wiki)

### Robustness and reproducibility
leveraging Nextflow and Singularity for robustness and reproducibility.
takes raw Diffusion-weighted and T1-weighted images as input and outputs diffusion metrics and a whole brain tractogram. 


## To pay attention
* The singularity.conf file is not necessary for newer versions of singularity: 
`nextflow -c singularity.conf run <COMMAND>`

* When using tractoflow use `--input <DATASET_ROOT_FOLDER>` instead of `--root <DATASET_ROOT_FOLDER>`