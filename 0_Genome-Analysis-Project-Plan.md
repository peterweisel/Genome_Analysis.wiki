# Project plan
#### Peter Joseph Weisel
#### 04-02-2025

## Goals
* Construct a de novo genome of N. japonicum using Nanopore long reads and Illumina short reads and evaluate quality.
* Quantify repeats within the N. japonicum genome.
* Identify differentially regulated genes using RNA-seq reads and perform annotation.
* Analyse unique genes in the chloroplast genome of N. japonicum and compare to previous findings.
* Perform chromosome-level scaffolding.

## Type of sample
* Gametophytes of N. japonicum were collected and subjected to heat stress across 4 time intervals at a constant temperature of 42°C. A control was kept at 20°C.

## Type of data
* Nanopore long-reads
* Illumina short-reads
* Hi-C data
* RNA-seq data

## Analyses/software
### Basic analyses
* Reads preprocessing: trimming + quality check (before and after)
> 1. FastQC (00:15): check quality of short reads
> 2. Trimmomatic (00:05 / sample): trim and crop Illumina data and remove adaptors
* Genome assembly of Nanopore reads
> 1. Canu (17:00): de novo genome assembly for Nanopore reads 
* Polish the assembly with Illumina reads
> 1. Pilon (12:00): Correct insertions and deletions
* Assembly quality assessment with Busco and Quast
> 1. RepeatMasker (01:40): detect repeats and low complexity regions using softmasking
> 2. BUSCO and Quast (00:15): detect repeats and gaps
* Structural and functional annotation
> 1. BRAKER2 (03:00): generate full gene structure annotations for de novo genome
> 2. eggNOGmapper: gene ontology
* Differential expression analysis (including different comparisons)
> 1. FastQC (00:15): check RNA read quality
> 2. STAR (00:15): alignment of RNA reads
> 3. featureCounts: count quantification
> 4. DESeq2 (00:15 + script): calculate log2(FC) and test for significant genes that are differentially expressed 

### Extra analyses
* Find unique genes in N. japonicum and DEGs in the Chloroplast genome
> 1. GetOrganelle (02:00): assemble mitochondrial genome
> 2. Orthofinder (01:00): detect unique genes in N. japonicum using the chloroplast genome
* Assembly evaluation with Merqury.
> 1. Merqury: evaluate quality metrics and k-mer plots
* Scaffold assembly with Hi-C data.
> 1. samtools: remove secondary alignments and duplicates
> 2. Yahs (01:00): assembly scaffolding 

## Time frame
### Week 15
* 04-03: I will start the de novo genome assembly using both long reads and short reads. Before assembling the genome, I will trim the reads using Trimmomatic and check their quality using FastQC. I will then assemble my genome using the Nanopore long reads and the Flye software. Zhou et al. (2023) used NextDenovo with default parameters; however, this module is not available in UPPMAX. I may have to adjust the parameters in Flye to replicate the methods used in the paper.
* 04-07: I will then polish the assembled genome with Pilon to align the Illumina short reads against the Nanopore long read assembly and identify any inconsistencies.
* 04-10: To check the assembly quality, I will use RepeatMasker (soft masking) to check for repeats and low complexity regions. I will also use BUSCO and Quast to detect fragmentations, gaps, and assembly errors.


### Week 17
* 04-22: This week, I will focus on structural and functional annotations of protein-coding genes using BRAKER2 and eggNOGmapper. The total runtime for this analysis will be around 05:20, not including time for writing a script.
* 04-25: I will start writing my bash and R scripts for the RNA-seq analysis. I will write a bash script using the STAR aligner and samtools converter, as well as write an R script using the DESeq2 library. This should not take a lot of time, as I have analysed RNA-seq data before.

### Week 18
* 04-28: This week, I will run the RNA-seq programs (alignment, quantification, and DE). I will then align the RNA-seq reads to the de novo genome using STAR and quantify the reads using featureCounts.
* 05-02: I will compute log2(FC) using DESeq2 with the expected counts data frame as the input. Fold change > 2 and FDR < 0.05 will be used as thresholds to identify differentially expressed genes. 

### Week 19/20
* 05-09: I will first assemble the mitochondrial genome using GetOrganelle. I will use Orthofinder to detect unique genes in the mitochondria.
* 05-14: I will also evaluate the genome assembly using Merqury. The software uses a k-mer-based method to compare the assembly to Illumina reads. This is different from BUSCO and Quast as it does not require a reference genome or conserved sequences. I will visualise the k-mer spectra using the output files.
* 05-15: I will perform a scaffold assembly using Hi-C data. I will construct chromosome-scale scaffolds using the Yahs software. The software needs an alignment file as input, and I will visualise the matrices with Juicebox (on my desktop).

### Week 21
* 05-20: I will continue working with the Hi-C scaffolding if it is not yet completed.
* 05-23: Finalize results, work on presentation.

NOTE: When I have extra time while analyses are running, I will work on answering the questions (for Grades 4/5), assembling my presentation, analysing previous findings/figures, and updating my wiki.

## Data management plan.
* My data will be kept in `/home/pewe9965/Genome_Analysis/` and subdirectories associated with the de novo genome assembly and the RNA-seq analysis. `gzip -d ${NAME}.fastq.gz` and `gzip ${NAME}.fastq` will be used on raw data when conducting alignments/assemblies to manage space. SAM files will be removed following each analysis for the same reasons.

## Documentation
* I will record notes on my progress throughout the project. Log files for each analysis will be recorded as well.

Zhou, X., Peng, T., Zeng, Y., Cai, Y., Zuo, Q., Zhang, L., Dong, S., & Liu, Y. (2023). Chromosome-level genome assembly of Niphotrichum japonicum provides new insights into heat stress responses in mosses. Frontiers in Plant Science, 14. https://doi.org/10.3389/fpls.2023.1271357