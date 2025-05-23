# Quality Control

## Purpose
FastQC was used as a preprocessing step to analyze raw Illumina reads and detect any potential problems associated with the sequencing procedure.

## Methods
The `bioinfo-tools` and `FastQC` libraries were used to import the `fastqc` module. Gzip-compressed FASTQ files were provided for Chromosome 3 Illumina paired-end reads. FastQC reported HTML files containing basic statistics and figures.

## Results
FastQC was used on Illumina paired-end FASTQ files. 20979851 reads were identified, with 99.99% of reads being forward-stranded and 0.01% being from the reverse strand. No sequences were flagged as poor quality.

The %GC content was 41%, which seems to be consistent with the theoretical distribution.

![image](https://github.com/user-attachments/assets/3c93ff21-be73-41ad-a626-fd98206d2c39)

_Figure 1: Chromosome 3 GC content._

Per-base sequence quality remained consistent throughout positions in the read.

![image](https://github.com/user-attachments/assets/0ac12ba5-7419-401c-809b-3c8fa994a65f)

_Figure 2: Chromosome 3 per-base sequence quality._

Per-tile sequence quality remained consistent throughout the read.

![image](https://github.com/user-attachments/assets/268951da-6b54-41b9-93a5-1e08ea6a20a5)

_Figure 3: Chromosome 3 per-til sequence quality._

Per-base sequence content fluctuated within the first 10 nucleotides in the read, but stabilised after the 15th position. No adapters were located within the reads.

![image](https://github.com/user-attachments/assets/6afa9247-c062-4a7c-8e9a-4e3ddef5c4ca)

_Figure 4: Chromosome 3 per-base sequence content._

## Discussion
Since no serious problems or biases were detected from FastQC, raw Illumina reads were then trimmed in the following preprocessing step.

***

# Read Trimming

## Purpose
Trimmomatic is used to remove low-quality reads and potential contamination caused by adapter sequences. Although zero adapter sequences were detected in the raw data, Trimmomatic was used to further confirm the findings of FastQC.

## Methods
The `bioinfo-tools` and `trimmomatic` libraries were used to import the `trimmomatic` module. Gzip-compressed FASTQ files were provided for Chromosome 3 Illumina paired-end reads. Phred quality scores were encoded using the phred33 parameter in Trimmomatic. The MINLEN:15 parameter was used to specify the minimum length of reads to be kept. Trimmed FASTQC files served as output.

## Results
Trimmomatic removed zero reads from the original data, consistent with the FastQC report.

## Discussion
Since zero reads were dropped, and the sample was not contaminated with adapter sequences, our original data was used in the downstream analyses.

***

# Citations

Babraham Bioinformatics - FastQC A Quality Control tool for High Throughput Sequence Data. (n.d.). https://www.bioinformatics.babraham.ac.uk/projects/fastqc/

Bolger, A. M., Lohse, M., & Usadel, B. (2014). Trimmomatic: a flexible trimmer for Illumina sequence data. Bioinformatics, 30(15), 2114–2120. https://doi.org/10.1093/bioinformatics/btu170

Zhou, X., Peng, T., Zeng, Y., Cai, Y., Zuo, Q., Zhang, L., Dong, S., & Liu, Y. (2023). Chromosome-level genome assembly of Niphotrichum japonicum provides new insights into heat stress responses in mosses. Frontiers in Plant Science, 14. https://doi.org/10.3389/fpls.2023.1271357