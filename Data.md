## Protocol

## Brain Imaging Data Structure

A tutorial on converting dicom files to BIDS format can be found at this [website](https://unfmontreal.github.io/Dcm2Bids/). 
First create a conda environment for dcm2bids and install dcm2bids dependencies running command:
```
conda install -c conda-forge dcm2bids
conda install -c conda-forge dcm2niix
```

Activate environment:

`conda activate env_dcm2bids`

Create scaffold for files running command:

`dcm2bids_scaffold -o bids_project`

Enter the new folder and transfer the Dicom files to the _sourcedata_ folder.
You are now ready to build a configuration file. An example for our dataset can be found on this repository.

To run dcm2bids conversion we have created a script (present in this repository) that renames files before running dcm2bids. Run command:

`bash code/run_dicom_bids.sh`

For our dataset:
- remove subject 18
- subjects 37, 39, 8 have only visit v1
- subject 16 has only visit v1 and v2 