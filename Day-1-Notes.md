**General**:
* Large datasets somewhat slow to download
* NC_000962.2 should be our reference for all tasks EXCEPT the F11 task - use NC_018143.2 (Broad H37Rv reference used in Pilon paper)
* Masking ranges (two files, one based on annotation, one based on nucmer) added to Slack and to github - these are from https://gph.niid.go.jp/tgs-tb/ and the paper at http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0142951

**Jenn**:
* BWA mem of contamination dataset against NC_000962.2 and NC_000962.3 (bwa mem, samtools view, samtools sort, samtools index), BWA 0.7.12-r1039, samtools 1.3
* Pilon (v.1.15) to correct BWA mapping for both NC_000962.2 and NC_000962.3, generate .fasta and .vcf for each

**Phelim**
* Downloaded and run CORTEX on lab contam samples

**Damion**
* Downloaded F11 reference and 3 read sets and ran nullarbor on them on SALK, report shows 3 isolates > 700 SNPs from reference.  Downloaded lab_contamination set, nullarbor running on that.