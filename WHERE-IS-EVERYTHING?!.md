I recommend looking in the [configfile](https://github.com/ClinicalGenomicsGBG/wgs_somatic/blob/master/configs/config_hg38.json) to see where everything is. But I have tried to summarise everything below.

Note that the paths described in the singularity section of the configfile are paths within the singularity images after binding an external dir to the singularity image. Basically this path "/apps/bio/dependencies/wgs_somatic/hg38"

Everything that is not included in this repository is here:

#### Software
* /apps/bio/software/bcftools/1.9/bin/bcftools
* /apps/bio/apps/vcftools/0.1.12a/bin/vcftools
* /apps/bio/repos/wgs_somatic/tools/IGVTools/igvtools.jar (crap...this is not in the repo but worked before from my home because it was hard coded, and it existed then -- needs to be fixed)
* /apps/bio/repos/wgs_somatic/tools/rtg-tools-3.9.1-6dde278/rtg (crap...same as above)
* /apps/bio/repos/wgs_somatic/tools/manta-1.6.0.centos6_x86_64/bin/configManta.py (here too...)
* /apps/bio/repos/igv_xml_sync/igv_xml_sync.sh
* /apps/bio/software/anaconda2/envs/svdb2.3/bin/svdb


#### Files (references and such)
In general most files are here:
/apps/bio/dependencies/wgs_somatic/hg38


#### External repos (could be sub-repos)

Needs to be in workflows/scripts for it to work:

* b_allele_igv_plot (clone this [repo](https://github.com/ClinicalGenomicsGBG/b_allele_igv_plot))
* annotate_manta_canvas (clone this [repo](https://github.com/ClinicalGenomicsGBG/annotate_manta_canvas))
