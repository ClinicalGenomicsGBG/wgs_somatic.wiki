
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

Removed filter triallelic_site, see this [issue](https://github.com/ClinicalGenomicsGBG/wgs_somatic/issues/4#issue-726691516) to get some information on why this can be problematic, however I also don't want to keep the filter because I don't just want to ignore variants that happen to be overlapping with another non-reference allele...

2. f"{params.bcftools} annotate -x FILTER/triallelic_site {wildcards.workingdir}/{params.outputdir}/{vcfname}_lowqual1.vcf", f"> {wildcards.workingdir}/{params.outputdir}/{vcfname}_triallelic2.vcf ;",

Removed this filter too, because it was just too goddamn hard. It was basically set if 1 read in a 30X normal sample contained the tumor-variant. Silly silly silly. 

3. f"{params.bcftools} annotate -x FILTER/alt_allele_in_normal {wildcards.workingdir}/{params.outputdir}/{vcfname}_triallelic2.vcf", f"> {wildcards.workingdir}/{params.outputdir}/{vcfname}_altalleleinnormal4.vcf ;",

Added a filter called "uncertainAF" which is set on variants if the tumor variant frequency is below 4.5% and if the tumor read-support is below 4. The argument for making the frequency filter conditional on the allelic depth is on the chance that the tumor has quite high coverage. What if for instance we're no longer dealing with a 90X tumor, but a 1000X panel or something, in that case 45 reads is more reliable I would say than 3 reads out of 90. 

4. f"{params.bcftools} filter -s uncertainAF -e 'FORMAT/AF[0]<0.045 && FORMAT/AD[0:1]<4' -m + {wildcards.workingdir}/{params.outputdir}/{vcfname}_altalleleinnormal4.vcf", f"> {wildcards.workingdir}/{params.outputdir}/{vcfname}_uncertainaf6.vcf ;",

Added a filter called "likely_artifact" which is set on variants if they have an allele-frequency in the tumor below 10% AND in the normal above ...crap...60% it was meant to be set to 6%. I've restarted the evaluation of 10-20% tumorrange to see if this makes a difference. At 60% this filter should hardly ever be set. Perhaps it was unnecessary to begin with...we'll see...if it's amazing maybe the positive samples need to be restarted again. Either way its purpose is to filter out variants with a roughly equal representation in both the tumor and normal. The results of the new evaluation will be here: /seqstore/webfolders/wgs/admin/barncancer/evaltnscope_hg38

5. f"{params.bcftools} filter -s likely_artifact -e 'FORMAT/AF[0]<0.1 && FORMAT/AF[1]>0.6' -m + {wildcards.workingdir}/{params.outputdir}/{vcfname}_uncertainaf6.vcf", f"> {wildcards.workingdir}/{params.outputdir}/{vcfname}_likelyartifact7.vcf ;",

Added a new filter called "lowAD" which is added to variants with an allelic depth of the tumor variant below 3 in the tumor sample. 

6. f"{params.bcftools} filter -s lowAD -e 'FORMAT/AD[0:1] < 3' {wildcards.workingdir}/{params.outputdir}/{vcfname}_likelyartifact7.vcf", f"> {wildcards.workingdir}/{params.outputdir}/{vcfname}_lowad8.vcf ;",

Adjusted the MLrejected filter, so that it is set to all variants in the VCF with an ML_PROB value below 0.37, decreased from 0.5. Will result in more variants. But by studying false negatives and false positives this seemed like a good adjustment to make.

7. f"{params.bcftools} filter -s MLrejected -e 'INFO/ML_PROB<0.37' -m + {wildcards.workingdir}/{params.outputdir}/{vcfname}_lowad8.vcf", f"> {wildcards.workingdir}/{params.outputdir}/{vcfname}_mladjusted9.vcf ;",

Added filters to remove variants with a high SOR or evidence of orientation bias (8 + 9). These filters were added 2021-06-11. See [how-to](https://clinicalgenomics.atlassian.net/wiki/spaces/GMSBT/pages/388726789/How+to+filter+artefacts+manually) for more information. 

8. f"{params.bcftools} filter -s 'orientation_bias' -e 'FMT/FOXOG[0] == 1' -m + {wildcards.workingdir}/{params.outputdir}/{vcfname}_mladjusted9.vcf", f"> {wildcards.workingdir}/{params.outputdir}/{vcfname}_foxogadj.vcf ;",

9. f"{params.bcftools} filter -s 'strand_bias' -e 'SOR > 3' -m + {wildcards.workingdir}/{params.outputdir}/{vcfname}_foxogadj.vcf", f"> {wildcards.workingdir}/{params.outputdir}/{vcfname}_strandbiasadj.vcf ;",

Keep only variants with PASS in filter for downstream analysis

10. f"{params.bcftools} filter -i 'FILTER=\"PASS\"' {wildcards.workingdir}/{params.outputdir}/{vcfname}_strandbiasadj.vcf > {output.somatic_n} ;"

Removed the normal column in the VCF file, which is required I think, for uploading to IVA...or something else.

11. f"{params.bcftools} view -s {tumorname} {output.somatic_n} > {output.somatic}"]
