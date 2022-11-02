# ANTs
To install ANTs, cmake must first be installed
`conda install cmake`

It is then possible to use cmake to configure, build and install ANTs by running commands:
```git clone https://github.com/ANTsX/ANTs.git
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX=/opt/ANTs ../ANTs
make
cd ANTS-build
sudo make install
```
Assuming your install prefix was /opt/ANTs, there will now be a binary directory /opt/ANTs/bin, containing the ANTs executables and scripts.
```
export ANTSPATH=/opt/ANTs/bin/
export PATH=${ANTSPATH}:$PATH
```
# Fsleyes
Install Fsleyes as part of FSL or install with conda (with an independant environment) by typing: `conda install -c conda-forge -n env_fsleyes fsleyes`

To speed up the launching add alias to .bashrc: `alias fsleyes="conda activate env_fsleyes && fsleyes"`

# DCM2BIDS
Installation of dcm2bids can be done through conda (with new conda environment): `conda install -c conda-forge -n env_dcm2bids dcm2bids`

Also install dcm2niix with conda (same environmnent): `conda install -c conda-forge dcm2niix`

Create scaffolding with command: `dcm2bids_scaffold`

In code create configuration file with command: `gedit dcm2bids_config.json`

# Template flow
The TemplateFlow Archive aggregates all the templates for redistribution. The archive uses [DataLad](https://datalad.org/) to maintain all templates under version control. 
* To install template flow with Datalad run command: `datalad install -r ///templateflow`. Usage example: 
```
cd templateflow
datalad get -r tpl-MNI152NLin2009cAsym
```

* To install template flow with Python run command: `python3 -m pip install templateflow` Usage example:  
```
from templateflow import api as tflow
tflow.get('MNI152NLin6Asym', desc=None, resolution=1, suffix='T1w', extension='nii.gz')
```

# Neurodocker

Neurodocker is a command-line program that generates custom Dockerfiles and Singularity recipes for neuroimaging.
Neurodocker can be installed in a conda environment (using pip).
```
conda create -n neurodocker python pyyaml
conda activate neurodocker
python -m pip install neurodocker
neurodocker --help
```

To use neurodocker with singularity first create a .def file with command
(example: Freesurfer)
```
neurodocker generate singularity \
    --pkg-manager apt \
    --base-image debian:buster-slim \
    --freesurfer version=7.3.0 \
    > tpil_freesurfer_730.def
```

It is then possible to create a singularity image:
'singularity build tpil_freesurfer_730.img tpil_freesurfer_730.def'