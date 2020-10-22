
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

#### validation_scripts

In this directory are configs and rules and workflows specific for testing out various TNscope settings on different ranges of mixed coriell-samples, using RTG-tools to calculate sensitivity and precision values.

#### workflows

##### rules 

snakemake rules 

##### scripts

scripts used by snakemake rules

Inside are 2 sub-repos: (which arent really subrepos I guess, but they are their own repositories, they are just not "connected" to this repo so you need to pull them down manually)
* b_allele_igv_plot
* annotate_manta_canvas


# NOTE:

* 2 other repositories are used in this pipeline (annotate_manta_canvas and b_allele_igv_plot) which can probably be included in the pipeline in a better way
* singularity images need to be created from recipes
* dependencies exist in /apps/bio/dependencies
* some tools are outside the repository structure, such as bcftools
