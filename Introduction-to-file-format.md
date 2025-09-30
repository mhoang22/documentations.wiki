Files format we will explore today:

1. fastq
* honorable mention: sam, bam, cram
2. vcf
3. gtf/gff

***

Command you may have heard of:
`cat` : print file content to terminal
(eg. `cat file1.txt`)
(there are many other uses of `cat`: concat file, create new file, append to end of file, ...)

Command to use today (instead of `cat`):
* `less` : to view content (preferred, so we dont accidentally change content of the file
(to escape less, hit key Esc (escape))
* `head`: to print out the first few lines of the file (I prefer using this if Im afraid that the file is too big to be loaded with less)
* `zcat` : help view .gz file

# Part 1: fastq
* fastq file usually has sequencing reads sequence of your experiment
* Each entry in a FASTQ file consists of four lines.
1. Sequence Identifier : Begins with an '@' symbol, followed by a unique identifier for the read. 
2. Nucleotide Sequence : The actual DNA or RNA base sequence. 
3. Plus Line : A line beginning with a '+' symbol, often optionally repeating the sequence identifier from the first line. 
4. Quality Scores : A string of characters representing the Phred quality score for each nucleotide in the sequence. The length of this string must be the same as the nucleotide sequence. 

Example of fastq file and how to view it

```zcat /storage1/fs1/mgriffit/Active/natera/mouse_t3_model/instrument_data/illumina/rnaseq/LIB092408_22VJNCLT4_S204_L002_R1_001.fastq.gz|less```

(note the use of zcat and less)

Question: try to replace 'zcat' with 'cat'. Does the command run anymore?

`zcat /storage1/fs1/mgriffit/Active/natera/mouse_t3_model/instrument_data/illumina/rnaseq/LIB092408_22VJNCLT4_S204_L002_R1_001.fastq.gz|head -n 6`

Question: do you think each entry in a FASTQ actually consists of 4 lines?


Honorable mention: sam, bam, cram
* these file formats also hold sequence info. 
* SAM: Sequence Alignment Map
* BAM: Binary Alignment/Map and is a compressed, binary, machine-readable version of the Sequence Alignment/Map (SAM) format
* CRAM: a highly compressed binary file format for storing genomic sequencing data, acting as a more efficient alternative to BAM files.

Question: can you see the sequence read in these files using less or head?
Example of long read bam:

`/storage1/fs1/mgriffit/Active/natera/mouse_t3_model/instrument_data/pacbio/long_read_rna/newrun_ensembl/IsoSeq_New_Reference/outputs/mapped-1.bam`

Note: you can read the bam file using samtools

# Part 2: vcf
* vcf : variant call format
* this file holds the variants info (variant coordinate, specific base change, and other info)
* structure:
1. Meta Information Lines: Start with ## and describe the format version, reference genome, and annotations. 
2. Header Line: Starts with # and defines the column names for the data lines, including CHROM, POS, REF, and ALT. 
3. Data Lines: Tab-delimited lines containing information for each variant, such as chromosome, position, reference and alternate alleles, quality scores, and sample genotypes.

Example of a vcf:

`/storage1/fs1/mgriffit/Active/natera/mouse_t3_model/somatic_exome/T3/final_results/annotated_filtered.vcf.gz`

Question: try to view this file with `zcat` and `less`

Now let's view this with `head`. Im also going to skip the Meta Information line using `grep -v` (to NOT select certain character)

`zcat /storage1/fs1/mgriffit/Active/natera/mouse_t3_model/somatic_exome/T3/final_results/annotated_filtered.vcf.gz|grep -v "##"|head -n 3`

Question: what if I grep -v "#" instead of "##"?

# Part 3: gtf/gff
* A GTF (Gene Transfer Format) file is a tab-delimited text file used in bioinformatics to store genomic annotation data, particularly gene structures like genes, transcripts, and exons. 

Let's view a reference gtf

`cat /storage1/fs1/mgriffit/Active/griffithlab/common/reference_files/mouse_GRCm39_ens113/rna_seq_annotation/Mus_musculus.GRCm39.113.gtf|less`

Let's view a gff which is the output of Isoseq analysis from PacBioSmrtlink

`cat /storage1/fs1/mgriffit/Active/natera/mouse_t3_model/instrument_data/pacbio/long_read_rna/newrun_ensembl/IsoSeq_New_Reference/outputs/collapse_isoforms-1.gff|less`