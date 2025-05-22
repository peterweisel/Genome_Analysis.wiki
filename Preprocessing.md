# FastQC

## Purpose
FastQC was used as a preprocessing step to analyze raw Illumina reads and detect any potential problems associated with the sequencing procedure.

## Methods
The `bioinfo-tools` and `FastQC` libraries were used to import the `fastqc` module. Gzip compressed FASTQ files were provided for Chromosome 3 Illumina paired-end reads 

## Results
FastQC was used on Illumina paired-end FASTQ files. 20979851 reads were identified with 99.99% of reads being forward stranded and 0.01% being from the reverse strand. No sequences were flagged as poor quality.

The %GC content was 41%, which seems to be consistent with the theoretical distribution.

Per base sequence quality remained consistent throughout positions in the read.
![image](https://github.com/user-attachments/assets/0ac12ba5-7419-401c-809b-3c8fa994a65f)

Per tile sequence quality remained consistent throughout the read.

Per base sequence content fluctuated within the first 10 nucleotides in the read, but stabilised  after the 15th position. No adapters were located within the reads.

## Discussion