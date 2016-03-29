# F11. 

** Added by Zam: currently I'm a bit confused about the results of this as they are not internally consistent. Failed to write new scripts over the weekend, getting them done now. **

We compared the results of 5 pipelines (CORTEX, nullarbor (bwa-mem + freebayes), COMPASS (stampy + samtools), PHE (?), PILON)  vs. the ["truth set"](https://github.com/iqbal-lab/eval_wgs_for_public_health/blob/master/sarah_curated_vcfallelicprimitives_repmasked.vcf) with [repetitive regions masked ](https://github.com/iqbal-lab/eval_wgs_for_public_health/blob/master/masks/NC_018143.2.regregions.txt). 

The analysis script can be found [here](https://github.com/iqbal-lab/eval_wgs_for_public_health/blob/master/results/F11/F11.ipynb). 

vcfallelicprimitives was run on each VCF file before comparison. 

    TP = True Positive Variant Call (same position and alleles as 'truth')
    FP = False Positive Variant Call (call made by method not in 'truth')
    TN = True Negative Variant Call (call not made by method, made by another method not in truth)
    FN = False Negative Variant Call (call in 'truth' not made by method)

Details of comparison of methods can be found [here](results/F11/compare-F11-38_col_format.tsv) and [here](results/F11/compare-F11-38_row_format.tsv). 

Summary of methods:


	[1] "CORTEX"

	 FN  FP  TN  TP 
	135  90 173 669 

	[1] "nullarbor"

	 FN  FP  TN  TP 
	 96 137 126 708 

	[1] "PHE"

	 FN  FP  TN  TP 
	 99 124 139 705 

	[1] "COMPASS"

	 FN  FP  TN  TP 
	104  29 234 700 

	[1] "PILON"

	 FN  FP  TN  TP 
	 98 226  38 705 
                

# F11. 

We compared the results of 5 pipelines (CORTEX, nullarbor (bwa-mem + freebayes), COMPASS (stampy + samtools), PHE (?), PILON)  vs. the ["truth set"](https://github.com/iqbal-lab/eval_wgs_for_public_health/blob/master/sarah_curated_vcfallelicprimitives_repmasked.vcf) with [repetitive regions masked ](https://github.com/iqbal-lab/eval_wgs_for_public_health/blob/master/masks/NC_018143.2.regregions.txt). 

The analysis script can be found [here](https://github.com/iqbal-lab/eval_wgs_for_public_health/blob/master/results/F11/F11.ipynb). 

vcfallelicprimitives was run on each VCF file before comparison. 

    TP = True Positive Variant Call (same position and alleles as 'truth')
    FP = False Positive Variant Call (call made by method not in 'truth')
    TN = True Negative Variant Call (call not made by method, made by another method not in truth)
    FN = False Negative Variant Call (call in 'truth' not made by method)

Details of comparison of methods can be found [here](results/F11/compare-F11-38_col_format.tsv) and [here](results/F11/compare-F11-38_row_format.tsv). 

Summary of methods:


	[1] "CORTEX"

	 FN  FP  TN  TP 
	135  90 173 669 

	[1] "nullarbor"

	 FN  FP  TN  TP 
	 96 137 126 708 

	[1] "PHE"

	 FN  FP  TN  TP 
	 99 124 139 705 

	[1] "COMPASS"

	 FN  FP  TN  TP 
	104  29 234 700 

	[1] "PILON"

	 FN  FP  TN  TP 
	 98 226  38 705 
                

There's still an outstanding issue of representation of variants. Several of these false calls are possibly real but are not being caught by this naiive analysis due to being represented differently in the VCF. 

Alternative analysis has been done for CORTEX by Zam:
> 
> 1. For each call in the VCF, get flank+refallele+flank, and make a read out of it.
> 
> 2. Do the same for the ALT
> 
> 3. Map these reads to the “truth” reference assembly - in this case F11
> 
> This way you totally avoid all the bullshit about coordinates and clustered variants etc etc - you just check if the predicted sequence is there or not
> 

This measure finds TP=764 for CORTEX. 

TODO - run this analysis for other methods following outline [here](https://github.com/iqbal-lab/eval_wgs_for_public_health/tree/master/scripts/f11/map_alleles_to_truth). *NB* : For a non-Cortex caller, you’ll need to cluster things that are too close to have their own flanks, impose the called genotypes, and make the “callfile”. 



Zam happy to analyse all callsets this way. Is it obvious for Mr where to find right ones ? 
Not sure it makes sense to use Oxford mask for f11 btw