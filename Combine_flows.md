First clone the combine_flows [Github repository](https://github.com/scilus/combine_flows)

When preparing the dataset for reconbundleX use command. 
```
bash tree_for_rbx_flow.sh \
-t <tractoflow/results> \
-o <output_dir>
```

We have also created a new script for isolating NAC_mPFC bundle. To create the tree run:
```
bash /home/pabaua/scratch/scil_dev/combine_flows/tree_for_new_bundle.sh \
-r /home/pabaua/scratch/tpil_dev/results/sub-DCL/22-07-11_rbx/results_rbx/ \
-t /home/pabaua/scratch/tpil_dev/results/sub-DCL/22-07-07_tractoflow/results/ \
-a /home/pabaua/scratch/scil_dev/atlas/BN_Atlas_246_1mm.nii.gz \
-o /home/pabaua/scratch/tpil_dev/data/data_new_bundle_DCL
```

To run tractometry with the output of the new script for isolating NAC_mPFC bundle, run command:
```
bash /home/pabaua/scratch/tpil_dev/github/tpil_dmri/tree_for_tractometry_p.sh \
-r /home/pabaua/scratch/tpil_dev/results/sub-CON/22-07-12_rbx/results_rbx \
-t /home/pabaua/scratch/tpil_dev/results/sub-CON/22-07-10_tractoflow/results \
-b /home/pabaua/scratch/tpil_dev/results/sub-CON/22-08-16_NAC_mPFC/results_bundle \
-o /home/pabaua/scratch/tpil_dev/data/data_tractometry_with_NACmPFC_CON
```