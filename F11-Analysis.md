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
                

*out standing issues*
the results of this script aren't consistent with those of mapping flanks+alleles to the truth assembly (only tested for Cortex so far as far as Zam knows) - we need to get to the bottom of that. I don't believe vcfallelicprimitives works completely.
