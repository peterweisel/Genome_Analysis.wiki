# Assembly Construction

## Purpose
As there is no existing reference genome available for N. japonicum, de novo assembly is necessary to construct a genome for this species. It is essential to build a genome for N. japonicum to analyze its response to heat and drought through both functional annotation and gene expression analyses.

## Methods
The `bioinfo-tools` and `flye` libraries were loaded. Flye was used to assemble a de novo genome of N. japonicum using Chromosome 3 Nanopore long reads in FASTQ format. An estimated genome size of 184M was provided. Flye reported a FASTA file with the assembly.

## Results
![genome_assembly_gfa](https://github.com/user-attachments/assets/866cd6dd-94a3-4822-be43-31c7fae06116)

_Figure 1: Initial assembly graph from Bandage. Nodes represent contigs and assembled sequences. Edges represent overlap between contigs, shown as lines of different colors._

As shown in Figure 1, several short contigs are disconnected from the initial assembly due to a lack of overlap.

<img width="861" alt="image" src="https://github.com/user-attachments/assets/2022904c-bf31-48e0-9424-04ac7efb4296" />

_Figure 2: Initial assembly statistics from Bandage_

## Discussion
Although Nanopore reads are long, they also have high error rates. High base accuracy is needed to perform downstream functional and structural annotations; thus, errors in the assembly need to be improved using Illumina short reads

***

# Assembly Polishing

## Purpose
Polishing the Nanopore assembly with Illumina short reads can correct any errors in the coding regions. This is a necessary step in ensuring we have a correct assembly for downstream analyses.

## Methods
The `bioinfo-tools`, `Pilon`, `samtools`, and `bwa` libraries were loaded. BWA was used to index the de novo genome from Flye. BWA mem was used to perform local alignment of Chromosome 3 Illumina short reads, which produced a BAM file, which was then sorted and indexed. Pilon was then provided with the Flye assembly in FASTA format as well as the sorted BAM file previously mentioned. A polished assembly was outputted in FASTA format.

## Results
A polished assembly was returned by Pilon in FASTA format. Evaluation of the assembly is discussed in the next section.

## Discussion
The polished assembly will now be used as the de novo genome for downstream analyses such as structural and functional annotations. 

***

# Assembly Evaluation

## Purpose
In order to evaluate the polished assembly, Quast and BUSCO were used to calculate statistics about completeness.

## Methods
The `bioinfo-tools`, `BUSCO`, `quast`, and `augustus/3.5.0-20231223-33fc04d` were loaded to run `busco` and `quast.py`. BUSCO was provided with the polished assembly in FASTA format as well as the viridiplantae_odb10 lineage dataset. BUSCO outputted a short summary containing test statistics. Quast was also provided with the polished assembly in FASTA format along with arguments specifying that the species is eukaryotic and large (> 100Mb). Quast outputted both statistics and figures.

## Results

The BUSCO summary and assembly statistics are presented in Table 1 and 2, respectively. Only 10.6% of the 425 BUSCO groups searched were identified, indicating a lack of completeness. Most of these genes were single copies; however, 0.5% of these genes were duplicates. The N50 score of 1Mb is acceptable.

<img width="286" alt="image" src="https://github.com/user-attachments/assets/2de5e8d7-b63f-4551-a276-255759dfdf2d" />

_Table 1: BUSCO summary pertaining to viridiplantae_odb10 lineage._

<img width="164" alt="image" src="https://github.com/user-attachments/assets/2689005f-0ecf-4daa-9e72-4b2596c51d1d" />

_Table 2: BUSCO sassembly statistics._

The Quast report was consistent with BUSCO, with both reporting the same number of contigs and assembly length. The %GC content was also similar to our initial FastQC report. An L50 statistic of 4 was reported, indicating contiguity.

<img width="189" alt="image" src="https://github.com/user-attachments/assets/e0bdd636-fc4f-45ca-b802-a89bab7602c2" />

_Table 3: Quast assembly report._

## Discussion

Although BUSCO reported a very low completeness score, this is entirely due to the partial genome used in assembly construction. Only 1 of 14 chromosomes was used to assemble the genome, which explains why ~11% of genes were identified using the viridiplantae_odb10 lineage dataset. The remaining 376 BUSCO groups may be present on the chromosomes not included in the assembly. We achieved both a high N50 and low L50. We will use this polished assembly for downstream analyses.

***

# Citations

Kolmogorov, M., Yuan, J., Lin, Y., & Pevzner, P. A. (2019). Assembly of long, error-prone reads using repeat graphs. Nature Biotechnology, 37(5), 540–546. https://doi.org/10.1038/s41587-019-0072-8

Wick, R. R., Schultz, M. B., Zobel, J., & Holt, K. E. (2015). Bandage: interactive visualization of de novo genome assemblies. Bioinformatics, 31(20), 3350–3352. https://doi.org/10.1093/bioinformatics/btv383

Walker, B. J., Abeel, T., Shea, T., Priest, M., Abouelliel, A., Sakthikumar, S., Cuomo, C. A., Zeng, Q., Wortman, J., Young, S. K., & Earl, A. M. (2014). PilOn: an integrated tool for comprehensive microbial variant detection and genome assembly improvement. PLoS ONE, 9(11), e112963. https://doi.org/10.1371/journal.pone.0112963

Gurevich, A., Saveliev, V., Vyahhi, N., & Tesler, G. (2013). QUAST: quality assessment tool for genome assemblies. Bioinformatics, 29(8), 1072–1075. https://doi.org/10.1093/bioinformatics/btt086

Manni, M., Berkeley, M. R., Seppey, M., Simão, F. A., & Zdobnov, E. M. (2021). BUSCO Update: Novel and Streamlined Workflows along with Broader and Deeper Phylogenetic Coverage for Scoring of Eukaryotic, Prokaryotic, and Viral Genomes. Molecular Biology and Evolution, 38(10), 4647–4654. https://doi.org/10.1093/molbev/msab199

Zhou, X., Peng, T., Zeng, Y., Cai, Y., Zuo, Q., Zhang, L., Dong, S., & Liu, Y. (2023). Chromosome-level genome assembly of Niphotrichum japonicum provides new insights into heat stress responses in mosses. Frontiers in Plant Science, 14. https://doi.org/10.3389/fpls.2023.1271357