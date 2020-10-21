


* 2018-06-08 Mail Thread (Technical Call Followup)

From Don Freed: 2018-06-08

> Hi Per and Mathias,
>  
> Thank you for the call yesterday. It was nice talking with you and we appreciate you staying late to talk with us.
>  
> We have two high sensitive settings for TNscope that we can share with you. The first are highly sensitive settings that we developed along with our BioRxiv manuscript. These are:
> --no_mapq_cap 1 --clip_by_minbq 1 --assemble_mode 4 --max_error_per_read 3 --min_init_tumor_lod 1.0 --min_normal_lod 1.0 --min_tumor_allele_frac 0.006
> We have found that these settings are too sensitive for most use cases resulting in increased runtimes. The following settings still result in high sensitivity (up to 100x depth in the tumor sample), but have a more reasonable runtime:
> --clip_by_minbq 1 --max_error_per_read 3 --min_init_tumor_lod 2.0
> I recommend that you first try the second set of parameters and then move to the first set if you still see missed true variants.
>  
> After calling variants with sensitive settings, you can filter the calls using our machine learning model which is available for download from: https://s3.amazonaws.com/sentieon-release/other/Sentieon_GiAB_201711.model. The model can be used to filter variants post-variant calling with the TNModelApply algo (please see section 8.1.2.28 of our manual).
>  
> Please see attached for our application note on distributed computing.
>  
> I also discussed adding a “--bam_output” feature to TNscope with our engineering team and they were open to the idea. We should be able to add this feature to our tools, possibly in the next major release.
>  
> We are still interested in your longer than expected runtime issue. If you could send us a log file from a run (or a few runs) that ran for much longer than expected I can pass those files onto our engineering team who may be able to spot some unexpected bottleneck.
>  
> Again, it was nice talking with you. Please let me know if you have any questions.
>  
> Best,
> Don
 
From Don Freed: 2018-07-25

> Hi Mathias,
>  
> You did not miss these options. They are not documented in our manual as they are extra parameters put into the variant calling process by our engineers to allow better fine-tuning of the behavior of some algorithms.
>  
> As you probably already know, these are the major steps of the variant calling process.
> Identify active regions
> Perform a de novo assembly of the reads inside an active region
> Align the reads to the assembled haplotypes (PairHMM)
> Genotype assignment
>  
> The parameters modify the internals of this process
> “--no_mapq_cap” - By default, base qualities are capped by MapQ. This switch turns off that cap.
> “--clip_by_minbq” - Clip low quality bases before the PairHMM calculation.
> “--assemble_mode” - Use a slightly modified algorithm for the de novo assembly.
>  
> Please let me know if this is unclear.
>  
> Thanks,
> Don

From Don Freed: 2018-08-02

> Hi Mathias,
>  
> It is really no trouble. Please ask as many questions as you would like. Thank you for your patience on your earlier issue, I wanted to make sure that our engineering team had enough time to look at the variant in question in detail.
>  
> For this case, you probably want to lower the “--min_normal_lod”. “--min_normal_lod” acts as a filter of the output variants on the LOD field. Setting “--min_normal_lod 2.0” may result in the variant getting called without a filter. Another setting you may want to explore is “--normal_contamination_frac”. This setting very aggressively removes reads supporting the variant from the normal sample. It would be appropriate if, for instance, you know that your normal sample was slightly contaminated with DNA from the tumor sample, or if the tumor and normal sample were sequenced as part of the same sequencing run, but there was some evidence of index switching.
>  
>  
> Thank you for sending me the BAM subsets and BQSR tables for the your earlier case. You are correct that the variants are being called from the soft-clipped portion of the aligned reads in the tumor sample. The assembler uses the information from the entire read during the local assembly to get a more complete understanding of the variation present within the active region. The assembly process loses the soft-clip information present in the original alignments, causing variants to be called from soft-clipped bases in this case. Implementing the correct behavior is at these sites is not simple, in some cases it is possible that the alignments were incorrectly soft-clipped during alignment (or the soft-clip can be aligned confidently to another position in the active region).
>  
> This particular case I interesting as the soft-clip is present in both the tumor and normal samples. What is happening here is that the variants in the normal sample are filtered out due to their slightly lower quality.
>  
> The best approach here may be to filter out these variants may be post-variant calling with hard filters. “ReadPosEndDistPS” in the FORMAT field may be a way to do this, it should be higher in variants only supported by soft-clips. Unfortunately, these variants are not accounted for by the model as the model used GiAB data for training. GiAB mostly uses cleaner regions of the genome, avoiding complex structural variation.
>  
>  
> Switching topics, now might be a good time to have a quick call to touch base and answer any questions that you may have that are not easily digested into an email. Can we schedule a call for some time next week? I should be available any day after 4 PM your time (7 AM PST).
>  
> Thanks,
> Don

From Mathias: 2018-08-08

> Hi again,

> Sorry for the late answer and thanks for the explanations. I have another few questions, and if you want we could save them for a call at some point next week, Monday or Tuesday would be great (or any day that works). I’ll ask Per if he wants to join as well.  

> I see, I believe I have overreacted to the alt_allele_in_normal filter, confusing it with the germline_risk filter. 
> Is it more appropriate to interpret variants with the alt_allele_in_normal filter as calculated as likely true somatic variants but with some minor evidence for it existing in the normal? 
> Are you aware if people in general when using your software treat them as somatic variants for downstream analysis? 
> Do you know roughly what degree of evidence in the normal is necessary for the variant being filtered with the germline_risk filter? 

> Ok, I see…that is tricky, especially since I don’t really know how the assembly process works. 
> I assume you don’t do any realignment during or after the assembly and when I look at the mapping I’m looking at the reads that were used in the variantcalling except that they have been assembled into contigs first?

> I imagine that many softclipped-ends result from insertions or structural variation that have their origin somewhere else in the genome or nowhere, and should not be used for variantcalling against the overlapping reference and instead be filtered out as you suggest. 
> But I assume that some, perhaps very few, of these variants (SNVs and small deletions only I guess?) called in this way are also true? 
> I guess what I’m asking is, if I filter out SNVs and small deletions with a ReadPosEndDistPS value indicative of them being called from soft clipped ends is there a danger of filtering out a significant proportion of true variants as well or is this neglible? 
> What would you recommend?

> Finally I have another variant of interest that I am unable to call. I have attached the vcf to the email as well, called with “given-vcf”, and the surrounding 1000+/- region in the tumor and normal mapping. 
> This is the variant in question:
>  
> 22 38120676
> . G
> A 0.01
> low_t_alt_frac;t_lod_fstar
> ECNT=1;FS=7.815;HCNT=8;MAX_ED=.;MIN_ED=.;NLOD=5.81;NLODF=1.89;PV=1.0000;PV2=1.0000;SOR=2.049;TLOD=0.00
> GT:AD:AF:AFDP:ALTHC:ALT_F1R2:ALT_F2R1:DPHC:FOXOG:QSS:REF_F1R2:REF_F2R1:ReadPosEndDistPS
> 0/1:41,0:0.000:44:0:0:0:46:.:756,0:20:21:40.683
> 0/0:20,0:0.000:21:0:0:0:21:.:423,0:9:11:32.500

> In the vcf it is said to have an allele-count of 0 whereas in the mapping I can clearly see at least 6 reads supporting the variant. Has this to do with some base-quality filter? 

> Thanks again! 
> //Mathias Johansson

From Don Freed: 2018-08-09

> Hi Mathias,
>  
> No problem. I’ll try my best to answer your questions now, since it is typically easier while I have all of the documentation in front of me. Any questions that you still have we can address during the call. 7-9 AM (PDT; 4-6 PM CEST/UTC +2) next Tuesday the 14th works for me. What time would work best for you? I’ll invite Brendan to the call as well.
>  
> There are three filters to remove germline variants that have reads in the matched normal sample. “germline_risk” is set if the variant is present at a dbSNP site and the NLOD is low. “normal_LOD” is set if the NLOD is low, regardless if the site is present in dbSNP or not. “alt_allele_in_normal” is set if the number of reads supporting the alternate allele in the normal sample is above some threshold and if their base-quality score is sufficiently high. Importantly, for “germline_risk” and “normal_LOD” the NLOD may be too low due to low coverage in the tumor sample (even if no reads support the variant in the normal sample).
>  
> The interpretation of these filters really depends on your experimental setup. If you have some contamination of tumor variants into the normal sample or (less likely) the somatic mutation occurred early enough in development to also be present in your normal sample, then “alt_allele_in_normal” may be set for real somatic variants.
>  
> The “germline_risk” filter is set based on the “--min_dbsnp_normal_lod” parameter and the calculated NLOD. The NLOD calculation is outlined in the methods section of the original MuTect paper: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3833702/.
>  
> The assembly process actually does include some realignment of the sequencing reads. The sequencing reads are aligned to the assembled haplotypes and the assembled haplotypes are aligned back to the reference genome, potentially changing the representation of those reads.
>  
> For testing the effect of a ReadPosEndDistPS filter, I would just plot known TP and FP variants on an ROC-style figure. Ideally, there will be some filter value that you can set to remove a substantial number of FPs without impacting TPs too significantly, but it is hard to estimate how feasible this is without looking at the data.
>  
> For the missed variant, I would be happy to take a look, but it appears that you attached the wrong files. The files you sent contains reads from the region 4:71346171-71348171.
>  
> Thanks,
> Don


From Don Freed: 2018-08-17

Section of mail only:

> The other item that I wanted to follow-up on was the “normal_LOD”. I talked with our engineering team and my earlier understanding of “normal_LOD” was incorrect. If the NLOD is below some threshold (set with --min_normal_lod), the “germline_risk” filter will be set. If the variant is at a dbSNP site, the threshold for the NLOD filter will be increased (to be certain germline variants are not called) up to --min_dbsnp_normal_lod, again setting “germline_risk” if NLOD is below the threshold. As I mentioned on the call, NLOD is a more rigorous method of assessing the probability that the site is a germline variant, so you may want to only use the “germline_risk” filter to remove germline sites while ignoring the “alt_allele_in_normal” filter, which behaves similarly to a hard-filter. You can then tune your desired sensitivity/specificity with the --min_normal_lod and --min_dbsnp_normal_lod parameters.


* 2019-01-29 Mailthread (Question regarding low_t_alt_frac (TNscope))

From Mathias: 

> Hi Don! 

> Been a long time. Please feel free to send me along if you have a different channel now to handle these types of issues, I’m going to you simply out of routine : )

> I have a variant (described below) which has an allele frequency of 0.012 and which I called with TNscope using —min_tumor_alllele_frac set to 0.01. And I’m surprised to find that it was filtered out as “low_t_alt_frac”. 
> I was under the impression that --min-tumor-allele-frac was directly connected to the filter “low_t_alt_frac” but it appears that I’m confused. Could you clarify this for me? 

> Also, the parameter --min-tumor-allele-frac does not exist in the manual or in the help output from the algorithm. Someone mentioned in an earlier email that these are parameters that are more in use by engineers internally to test things out, but would it be possible to share these with me? 

> Variant:

> MT
> 12705
> rs2854122
> C
> T
> 1091.41
> low_t_alt_frac	
> DB;ECNT=2;FS=0.000;HCNT=27;MAX_ED=21;MIN_ED=21;NLOD=0.00;NLODF=0.00;SOR=0.920;TLOD=111.14	GT:AD:AF:AFDP:ALTHC:ALT_F1R2:ALT_F2R1:BaseQRankSumPS:ClippingRankSumPS:DPHC:FOXOG:MQRankSumPS:NBQPS:PGT:PID:QSS:REF_F1R2:REF_F2R1:ReadPosEndDistPS:ReadPosRankSumPS	0/1:4750,59:0.012:4442:59:38:21:4.259:0.000:4844:0.356:0.000:31.084:0|1:12684_G_A:145855,1815:2426:2324:37.510:-2.256

> Settings:
> -r /tmp/sentieon_GSU672_1548664428/sentieon_hg19_ref/hs37d5.fa
> -i /tmp/sentieon_GSU672_1548664428/bamfiles/GSU672_RECAL.bam
> --algo TNscope
> --tumor_sample GSU672
> --dbsnp /tmp/sentieon_GSU672_1548664428/references/dbsnp_138.b37.vcf.gz
> --min_tumor_allele_frac 0,01
> --min_init_normal_lod 2,0
> --normal_contamination_frac 0,1
> --min_normal_lod 4,0
> --min_init_tumor_lod 2,0
> --min_tumor_lod 2,5 
> /tmp/sentieon_GSU672_1548664428/vcfs/GSU672_TNscope_tumoronly.vcf”


> Thank you!
> //Mathias

From Mathias...again, same day:

> Another question. Which I was about to ask but thought I figured out the solution to while I was typing it out, and which now didn’t end up working.
> We have a client that’s interested in germline variants in autosomal and sex-chromosomes and low frequency variants in the mitochondria and I’ve had some difficulty figuring out how to efficiently solve this problem.
> What I’m doing now is do variantcalling twice on the same bamfile, once with DNAscope and once with TNscope and then replacing the mitochondrial calls from DNAscope with the tumor calls. This is pretty inefficient though as I haven’t figured out how to limit the TNscope variantcalling to only the mitochondrial regions so I’m doing a whole lot of unnecessary computation. What I tried recently was to submit a mitochondrial only reference to TNscope but as the bamfile was mapped to the whole genome TNscope just printed out a whole of these messages "Error: Contig 1 from the bam files is not present in the reference Error: Contig 2 from the bam files is not present in the reference Error: Contig 3 from the bam files is not present in the reference” and exited.

> Do you have any advice on this?

> Thanks again!
> //Mathias

From Don: 2019-01-29
> Hi Mathias,
>  
> I hope that you are doing well in 2019! Yes, please send me any questions that you have. If I cannot answer them I’ll route them to the appropriate member of our team.
>  
> Sorry for the confusion on TNscope. “--min_tumor_allele_frac” controls the minimum allele fraction during the active region detection stage of the algorithm. We change that parameter when we run TNscope with the model to output more variants for the model to process. The “low_t_alt_frac” filter is connected to another hidden parameter, “--filter_t_alt_frac”, which is set to 0.015 by default, which is why the variant you sent is being filtered.
>  
> Please see attached for a PowerPoint our applications team has developed on TNscope that provides more information on TNscope’s hidden parameters as well as more information on how TNscope works.
>  
> For splitting out the mitochondrial variant calling from the autosomes and sex chromosomes, you can use the interval option in our tools to run DNAscope can be run on chromosomes 1-22, X, and Y, and TNscope on the MT contig. Here’s some example usage:
> sentieon driver -r reference.fa -i sample_deduped.bam … --interval 1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,X,Y --algo DNAscope …
>  
> sentieon driver -r reference.fa -i sample_deduped.bam … --interval MT --algo TNscope …
> As you can see, the interval option will accept a comma-separated list of contig names, so you can use the same input file in DNAscope and TNscope.
>  
> I hope that this information is helpful! Please let me know if you have any other questions.
>  
> Thanks,
> Don

* 2019-02-21 Mailthread (DNAscope machine learning model (PCR-free / Realignment)

From Mathias:

> Hi Don, hope you’re well!

> It has recently come to my attention that some of the WGS-samples that we have analysed here have been PCR-free and which I have analysed with DNAscope + the machine learning model with the default —pcr_indel_model HOSTILE setting. 
> In addition to this I have also used realigned bamfiles as input to DNAscope + Machine learning model filtering, which is something I’ve only recently learned is suboptimal (according to: https://support.sentieon.com/appnotes/dnascope_ml/).
> How worried should I be about the quality of the analysis given these missteps?

> We have still validated the analysis against locally sequenced Coriell-samples (NA12878 /NA12877) and in at least the Confident-regions of these samples the results are looking great. 

> Thank you! 
> //Mathias


> Oh, and the locally sequenced coriell-samples that we validated against were PCR-amplified. So I’m completely in the dark about the effects of the wrongly applied —pcr_indel_model HOSTILE on PCR-free samples.

> //Mathias

From Don: 

> Hi Mathias,
>  
> It’s nice to hear from you! I hope that you are doing well. Apologies for the confusion here.
>  
> The DNAscope machine learning model is under active development and we’ve released a new model which you can download from our ftp site, ftp://ftp.sentieon.com/download/SentieonDNAscopeModelBeta0.3.model. Our application note (https://support.sentieon.com/appnotes/dnascope_ml/) has recommendations for this newer model, version Beta0.3. In this version of the model, we do not recommend running either realignment or BQSR, the only required preprocessing steps are alignment and duplicate marking. For the version Beta0.2 that you have been using, we do recommend running alignment, duplicate marking and realignment, as that is the pipeline that was used to process the model’s training data. In any case, our preliminary testing has shown that the effect of realignment is very minor, so it would not matter too much, even if you did not follow our recommendations here.
>  
> The default “--pcr_indel_model” setting in DNAscope is “conservative”, which is not as severe as the HOSTILE setting. Setting “--pcr_indel_model hostile” will significantly impact the results by greatly reducing the number of variant candidates that are produced by DNAscope. On PCR-free data, setting “--pcr_indel_model none” will result in an improvement in overall accuracy, but the effect is minor (in the fourth decimal place), so it is probably not worth it to reprocess any data that you have analyzed with the default “--pcr_indel_model conservative” setting. If you did manually set “--pcr_indel_model hostile”, you may want to consider re-analyzing the data.
>  
> Please let me know if you have any other questions.
>  
> Thanks,
> Don

From Mathias:

> Hi,

> I see! Then I am less worried. I misspoke earlier, the default value for —pcr_indel_model wasn’t HOSTILE but conservative which is what we’ve been using. 
> Interested to see the results with the new model.

> I’ve got a question now on a completely different topic. The WgsMetricsAlgo. Do you know which regions are included in the coverage analysis in this algorithm? I am simply inputting the reference genome and the bamfile with default settings. Are regions “unmappable” regions of the genome included in the coverage analysis, such as centromeres and unassembled gaps and things like that? Bases that are denoted as “N”. Or is the algorithm ignoring these bases?

> Kind regards
> //Mathias


From Don:

> Hi Mathias,
>  
> Great. The Beta0.3 model should provide very similar results to the Beta0.2 model. Really the only difference is that the Beta0.2 model is designed to be used with the realigned BAM while the Beat0.3 model designed to be used with the deduped bam (without realignment).
>  
> Our WgsMetricsAlgo is designed to match Picard’s CollectWgsMetrics. Therefore, most of the documentation of Picard’s CollectWgsMetrics also applies to our tools. You can find an extended description of the output fields here: https://broadinstitute.github.io/picard/picard-metric-definitions.html#CollectWgsMetrics.WgsMetrics.
>  
> The “GENOME_TERRITORY” is defined as the number of non-N bases in the reference genome. MEAN_COVERAGE, SD_COVERAGE, etc. are all measured across these “non-N” regions.
>  
> Best regards,
> Don

* 2019-03-25 Mailthread (TNscope Germline Risk)

From Mathias:

> Hi Don!


> I’m in the process of performing a more thorough validation of TNscope for tumor / normal analysis. We’re using Bamsurgeon for this, generating an in silico tumor on the coriell samples 77 and 78.
> And there are some things that confuse me. 

> These were the settings used in TNscope in this case:
> --dbsnp /tmp/sentieon_NA12877_tumorsurgeon_1553415330/references/dbsnp_138.b37.vcf.gz --min_init_normal_lod 0,5 --min_normal_lod 1,0 --min_init_tumor_lod 1,0 --min_tumor_lod
>  3 --normal_contamination_frac 0,15
> as well as the model:
> --algo TNModelApply -m /tmp/sentieon_NA12877_tumorsurgeon_1553415330/Sentieon_GiAB_201711.model

> The evaluation of the variantcalling against the bamsurgeon truthset was also further restricted to confidence-regions of the coriell sample. In this case NA12877
> With these settings I’m getting the following results:
> True-pos-call	False-pos	False-neg	Precision	Sensitivity
> 898	1595	23	36,02%	97,50%

> And all of these False negatives are actually called but filtered away. Most of them with the “Germline Risk” filter. 
> I have attached these variants in this mail with the stats from my TNscope calls.

> A lot of these “Germline Risk” filters don’t make sense to me. From my understanding this filter was set when the NLOD of a variant was beneath the threshold of " —min_normal_lod” which in this case was set to 1. Yet most of these false negatives had a NLOD above this value (as you can see in the attached excelfile).


> As a less specific question I am also confused as to how some of these variants get such a low NLOD score. I’m honestly unsure exactly what the NLOD parameter means,
>  so if you could explain that to me that would be greatly appreciated. My suspicion was that it was the likelihood that the tumor variant does not exist in the normal sample, either based on the normal having poor coverage in the variantposition or representation
>  of the tumor variant in the normal sample. But in all of the case of all of the variants that I have manually investigated in IGV I’ve seen no reason to suspect that the variant might be a germline variant, either due to representation of the tumor-variant
>  in the normal sample, or based on low coverage of the normal sample at that position.
> An example is in the screenshot from IGV below of the normal (top) and tumor (bottom) and spiked in tumor variant indicated. 
> Variant in the excel-file:
> 6	31661013	SNV	C	T




> Screenshot 2019-03-25 at 16.58.09.png




> Main question: What I’m in principle asking about is why my variants are filtered out as “Germline risk” and do you have any advice on how I could fix this?




> How the in silico tumorsample have been generated:
> So we have NA12878 and NA12877 sequenced as two replicates at 30-40x coverage. These replicates we merge and run on Bamsurgeon to generate 1000 SNVs and 50 InDels at positions overlapping Refseq genes, and then we use this Bamfile as a tumor and one of the replicates as a normal sample into TNscope.

> Normal Bamfile: Deduped —> Realigned —> BaseRecal
> Tumor Bamfile: —> Right from Bamsurgeon —> BaseRecal 
> Realigning bamsurgeon-bamfile: I have realized that I should probably realign the Bamsurgeon bamfile as well. Most of the bamfile is realigned already, as it comes from two merged bamfiles already which were independently mapped, deduped and realigned but when bamsurgeon spikes in variants it extracts reads overlapping the position, modifies them and then re-maps them using BWA mem, a process wherein they would lose any realignment that may have been done in that region.

> Thank you! 
> //Mathias 


From Don:

> Hi Mathias,
>  
> Some of these false-negative cases are annotated as being at dbSNP sites. At dbSNP sites, TNscope will use the parameter “--min_dbsnp_normal_lod” to determine the NLOD cutoff, with a default setting of 5.5. So, it is somewhat expected that some of your false-negatives may have the “germline_risk” filter at dbSNP sites.
>  
> Outside of the dbSNP sites, it is unexpected to see variants filtered with “germline_risk” when they have such a high NLOD. Would it be possible for you to send me a small example BAM from the tumor and normal samples so that I can work with our engineering team to replicate your issue?
>  
> NLOD was originally defined in the MuTect1 paper (https://www.nature.com/articles/nbt.2514#methods) and is very similar in TNscope. In the MuTect1 paper methods section, NLOD is written as LODN. NLOD is essentially the log odds of the consistency of the data with no germline variant over the consistency of the data with a germline variant. If sequence coverage is low or some sequencing reads in the normal sample support the alternate allele, then NLOD will be low.
>  
> Best regards,
> Don

From Don (after some data was submitted):

> Hi Mathias,
>  
> Thanks for your help here.
>  
> I looked over the data you sent with one of our engineers. This case is somewhat artificial in that the same reads appear in the tumor and normal samples. Our tools expect to find unique read-ids in the tumor and normal samples, so they are effectively ignoring the reads in the normal sample for some calculations. Could you try to make the read-ids in the tumor sample distinct from the read-ids in the normal sample and run TNscope again? The BAM files you sent contain only one site, but making the read group IDs at this site unique significantly boosts the NLOD.
>  
> Also, I’ve noticed that the commands you sent use the European convention of using a comma as a decimal separator. Our tools will not recognize this convention, so you should follow the American convention of using a period “.” as a decimal separator. For example, if you want to specify 1/2, please use “0.5” rather than “0,5” as our tools will truncate the string at any unrecognized character causing “0,5” to be interpreted as 0.
>  
> Best regards,
> Don

Don again:

> Hi Mathias,
>  
> Just checking in here. Did modifying the read-ids solve this issue?
>  
> Thanks,
> Don

From Mathias:

> Hi,

> Yes I believe it did. We simply used a third replicate of the same sample as a normal and the results are definitely improving.
> Right now I’m getting:

> True-pos-call	False-pos	False-neg	Precision	Sensitivity
> SNVs+InDels	8708	1895	103	0,8213	0,9883

> With these settings: --min_init_normal_lod 0.5 --min_normal_lod 1.0 --min_init_tumor_lod 1.0 --min_tumor_lod 8 --normal_contamination_frac 0.15
> And by: 
> * adding a new filter LowQual to every variant with a qual below 20. (gives me 37 extra false negatives but removes false positives in the thousands)
> * removing the triallelic site filter
> * adding a second new filter STR_region to variants within Short Tandom Repeats

> Is this the type of results you would expect? The fraction of Indels to SNVs is around 1/100. So a total of 85 indels and around 8700 SNVs. 
>  
> I have a different question. We’re very happy with the sensitivity and precision results we’re getting with DNAscope but I’ve seen something in the VCF that confuses me.
> Conventionally allele-counts and depths are in the VCF-fields:
> ##FORMAT=<ID=AD,Number=.,Type=Integer,Description="Allelic depths for the ref and alt alleles in the order listed">
> ##FORMAT=<ID=DP,Number=1,Type=Integer,Description="Read depth”>
> Which is also how it is described in the header of the DNAscope VCF. However I’ve seen variants that have been called with an allele count and coverage of 0 (in the VCF) while it’s clear from the mapping that there are three reads supporting the variant, and that these have been used by DNAscope to call the variant. Why are these reads not included in the VCF? 

> 1	3216806	rs55920867	G	A	28.6	PASS	AC=2;AF=1;AN=2;DB;DP=0;Entropy=0.26;ExcessHet=3.0103;FS=0;MLEAC=2;MLEAF=1;ML_PROB=0.11;MQ=0;SOR=0.693;UDP=3	GT:AD:DP:GQ:PGT:PID:PL	1/1:0,0:0:3:0|1:3216806_G_A:45,3,0
> I can see in the UDP (##INFO=<ID=UDP,Number=1,Type=Integer,Description="Unfiltered depth across samples”>) that these reads are included, but are filtered away for some reason, yet they are still counted in the variant-calling…which seems inconsistent. I’d either not call the variant at all because the reads are unreliable (?) or I’d want to call the variant and have the reads represented in the count and depth, because these stats can be important for upstream filtration and these are generally the fields that variant-interpretation tools use to extract this information from. 

> Could you please explain what’s going on here?

> Thank you & have a nice weekend! 
> //Mathias

From Don:

> Hi Mathias,
>  
> Apologies for my delayed response here. I hope that you had a nice weekend!
>  
> I am glad that the third replicate shows improving accuracy for TNscope. Unfortunately, I am not very familiar with the test data that you are using for your TNscope analysis, so I do not have any strong expectations for the performance of TNscope, although a sensitivity of 98.8 seems to be quite good.
>  
>  
> For this DNAscope case, the reads are not included in the AD and DP annotations due to the filters that are applied to the reads. The variant calling algorithm is quite complex and uses various thresholds at different stages. For example, DP is calculated directly from the filtered raw read pileup before local assembly and PairHMM. These reads may be later used during local assembly and PariHMM if they pass another set of filters, but they cause the DP annotation to be 0.
>  
> In the example you have, we know that some of the reads that were filtered during the DP calculation were used during the later variant calling stages, otherwise the variant would have no support and would not have been called. DNAscope uses this evidence to call a variant at this site with a relatively low QUAL. Similarly, the DNAscope model makes the call as there is some evidence for the variant at this site.
>  
> To look into this more, you can run DNAscope with the “--bam_output” option to output a BAM files of the reads after PairHMM realignment. The alignments provided by --bam_output are quite similar to what is seen by the variant caller when it makes its final variant call.
>  
> There are probably a low number of PASS variants that are called with a DP of 0, but if these cases are problematic, you might consider supplementing the DNAscope model output with a hard filter on DP to remove very low DP sites.
>  
> Best regards,
> Don

From Mathias:

> Hi! 

> Thanks for the answers :)

> I got another question. When running “dedup” on samples that were prepared using a PCR-free protocol we’re getting a larger percentage of duplicates compared to samples that we’re prepared with a PCR-protocol. 
> Since we’re sequencing these samples on a NovaSeq there shouldn’t be an issue with optical duplicates either, and so I realize we shouldn’t be running “dedup” on these PCR-free samples at all. But still having done it and seeing these numbers I’m curious as to why it APPEARS like there’s more duplicates in the PCR-free samples in comparison to the PCR-prepared samples (6-8% duplicates in PCR-prepared samples, and 15-20% duplicates in PCR-free samples).

> command:
> $SENTIEON_INSTALL_DIR/sentieon driver -t $NUMBERTHREADS $BAMLIST --algo LocusCollector --fun score_info $TMPDIR/reports/${SAMPLE}_SCORE_TXT &>> ${MLOG}_$FUNC
> $SENTIEON_INSTALL_DIR/sentieon driver -t $NUMBERTHREADS $BAMLIST --algo Dedup --rmdup --score_info $TMPDIR/reports/${SAMPLE}_SCORE_TXT --metrics $TMPDIR/reports/${SAMPLE}_DEDUP_METRIC_TXT $TMPDIR/bamfiles/${SAMPLE}_DEDUP_BAM.bam &>> ${MLOG}_$FUNC

> BAMLIST = “-i sorted_bam1.bam -i sorted_bam2.bam -i sorted_bam3.bam” (if 3 sets of fastq-pairs)

> Is this something you’ve seen before? Does it make sense in any way? 

> Thanks again! 
> //Mathias

From Don:

> Hi Mathias,
>  
> I have not seen this before.
>  
> The duplicate marking algorithm that is used by our LocusCollector and Dedup tools (which is identical to Picard’s duplicate marking algorithm) is quite simple. It checks if the multiple read pairs have a matching chromosome, position and CIGAR string. If that is the case, the pair with the highest overall base quality is designated as the primary read while other matching read pairs are marked as duplicates.
>  
> It might be possible that some fraction of the reads have the same sequence due to a sequencing or library preparation error. For example, we have seen a large number of poly-G reads before in some NovaSeq samples. If that is the case, many of these problematic reads could share an alignment and be marked as duplicates by our tools. To test this idea, you could count the fraction of duplicate reads in bins of some size (say 50kb) across the genome. Problematic reads are likely to be over-represented in some bins.
>  
> Thanks,
> Don

* 2020-03-25 Mailthread (TNscope question, normal reads when overlapping variants)

> Hi Don!

> Mathias here from Clinical Genomics Gothenburg. I’m in the process of evaluating the quality of our TNscope analysis again.
> This time we’re mixing different coriell-samples with high quality germline truthsets together to different extends to get a more accurate estimation on our ability to detect variants at different allele-fractions in the tumor.
> To illustrate the setup, these are the artifical tumor-samples created, combined in the TNscope call with a 30x of the normalsample to create the expected range of “tumor variant frequencies” in the middle based on whether the variant was heterozygous or homozygous in NA12878.
> heterozyg	homozyg	
> TumorX (NA12878)	lower range	upper range	
> NormalX (NA12877)
> 18	0,1	0,2	72
> 27	0,15	0,3	63
> 36	0,2	0,4	54
> 45	0,25	0,5	45
> 54	0,3	0,6	36
> 63	0,35	0,7	27
> 72	0,4	0,8	18
> 81	0,45	0,9	9

> Anyway, I have noticed that we’re getting quite a few false negatives due to the germline_risk filter being set — but not due to the variant being present in the normal, but due to low coverage in the normal and the resulting uncertainty in whether or not the tumorvariant is a germlinevariant or not. But the normal-coverage recorded in the VCF does not reflect the coverage in the normal-bamfile but the reads seem to be ignored when there is an overlapping but different indel in the normal.
> For instance, the IGV screenshot below displays such a false negative that was filtered out with germline risk due to a low NLOD-score, and this is the VCF row.

> 1       88785726        .       CTG     C       2.57    germline_risk   ECNT=1;FS=0;HCNT=1;MAX_ED=.;MIN_ED=.;ML_PROB=0.97;NLOD=1.91;NLODF=4.7;PV=0.0045;PV2=0.0248;RPA=17,16;RU=TG;SOR=0.616;STR;TLOD=237.34    GT:AD:AF:AFDP:ALTHC:ALT_F1R2:ALT_F2R1:BaseQRankSumPS:ClippingRankSumPS:DPHC:FOXOG:MQRankSumPS:NBQPS:QSS:REF_F1R2:REF_F2R1:ReadPosEndDistPS:ReadPosRankSumPS     0/1:26,34:0.887:62:34:17:17:-0.088:0:58:.:0:30.264:705,1023:17:6:46.018:0.571   0/0:9,0:0:9:0:0:0:.:.:1:.:.:.:0,0:0:0:.:.

> The original NA12877 contains an indel at the same position as NA12878 contains a deletion. When in this case the mix of 81X NA12878+9X NA12877 is used as a tumor together with a 30x NA12877 normal, all the reads containing the insertion seems to be ignored in the normal, bringing the coverage down to a level which reduces the NLOD to such a degree that the germline_risk filter is set even though there should be sufficient coverage in the normal and 0 reads containing the deletion, to be quite sure that it is a tumor-variant.

> Is this something you’ve seen before? And do you have any recommendations about how to proceed? 

> Kind regards
> //Mathias

From Don:

> Hi Mathias,
>  
> I discussed your case with our engineering team, and your results are somewhat expected. NLOD is calculated by comparing the candidate variant allele to the reference allele across the tumor and normal samples. As you mention, since the normal sample has no reads supporting the reference allele, the variant has a low NLOD.
>  
> Thankfully, this will only be an issue at tri-allelic sites where the normal sample is homozygous for a variant allele that is different from the variant in the tumor sample. Sites that meet this criteria are a relatively small fraction of total sites in the Human genome and almost all of these will be at STR sites. As a workaround, you may want to remove the “germline_risk” filter at STR sites where coverage in normal sample (as calculated from the sum of the FORMAT/AD) is less than 50% (or so) of the average coverage across the normal sample.
>  
> Best regards,
> Don

 * 2020-05-27 Mailthread? (TNscope question, trim_soft_clip option not working?)

> Hi Don!

> We recently received some exome-data of a tumor-sample to pair with a normal WGS-sample which I ran through our standard wgs T/N pipeline using TNscope for somatic SNV+InDel calling.
> There were many, many more variants in this T/N matched sample than usual, 416317 compared to around 4000 usually.

> I dug into the matter and believe to have found the main culprit being an uncommon amount of shorter fragments which have been read-through sequenced, and adapter-sequences or flow-cell-binding DNAfragments being used in the variantcalling. I believed however that this would not occur if you supplied the argument:  —trim_soft_clip to the TNscope algorithm.

> These are my settings: --min_init_normal_lod 0,5 --min_normal_lod 2,0 --min_init_tumor_lod 1,0 --min_tumor_lod 2,8 --trim_soft_clip

> I’ve attached bamfiles of the below region 


> Variant example:
> 1 982884
> . T
> C 6.08
> PASS ECNT=9;FS=0;HCNT=26;MAX_ED=161;MIN_ED=3;ML_PROB=0.52;NLOD=13.96;NLODF=4.51;PV=0.1845;PV2=0.2146;SOR=1.111;TLOD=2.49
> GT:AD:AF:AFDP:ALTHC:ALT_F1R2:ALT_F2R1:BaseQRankSumPS:ClippingRankSumPS:DPHC:FOXOG:MQRankSumPS:NBQPS:QSS:REF_F1R2:REF_F2R1:ReadPosEndDistPS:ReadPosRankSumPS
> 0/1:311,11:0.04:277:10:6:5:-4.765:0:319:0.545:0:25.663:9415,235:154:157:24.075:-4.965
> 0/0:47,0:0:47:0:0:0:.:.:47:.:.:.:1402,0:30:17:35

> Screenshot from IGV:





> VCF info from header:

> ##SentieonCommandLine.TNModelApply=<ID=TNModelApply,Version="sentieon-genomics-201911",Date="2020-05-07T00:17:55Z",CommandLine="/apps/bio/software/Sentieon/sentieon-genomics-201911/libexec/driver -t 20 -r /apps/bio/software/Senteion/reference_sets/new/hs37d5.fa --algo TNModelApply -m /apps/bio/repos/wgs_somatic/databases/sentieonfiles/Sentieon_GiAB_201711.model -v tumor/tnscope/ENB002_TNscope_tn.vcf tumor/tnscope/ENB002_TNscope_tn_ML.vcf">
> ##SentieonCommandLine.TNscope=<ID=TNscope,Version="sentieon-genomics-201911",Date="2020-05-05T13:18:37Z",CommandLine="/apps/bio/software/Sentieon/sentieon-genomics-201911/libexec/driver -t 40 -r /apps/bio/software/Senteion/reference_sets/new/hs37d5.fa -i tumor/realign/ENB002_REALIGNED.bam -q tumor/recal/ENB002_RECAL_DATA.TABLE -i normal/realign/WNB141N_REALIGNED.bam -q normal/recal/WNB141N_RECAL_DATA.TABLE --algo TNscope --tumor_sample ENB002 --normal_sample WNB141N --min_init_normal_lod 0,5 --min_normal_lod 2,0 --min_init_tumor_lod 1,0 --min_tumor_lod 2,8 --trim_soft_clip tumor/tnscope/ENB002_TNscope_tn.vcf">
> ##reference=file:///apps/bio/software/Senteion/reference_sets/new/hs37d5.fa
> ##bcftools_filterVersion=1.9+htslib-1.9
> ##bcftools_filterCommand=filter -s LowQual -e 'QUAL < 1' -m + tumor/tnscope/ENB002_TNscope_tn_ML.vcf; Date=Thu May  7 02:19:11 2020
> ##bcftools_annotateVersion=1.9+htslib-1.9
> ##bcftools_annotateCommand=annotate -x FILTER/triallelic_site tumor/tnscope/ENB002_TNscope_tn_ML_lowqual1.vcf; Date=Thu May  7 02:19:30 2020
> ##bcftools_annotateCommand=annotate -x FILTER/alt_allele_in_normal tumor/tnscope/ENB002_TNscope_tn_ML_triallelic2.vcf; Date=Thu May  7 02:19:49 2020
> ##bcftools_filterCommand=filter -s uncertainAF -e 'FORMAT/AF[0]<0.045 && FORMAT/AD[0:1]<4' -m + tumor/tnscope/ENB002_TNscope_tn_ML_altalleleinnormal4.vcf; Date=Thu May  7 02:20:08 2020
> ##bcftools_filterCommand=filter -s likely_artifact -e 'FORMAT/AF[0]<0.1 && FORMAT/AD[1:1]>1' -m + tumor/tnscope/ENB002_TNscope_tn_ML_uncertainaf6.vcf; Date=Thu May  7 02:20:27 2020
> ##CL=vcffilter --include-bed=/apps/bio/repos/wgs_somatic/databases/mt_chrrenamed_refseq_20190301_ncbiRefSeq_expanded_3000bases.bed --output=tumor/tnscope/ENB002_somatic_refseq3kfilt.vcf --input=tumor/tnscope/ENB002_somatic.vcf
> ##bcftools_filterCommand=ffilter -i FILTER="PASS" ENB002_somatic_refseq3kfilt_T.vcf

No reply :( Maybe this is somehow due to the assembly again...

* 2020-06-02 Mailthread (HG38 ML models DNAscope and TNcsope)

From Mathias:

> Hi Don!

> Hope you’re well :)

> We’re considering finally switching over to hg38 and since we’re using the ML models for TNscope and DNAscope I’m wondering if these are available for the hg38 reference as well? 
> TNscope: Sentieon_GiAB_201711.model
> DNAscope: SentieonDNAscopeModelBeta0.5.model

> Thank you! 

From Don:

> Hi Mathias,

> The models are not dependent on the reference genome, so they should be OK to use with both hg19/b37 and hg38.

> Best regards,
> Don

* 2020-09-18 Mailthreads (TNscope twi-allelic site, aggregating AD?)

> Hi!

> I know we have a separate mail-thread going regarding the latest sentieon version and the segmentation-error we are receiving. I haven’t had time to get to looking for the logfiles yet but thanks for looking into it!

> A clinician detected something else though when analysing a VCF in variant-interpretation tool called using TNscope, which is what I want to ask about here. 

> Background: We’ve been running DNAscope for the regular chromosomes, and TNscope for the Mitochondrial genome to catch lower frequency variants, which we later merge into one VCF.

> When analysing a mitochondrial variant she observed some discrepancy with the allele-depth reported in the variant-interpretation tool and what the bamfile showed in IGV. The variant was reported to be in a region with a total coverage of about 9k reads whereas the bamfile only showed about 5k reads in total.

> When she brought this to my attention I checked the VCF and saw that there were 2 reported alleles at the same position, and as expected they had the triallelic_site filter. What was strange to me was that the second variant had an AD even greater than the variant of interest, of about 5k reads, when in the bamfile it appears to exist on only about 30 reads. It seems to me that the AD from the first allele is somehow added to the second. In the variant interpretation software this is then summed up for a total coverage of 9k, and both variants are given a frequency of about 50%.

> I have attached all MT-calls as well as the specific region in the bamfile in the mail.
> The settings to TNscope are as follows:
> --filter_t_alt_frac 0.01 --min_tumor_allele_frac 0,01 --min_init_normal_lod 2,0 --normal_contamination_frac 0,1 --min_normal_lod 2,0 --min_init_tumor_lod 2,0 --min_tumor_lod 2,5


> As always, thanks for your help!
> Have a nice weekend!

> //Mathias

From Don:

> Hi Mathias,
>  
> I hope that you had a nice weekend!
>  
> Thank you for sending us the logfile and alignments here, with these data we are able to get a clear picture of what is happening at this locus.
>  
> For each alternate allele, TNscope calculates the read support for the alternate allele vs. the reference allele. This is done for each alternate allele independently, so reads with good matching to the ‘G’ allele are also considered in the comparison of the ‘T’ allele vs. the reference genome. Due to the upstream SNV, nearly all of the reads at this site match the alternate allele better than the reference allele for both of the alternate alleles, even though few reads directly support the ‘T’ allele, causing the ‘T’ allele to have a high ‘AD’ value.
>  
> We are aware of this issue and know that this behavior might be unintuitive. We have plans to improve TNscope’s behavior at these sites in the future.
>  
> Best regards,
> Don