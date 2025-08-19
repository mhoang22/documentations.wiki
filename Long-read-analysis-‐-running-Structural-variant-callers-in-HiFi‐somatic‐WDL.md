Important links:
+ main workflow: https://github.com/PacificBiosciences/HiFi-somatic-WDL/blob/main/hifisomatic.wdl 
+ structural variant task: https://github.com/PacificBiosciences/HiFi-somatic-WDL/blob/main/tasks/structural_variants.wdl 

The HiFi-Somatic-WDL employs 2 SV callers: Severus and Savana. 
By default, this workflow runs Severus, and skips prediction with Savana (Boolean run_savana = false).

## About Severus
Github: https://github.com/KolmogorovLab/Severus

### Input
Severus tool on github input list:
+ Required:
+ Highly recommended
+ For Tumor-only runs

Task Severus_sv in structural_variants.wdl input: 

`    File tumor_bam`
    `File tumor_bam_index`
    `File? normal_bam`
    `File? normal_bam_index`
    `File trf_bed`
    `File? phased_vcf`
    `File? PON_tsv`
    `String pname`
    `Int threads`
    `Int min_supp_reads`


`severus \`
      `--target-bam ~{tumor_bam} \`
      `~{"--control-bam " + normal_bam} \`
      `~{"--phasing-vcf " + phased_vcf} \`
      `~{"--PON " + PON_tsv} \`
      `--out-dir ~{pname + "_severus"} \`
      `-t ~{threads} \`
      `--vntr-bed ~{trf_bed} \`
      `--min-support ~{min_supp_reads} \`
      `--resolve-overlaps \`
      `--between-junction-ins \`
      `--single-bp`
The workflow HiFi-somatic-WDL requires trf_bed. 
Note: trf_bed is a file listing variable number of tandem repeats (vntr) of organism of interest. The object is trf_bed since one can run the tool TRF to create this vntr list.

=> I could do one of the followings:
+ touch a blank trf_bed
+ modify the workflow to make this input optional
+ or create a trf_bed for my (non-human) organism of interest.  

How to create trf_bed:
https://github.com/PacificBiosciences/pbbioconda/issues/233
1. Recommended: use pbsv findTandemRepeats 
`findTandemRepeats --merge <REF>.fa <REF>.trf.bed`
source: https://github.com/KolmogorovLab/Severus?tab=readme-ov-file#generating-vntr-annotation
source: https://github.com/PacificBiosciences/pbsv/tree/master/annotations
Question: what is the ref.fa used here? Can I use the ensembl dna fa as input? In the human version, they seems to use 1000genome fasta  https://ftp-trace.ncbi.nih.gov/1000genomes/ftp/technical/reference/phase2_reference_assembly_sequence/hs37d5.fa.gz . 
2. run the tool TRF
https://github.com/Benson-Genomics-Lab/TRF  
Question: does this directly give me the bed file required by Severus?
The output mentioned on github is a repeat table file (html) and an alignment file. 
3. use TRFD public database
source: https://pmc.ncbi.nlm.nih.gov/articles/PMC1781109/ 
Problem: link to this public database is broken : https://tandem.bu.edu/cgi-bin/trdb/trdb.exe.


