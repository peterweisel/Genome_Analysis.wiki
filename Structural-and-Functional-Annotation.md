# Structural Annotation

## Purpose
Soft-masking is an important step in identifying repetitive sequences that would otherwise be ignored by annotation software.

## Methods
The `bioinfo-tools` and `RepeatMasker` libraries were imported for usage of the `RepeatMasker` function. The polished genome assembly was provided to RepeatMasker in FASTA format. The `-xsmall` argument was used to specify that the repeats should be soft-masked. An alignment file in FASTA format was outputted, containing repeat sequences. A soft-masked FASTA file, showing repeats in lowercase, was also returned.

## Results
RepeatMasker aligned the repeat sequences to the assembly and categorized the type of repeats and where they are located. For example, in Figure 1, a 26 bp repeat of TATG exists in contig 101 of the polished assembly.

<img width="1162" alt="image" src="https://github.com/user-attachments/assets/728d2557-7b2a-4c67-bc82-a666f385cf93" />

_Figure 1: Structure of alignment file returned by RepeatMasker._

## Discussion
The soft-masked genome will serve as input to downstream structural annotation software.

***

# Structural Annotation

## Purpose
In order to identify structural elements within our assembly, BRAKER2 was used to annotate the N. Japonicum genome using both RNA-seq alignments and protein sequences. 

## Methods
The `bioinfo-tools`, `samtools`, `braker`, and `GeneMark`

## Results

## Discussion

***


# AGAT Correction

## Purpose

## Methods

## Results

## Discussion


***


# Functional Annotation

## Purpose

## Methods

## Results

## Discussion