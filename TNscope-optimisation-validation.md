
### Results 

Here are the results for all ranges of tumorfrequencies:
/medstore/Development/WGS_Somatic/evaltnscope_hg38/ (however these results have the error in the filter "likely_artifact" as mentioned in the tnscope filtration page of the wiki)

I corrected this filter and investigated the effects on range 10_20, here are the results: 
/seqstore/webfolders/wgs/admin/barncancer/evaltnscope_hg38/10_20
NOTE: the effect of this filter is so minor I think one can argue for NOOOOT needing to rerun it!!! This would be a waste of time I think.

I also tried increasing the requirement of QUAL from 1 to 20 here:
/seqstore/webfolders/wgs/admin/barncancer/evaltnscope_hg38/qual20

Everything is summarised in the google sheet: [here](https://docs.google.com/spreadsheets/d/1ri4_3D6xGyw37pgAP-XSY1WgIdM2_dtv7d9ejjbwMzs/edit?usp=sharing)

### Background

Different settings of TNscope have been evaluated throughout the last 2 years or so using different methods, such as bamsurgeon.
So the main job of testing had already been done by this point, although with different Sentieon versions and a different human reference genome hg19. But most of what was learned should still apply. So this has been mainly further improving on the setting and getting reliable numbers for clinical validation.

Some preliminary results have been documented on sheet "ArtificialTruthset validation" here: [GoogleSheet for WGS barncancer](https://docs.google.com/spreadsheets/d/1ri4_3D6xGyw37pgAP-XSY1WgIdM2_dtv7d9ejjbwMzs/edit?usp=sharing)

### The strategy
2 reference-samples have been mixed together. NA12878 and NA24385. Where in the higher fraction of "tumor-variants" NA12878 is used as a tumor sample due to having more data available for this sample, whereas in the lower tumor-fractions NA24385 has been used.

The idea is to use the germline truthsets for these well studied samples by GIAB as a tumor truthset by mixing these different germline samples together. And to mix them to various degrees to be able to get different sensitivity and precision stats for different allele-frequencies. When mixing these samples together we create a range of variant-allele frequencies due to the germline variants existing either as homozygotes or heterozygotes in the sample (50% or 100%). These have been mixed to different extents:

1. 5 - 10% (9X tumor + 81X normal = 90X tumor)
2. 10 - 20% (18X tumor + 72X normal = 90X tumor)
3. 35 - 70% (63X tumor + 27X normal = 90X tumor)
4. 45 - 90% (81X tumor + 9X normal = 90X tumor)

But it is primarily the 10 - 20% range that we are interested in because clinicians working with these result-files will do a hard filtration in their tertiary analysis tools at 10%, and it makes sense that higher allele-frequencies should be easier to discover. So focusing on the 10 - 20% range would give an indication of minimum performance of the variant-calling, as it should only improve on higher frequencies.
 
#### What has been done

To create the truthset the official germline-truthsets created by GIAB for hg38 has been used, along with the corresponding conf-bedfile.

NA24385:
* HG002_GRCh38_1_22_v4.1_draft_benchmark.vcf.gz (vcf truthset)
* HG002_GRCh38_1_22_v4.1_draft_benchmark.bed (conf bedfile)

NA12878:
* HG001_GRCh38_GIAB_highconf_CG-IllFB-IllGATKHC-Ion-10X-SOLID_CHROM1-X_v.3.3.2_highconf_PGandRTGphasetransfer.vcf.gz (vcf truthset)
* HG001_GRCh38_GIAB_highconf_CG-IllFB-IllGATKHC-Ion-10X-SOLID_CHROM1-X_v.3.3.2_highconf_nosomaticdel_noCENorHET7.bed (conf bedfile)

##### Creating Intersecting Bedfile of ConfidenceRegions

First an intersect of the bedfiles were used to only keep overlapping regions. Which will also be used later to restrict the evaluation. This was done using bedtools 2.27.1

Here's the script: [generate_intersect_bed.sh](https://github.com/ClinicalGenomicsGBG/wgs_somatic/blob/master/validation_scripts/create_truthsets/generate_intersect_bed.sh)

##### Creating Truthsets of NA24385tumor and NA12878tumor

2 truthsets were created from these by extracting only the unique variants for each truthset with RTGtools eval, by submitting one as calls and one as baseline, and restricting the comparison to the intersect of the confidence bed files, and using the false_negative.vcf or false_positive.vcf as truthset.

Here's the script: [generate_truthset.sh](https://github.com/ClinicalGenomicsGBG/wgs_somatic/blob/master/validation_scripts/create_truthsets/generate_truthset.sh)

In the config file for the evaluation of TNscope can the paths for the generated truthsets be found: 
[validation_config.json](https://github.com/ClinicalGenomicsGBG/wgs_somatic/blob/master/validation_scripts/validation_config.json)

##### The evaluation 

A partially overlapping workflow was created for evaluating different TNscope settings against the previously mentioned truthsets.
[tnscope_eval.snakefile](https://github.com/ClinicalGenomicsGBG/wgs_somatic/blob/master/tnscope_eval.snakefile)

This workflow uses some of the same rules as the routine workflow but with some extra rules. Which can be found in validation_scripts/

The evaluation is done on all samples described in the [validation_config.json](https://github.com/ClinicalGenomicsGBG/wgs_somatic/blob/master/validation_scripts/validation_config.json) based on parsing done by [validation_wrapper.py](https://github.com/ClinicalGenomicsGBG/wgs_somatic/blob/master/validation_wrapper.py), which loops through the different ranges under the "hg38" key in the jsonfile and prepares a configfile to be used in the snakemake analysis with paths to the relevant truthset and input data. 

Here is an example of how the workflow can look for one tumor range testing 4 different TNscope settings at once.
![example_dag](https://github.com/ClinicalGenomicsGBG/wgs_somatic/blob/master/validation_scripts/validation_example.svg)

Darn many mappings stretching it out. Better download it and have a look.

##### The evaluation isn't straight forward though...
There have been a couple of main issues with the evaluation.

**Secondary is that Coriell celllines have somatic variants to low frequencies.**
Where:
The samples we are using as truthsets have acquired mutations in the lab when they were grown at around 0-10% frequency which creates problems when trying to measure precision in variantcalling in these mixed samples, especially at high degrees of mixing. (45- 90%)

But since we're mostly interested in the 10-20% range this is probably not as much of an issue. 

**The primary issue which has complicated the evaluation is the with the method itself:**

The fastqfiles are mixed by downsampling the samples randomly.

This means that many variants can be present in the truthset of the tumor sample which are not represented in the data to a significant enough extent to be called. The 10 - 20 % truthset is generated for instance by randomly extracting 18 Reads per genomic position and on average this should extract 9 reads of one allele and 9 reads of another, but by chance it may extract less of one and more of another, sometimes an allele might not be represented at all! But it's still in the truthset, which when doing the evaluation will be unfairly registered as a false negative. 

As an additional disclaimer, it of course also means that the variants will not necessarily be existing within the described frequency interval -- though they will be more likely to exist at that range in the higher tumor-fraction samples.

We need to account for this in some way...

In the evaluation workflow I then filtered truthset based on what is actually included within the data that was going to be used in the variantcalling. I did this by using TNscope with the "--given" option which forces TNscope to call a variant which is described in the given VCF-file. 
![From_Sentieon_Manual](https://github.com/ClinicalGenomicsGBG/wgs_somatic/blob/master/validation_scripts/sentieon_manual_tnscope_given.png)

So for each artificial tumor sample I did this and then filtered the truthset to be used in the downstream evaluation against the --given calls based on the representation of the variants in the data.

From Snakemake rule: validation_workflow.smk

`{params.bcftools} filter -i 'FORMAT/AD[0:1] > 2' {input} > {wildcards.workingdir}/{wildcards.stype}/tnscope_given/truthset.filtered.ADabove2.vcf`

This removes all variants in the truthset represented by less than 3 reads.

`{params.bcftools} filter -i '(FORMAT/AD[0:1]*100)/(FORMAT/AD[0:0]+FORMAT/AD[0:1]) >= {params.low_thresh} & (FORMAT/AD[0:1]*100)/(FORMAT/AD[0:0]+FORMAT/AD[0:1]) <= {params.high_thresh}' {wildcards.workingdir}/{wildcards.stype}/tnscope_given/truthset.filtered.ADabove2.vcf > {wildcards.workingdir}/{wildcards.stype}/tnscope_given/truthset.filtered.ADabove2.freqthreshold.vcf`

This takes the previously filtered truthset VCF and filters additionally to only keep variants within the designated tumor frequency range, such as 10-20%. Of course variants still exist in the data at variant-allele ranges either above or below this range, and this will result in a lot of false positives then during the evaluation if the calls aren't similarly filtered. Which they are! So...no worries maybe?

However I have some previous experience with some wacky ways that TNscope reports allelic depth in VCF-files, so I'm a bit worried that there might be some inconsistencies in which variants are filtered out. But hopefully since this potentially wacky allelic depth is used in filtration of both the truthset and the calls, then they will be similarly wacked-up and simply result in a smaller truthset than necessary -- which is fine. It's still large enough.

Results from this on the combined truthset of SNVs & Indels for the 10-20% range is:

True-pos-baseline       570096

True-pos-call           570096

False-pos               10426

False-neg               3630

Precision               0,982

Sensitivity             0,9937


All the result-files from RTG-tools, such as VCFs containing false positives or false negatives can be found here:
/medstore/Development/WGS_Somatic/evaltnscope_hg38/10_20/tumor/rtgeval

And other resultfiles from the evaluation as well. They should be somewhat pedagogically organised. Bamfiles and VCFs were also shared to IGV (/seqstore/webfolders/igv/data/mathias.johansson/) However, the links are broken now due to needing to move the entire evaluation directory from seqstore to medstore due to storage-limit-issues. But you can restore them, ezpz.

Especially worrisome is the precision. 98.2% might not be good enough...I recommend restoring the bamfile-links and the FP.vcfs (False positives) and looking at the data to see if there's something wrong with the evaluation or with the calling, and seeing if some additional filters can be added in the VCF-filter step. 

The variant-calling setting I decided to continue with was setting 20 due to the higher precision. 








