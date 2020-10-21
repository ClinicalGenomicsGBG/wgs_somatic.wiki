
### TNscope SNV & InDel calling

The simple flow is: 
1. TNscope
2. TNscope model-filtration using machine learning model
3. TNscope filtration using custom bcftools filters

#### TNscope

{params.sentieon} driver -t {params.threads} -r {params.reference} "
            "-i {input.tumorbam} -q {input.tumortable} -i {input.normalbam} -q {input.normaltable} "
            "--algo TNscope --tumor_sample {params.tumorname} --normal_sample {params.normalname} --bam_output {output.tnscope_bam} "
            "{params.callsettings} {output.tnscope}"

NOTE: --tumor_name and --normal_name needs to be the same name as were added in the ReadgroupID during mapping for each sample, TNscope will ignore reads if they don't match the assigned tumor/normal name. From mapping rule: "'@RG\\tID:{wildcards.fastqpattern}\\tSM:{params.samplename}\\tPL:ILLUMINA' " The relevant tag is SM:[samplename]

params.callsettings is fetched from the configfile and is currently set to what I call TNscope setting 20, I simply numerated them based on every different setting I have tried, although I have lost track of where they all are...so now it's basically just a random ID. TNscope setting 20 is: "--min_init_normal_lod 0.5 --min_normal_lod 3.0 --min_init_tumor_lod 1.0 --min_tumor_lod 3,5 --trim_soft_clip"
From my understanding "init normal lod" and "init tumor lod" is basically just a setting to save time. The lod score of the variants are adjusted during the algorithm run and init simply decides which variants to keep for the next step in the algorithm. 
I'm adding another wiki-page where I try to gather all my various email-conversations with Sentieon which might serve as a FAQ and where you might find a better description of the parameters than I can deliver.

#### TNscope model filtration

Here the machine learning model is used to annotate the variant calls with an "ML_PROB" value and a filter called "MLrejected" where any ML_PROB value below 0.5 is set to this filter. But this filter will be adjusted (lowered) in the next step with bcftools.

#### TNscope filtration using custom bcftools filters

Added filter LowQual to all variants with a QUAL value below 1 

1. {params.bcftools} filter -s LowQual -e 'QUAL < 1' -m + {input.tnscopevcf_ml}", f"> {wildcards.workingdir}/{params.outputdir}/{vcfname}_lowqual1.vcf ;",

Removed filter triallelic_site 

2. f"{params.bcftools} annotate -x FILTER/triallelic_site {wildcards.workingdir}/{params.outputdir}/{vcfname}_lowqual1.vcf", f"> {wildcards.workingdir}/{params.outputdir}/{vcfname}_triallelic2.vcf ;",

3. f"{params.bcftools} annotate -x FILTER/alt_allele_in_normal {wildcards.workingdir}/{params.outputdir}/{vcfname}_triallelic2.vcf", f"> {wildcards.workingdir}/{params.outputdir}/{vcfname}_altalleleinnormal4.vcf ;",

4. f"{params.bcftools} filter -s uncertainAF -e 'FORMAT/AF[0]<0.045 && FORMAT/AD[0:1]<4' -m + {wildcards.workingdir}/{params.outputdir}/{vcfname}_altalleleinnormal4.vcf", f"> {wildcards.workingdir}/{params.outputdir}/{vcfname}_uncertainaf6.vcf ;",

5. f"{params.bcftools} filter -s likely_artifact -e 'FORMAT/AF[0]<0.1 && FORMAT/AF[1]>0.6' -m + {wildcards.workingdir}/{params.outputdir}/{vcfname}_uncertainaf6.vcf", f"> {wildcards.workingdir}/{params.outputdir}/{vcfname}_likelyartifact7.vcf ;",


6. f"{params.bcftools} filter -s lowAD -e 'FORMAT/AD[0:1] < 3' {wildcards.workingdir}/{params.outputdir}/{vcfname}_likelyartifact7.vcf", f"> {wildcards.workingdir}/{params.outputdir}/{vcfname}_lowad8.vcf ;",


7. f"{params.bcftools} filter -s MLrejected -e 'INFO/ML_PROB<0.37' -m + {wildcards.workingdir}/{params.outputdir}/{vcfname}_lowad8.vcf", f"> {wildcards.workingdir}/{params.outputdir}/{vcfname}_mladjusted9.vcf ;",


8. f"{params.bcftools} filter -i 'FILTER=\"PASS\"' {wildcards.workingdir}/{params.outputdir}/{vcfname}_mladjusted9.vcf > {output.somatic_n} ;"


9. f"{params.bcftools} view -s {tumorname} {output.somatic_n} > {output.somatic}"]
