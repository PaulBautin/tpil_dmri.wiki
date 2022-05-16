# Workflow
1. Create image file 
`sudo singularity create [image]`
2. Bootstrap image
`sudo singularity bootstrap [image] [definition.def]`
3. Run image

* `singularity shell [image]`

* `singularity exec [image] [/path/to/executable]`

* `singularity run [image]`

* `./image`