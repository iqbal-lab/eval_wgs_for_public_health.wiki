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

## CORTEX
                 FN                  FP                  TN           TP 
                359                  85                  38           653
                 
                

## Nullabor

                 FN                  FP                 TN            TP
                259                  91                 32             754
                 
                
## PHE 
                 FN                  FP                  TN         TP
                226                  41                  82         787
                  
## Compass
                 FN                  FP                  TN          TP
                312                  28                  95          701
                

