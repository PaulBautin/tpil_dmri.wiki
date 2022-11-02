# Scilpy
Scilpy is the main library supporting research and development at the Sherbrooke Connectivity Imaging Lab.

`git clone https://github.com/scilus/scilpy.git`

`cd scilpy`

`pip install -e .`

(Installation of scipy requires `sudo apt-get install gfortran`)

# Tractfoflow
`git clone https://github.com/scilus/tractoflow.git` in directory scil

`git clone https://github.com/scilus/containers-tractoflow.git` in directory scil

`singularity build tractoflow_2_3_0_container_2_2_1.img singularity_tractoflow.def` in new directory containers


# MI-Brain
Download MI-Brain tarball from [Github repository releases](https://github.com/imeka/mi-brain/releases/tag/2020.04.09) then extract with command: `tar –xvzf MI-Brain-2020.04.09_r2e0ff5-linux-x86_64.tar.gz`

It is now possible to place MI-Brain in HOME directory with command: `mv MI-Brain-2020.04.09_r2e0ff5-linux-x86_64 ~/MI-Brain` 

To accelerate opening add mibrain alias to .bashrc: `alias mibrain="bash ~/MI_Brain/MI-Brain.sh"`

# dMRI QC
Quality control can be run with dmriqc_flow [github repository](https://github.com/scilus/dmriqc_flow)

Clone dmriqc_flow github repository with command: `git clone https://github.com/scilus/dmriqc_flow.git` in scil_dev

To build singularity image run command: `sudo singularity build scilus_1.3.0.sif docker://scilus/scilus:1.3.0` in scil_dev/containers
