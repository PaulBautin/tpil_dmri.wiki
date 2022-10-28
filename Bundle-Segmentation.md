## ROI segmentation
Establishing correspondences across brains for the purposes of comparison and group analysis is almost universally done by registering images to one another either directly or via a template.

1. De-skulling aids volume registration methods.
2. Custom-made optimal average templates improve registration over direct pairwise registration.

## RecobundleX
Automatic bundle segmentation was done using rbx_flow, which is a fully automated and reproducible pipeline based on the dipy tool Recobundle.
### To pay attention
* If you download Ants it can be helpful to change the command `make -j 4` to `make -j 1` to not overflow RAM. Install with the following [instructions on GitHub](https://github.com/ANTsX/ANTs/wiki/Compiling-ANTs-on-Linux-and-Mac-OS) or on [NeuroDebian](https://neuro.debian.net/pkgs/ants.html) (this did not work for me because the package is not available for my distribution -- Ubuntu 20.04 Focal Fossa)
* `scil_recognize_multi_bundles.py` use --outdir and not --output

### Nextflow
RecobundleX can be run using a nextflow pipeline called `rbx_flow` that can be found [here](https://github.com/scilus/rbx_flow). It is important to note that it must be run with singularity DSL1 because ``Operator `into` has been deprecated -- it's not available in DSL2 syntax``. To use DSL1 run command `export NXF_DEFAULT_DSL=1`

## Our pipeline (bundle_segmentation original)

Nextflow pipeline:
1. Register Atlas to reference image: brainnetome atlas is sent to subject space. To compute transformation from atlas space to subject space we register 'FSL_HCP1065_FA_1mm' to the subject's native map. We then apply transformation (affine + warp) on Brainnetome atlas with generic_label interpolation. 
2. Create masks of mPFC and NA: these are the ROIs for filtering the tractogram based on the atlas
3. Filter tractogram:  remove fibers that do not join both ROIs and remaining outliers
4. Compute centroid: important step for tractometry
 