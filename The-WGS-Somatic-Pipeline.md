
### General structure

Repository is located locally on medair here:
`/apps/bio/repos/wgs_somatic`

#### configs
config-files located: "/configs"
* cluster.yaml (describes log-name structure of rules, and how many threads will be used for each rule)
* config_hg19.json (deprecated: general config file for all rules in the workflow with paths to hg19 references, probably won't work without some fiddling, if you want to activate this I recommend copying hg38 config and changing reference paths to hg19)
* config_hg38.json (general config file for all rules in the workflow with paths to hg38 references)
* ingenuity.json (list of valid ivausers, the actual username and passwords are located /root/password_config.json)
* wrapper_conf.json (a config file used only by launch_snakemake.py, the wrapper, and it does things like set snakemake environment and assign singularity binddirs)

#### singularities

In this directory recipes of singularities have been collected. In my home repo I have also kept the actual images here, which are hard coded in the configfile config_hg38.json as well. This should be done better. 

Singularity images and recipes exists for canvas and sentieon.

#### 



NOTE:

