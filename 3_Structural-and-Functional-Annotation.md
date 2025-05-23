# Repeat Identification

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
In order to identify structural elements within our assembly, BRAKER2 was used to annotate the N. Japonicum genome using both RNA-seq alignments and protein sequences. Structural annotation was performed to identify structures within the genome (e.g., exons, introns, coding sequences) as well as their locations within the genome

## Methods
The `bioinfo-tools`, `samtools`, `braker`, and `GeneMark` libraries were loaded to access the `braker.pl` script. Sorted BAM files containing RNA-seq aligned reads were provided for all samples. A FASTA file containing protein sequences, `embryophyte_proteomes.faa`, was provided along with the soft-masked assembly from RepeatMasker. The soft-masked genome was specified using the `--softmasking` argument. Paths to the AUGUSTUS and GeneMark modules were provided as well for gene prediction. NOTE: RNA-seq alignment described in section 4.

## Results
Several files were outputted, including a gene annotation file `braker.gff3` (Figure 2). For example, contig 130 from the soft-masked assembly was categorized as transcript structures (i.e., exon, CDS) at different genome coordinates. A protein file in FASTA format was also returned (Figure 3). This was not used in downstream analyses, as we received a clearer FASTA file from AGAT in the next step.

<img width="1616" alt="image" src="https://github.com/user-attachments/assets/b90c4656-4de8-488f-8bca-07d55c80f722" />

_Figure 2: General feature format file (GFF3) provided by BRAKER2._

<img width="1050" alt="image" src="https://github.com/user-attachments/assets/634f81f6-44d7-4a5f-ab83-625c95d3cea5" />

_Figure 3: Protein annotation file provided by BRAKER2._

## Discussion
The GFF3 file provided by BRAKER was cleaned and standardized in the following step.

***

# AGAT Correction

## Purpose
AGAT was used to clean and standardise the previously mentioned GFF3 file in preparation for downstream analyses.

## Methods
The `bioinfo-tools` and `AGAT/1.3.2` libraries were loaded to gain access to the following scripts: `agat_convert_sp_gxf2gxf.pl`, `agat_sp_manage_IDs.pl`, `agat_sp_statistics.pl`, `agat_sp_extract_sequences.pl`. `braker.gff3` served as the input and was sorted into a new GFF file. Gene and transcript IDs were standardized and cleaned using the 'NJAP' prefix, similar to Zhou et al (2023).

## Results

Predicted protein sequences were extracted from both the genome assembly and GFF3 files. A standardized GFF3 file (Figure 4) and protein FASTA file (Figure 5) were outputted.

<img width="1658" alt="image" src="https://github.com/user-attachments/assets/febb67e2-9b04-4f5c-8844-6aac855a9aaa" />

_Figure 4: Standardized GFF3 file containing structural annotations, genome coordinates, and proper gene identification._

<img width="746" alt="image" src="https://github.com/user-attachments/assets/44f2554e-9158-4b93-9f2b-347be20550c5" />

_Figure 5: Standardized FASTA file containing predicted protein sequences, structural information, and gene ID._

## Discussion

The aforementioned files served as input for functional annotation in the next analysis.

***

# Functional Annotation

## Purpose
Although we know where these genes are located, they have yet to be assigned functional properties. In order to assign biological functions to the predicted protein sequences, we used the orthology-based approach by eggNOG-mapper. This is a crucial step for the interpretation of differential expression and gene enrichment analyses.

## Methods

The `bioinfo-tools` and `eggNOG-mapper/2.1.9` libraries were loaded to allow access to the `emapper.py` module. The `braker_standardized.aa` and `braker_standardized.gff3` files were provided to `emapper.py`. DIAMOND was used to map protein sequences to orthologous groups in the eggNOG-mapper database.

## Results

The eggNOG-mapper script returned a `n_japonicum_eggnog.emapper.annotations` file, containing functional descriptions of genes, gene ontology codes, KEGG pathway codes, PFAM codes, etc. Some information for these attributes was missing, possibly due to a lack of known orthologs for specific genes. Genes without these annotations may be novel in N. Japonicum.

## Discussion

Functional annotation is a necessary step to assign biological roles to the predicted protein sequences. These descriptions and gene ontology codes are essential for interpreting differentially expressed genes and common mechanisms associated with these genes. Functional annotations for the top upregulated and downregulated genes are described in the differential gene expression and gene enrichment section (section 4). 

***

# Citations

Tarailo‐Graovac, M., & Chen, N. (2009). Using RepeatMasker to identify repetitive elements in genomic sequences. Current Protocols in Bioinformatics, 25(1). https://doi.org/10.1002/0471250953.bi0410s25

Brůna, T., Hoff, K. J., Lomsadze, A., Stanke, M., & Borodovsky, M. (2021). BRAKER2: automatic eukaryotic genome annotation with GeneMark-EP+ and AUGUSTUS supported by a protein database. NAR Genomics and Bioinformatics, 3(1). https://doi.org/10.1093/nargab/lqaa108

Dainat, J., Hereñú, D., Murray, K. D., Davis, E., Ugrin, I., Crouch, K., LucileSol, Agostinho, N., Pascal-Git, Zollman, Z., & Tayyrov. (2025). NBISWeden/AGAT: AGAT-V1.4.1. Zenodo. https://doi.org/10.5281/zenodo.13799920

Cantalapiedra, C. P., Hernández-Plaza, A., Letunic, I., Bork, P., & Huerta-Cepas, J. (2021). eggNOG-mapper v2: Functional Annotation, Orthology Assignments, and Domain Prediction at the Metagenomic Scale. Molecular Biology and Evolution, 38(12), 5825–5829. https://doi.org/10.1093/molbev/msab293

Zhou, X., Peng, T., Zeng, Y., Cai, Y., Zuo, Q., Zhang, L., Dong, S., & Liu, Y. (2023). Chromosome-level genome assembly of Niphotrichum japonicum provides new insights into heat stress responses in mosses. Frontiers in Plant Science, 14. https://doi.org/10.3389/fpls.2023.1271357