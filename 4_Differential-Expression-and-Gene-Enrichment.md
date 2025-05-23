# RNA-seq Read Alignment and Transcript Counts

# Purpose
In order to study how gene expression changes in response to heat stress, RNA-seq reads need to be aligned and quantified to calculate how much RNA was produced by each gene across the control and heat-treated samples. 

# Methods
The `bioinfo-tools`, `HISAT2`, `samtools`, and `htseq` libraries were loaded. In preparation for RNA-seq read mapping, the polished assembly was provided to HISAT2 to build a genome index (Figure 1). HISAT2 was used to map Illumina RNA-seq reads to the HISAT2 genome index. Control samples and 12-hour heat-treated samples were collected, both of which had 3 replicates. Each paired-end FASTQ file was processed using HISAT2. RF was used to specify the RNA strandness of the paired reads. The algorithm produced a SAM file, which was then converted into sorted and indexed BAM files. HTseq was used to count RNA-seq transcripts for all samples using the sorted BAM file from HISTA2 as well as the GFF3 file provided by BRAKER. The `pos` argument was provided to specify the order in which the input data had been sorted. The `exon` argument was used to specify the feature type listed in the GFF3 file. The gene_id attribute was used to specify the feature ID.

<img width="913" alt="image" src="https://github.com/user-attachments/assets/9d0558ca-a85d-4bd8-a0df-1e1ccb56b6dc" />

_Figure 1: Genome index files produced by HISAT2._

# Results

HISAT2 produced two binary files with the following extensions: `_sorted.bam` and `_sorted.bam.bai`. The sorted BAM file contains aligned RNA-seq reads mapped to the polished assembly. The genomic coordinates for each read are also sorted in the file. The BAM index file is used to index the sorted BAM file for specific regions. An example of a log file produced by HISAT2 is shown in Figure 2. All samples had an overall alignment rate of ~10%, consistent with using a partial genome assembly. HTseq produced 6 `_counts.txt` files for each sample, which were then merged using Excel to produce one complete `counts.txt` file.

<img width="703" alt="image" src="https://github.com/user-attachments/assets/fc9b71d4-360b-4c46-8060-4254fef4dbb5" />

_Figure 2: HISAT2 log file showing overall alignment rate._

# Discussion

After obtaining the `counts.txt` file, differential gene expression analyses can be conducted to analyze which genes are significantly upregulated or downregulated.

***

# Differential Expression Analysis

# Purpose

Differential gene expression between the control and heat-treated samples was performed to identify genes that are upregulated or downregulated when N. japonicum is exposed to heat for 12 hours.

# Methods

The differential expression software, `DESeq2`, was loaded into R. The raw transcript counts from HTSeq were loaded into an R dataframe. A DESeq2 dataframe was created using the raw count data and a design matrix outlining the control and treatment samples. The dispersion between replicates was measured, and the DESeq function was applied to the dataframe to measure fold change and significance. The initial summary from DESeq2 is shown in Figure 3. 169 genes were upregulated (log2FC > 0) and 157 genes were downregulated (log2FC < 0).

<img width="826" alt="image" src="https://github.com/user-attachments/assets/acbd8a56-6509-478a-9590-ec4c6e8aee78" />

_Figure 3: Summary of differential gene expression produced by DESeq2._

# Results

DESeq2 measured the fold change, the ratio of expression levels between control and heat-treated samples, and adjusted p-value for each gene. 

The volcano plot in Figure 4 shows the spread of individual genes based on gene expression and adjusted p-values. The initial results provided by Figure 3 can be visualized in this plot. There is a wide variety of genes that are both upregulated and downregulated; however, not all genes are significantly expressed. A threshold of +/- 2 log(FC) was used to categorize upregulation and downregulation, respectively.

![Rplot](https://github.com/user-attachments/assets/0cc52890-64b7-46e1-94b6-58dc3f2c123a)

_Figure 4: Volcano plot showing distribution of differentially regulated genes. Blue points show significantly expressed genes (p-value < 0.05). Red points show significantly upregulated (log2FC > 0, p-value < 0.05) and downregulated genes (log2FC < 0, p-value < 0.05)._

The top 10 downregulated and upregulated genes are shown in Figures 5 and 6, respectively. The functional annotation descriptions were provided by eggNOG-mapper. Some common genes that were upregulated during heat exposure include histones, lipid enzymes, glycoside hydrolases, heat shock proteins, endonucleases, and exostosin proteins (Figure 5). On the other hand, some common genes that were downregulated during heat stress included transcription factors, ion channels, chaperone proteins involved in protein degradation, and proteins associated with the phenylpropanoid pathway (Figure 6).

<img width="1491" alt="image" src="https://github.com/user-attachments/assets/aaee5053-6d90-4eaf-a30a-be0ff3119cd1" />

_Figure 5: Top 10 upregulated genes sorted by fold change. Functional annotation descriptions were provided by eggNOG-mapper._

<img width="493" alt="image" src="https://github.com/user-attachments/assets/4d7ee3d8-8be9-47f3-9973-671e9a21da12" />

_Figure 6: Top 10 downregulated genes sorted by fold change. Functional annotation descriptions were provided by eggNOG-mapper._

A principal component analysis was conducted (Figure 7) to analyze the clustering of samples across two principal components (PC). PC1 explains 66% of the variance between the control and heat-treated groups, with a clear separation between sample clusters. PC2 captured 19% of the variance, possibly due to biological variation between replicates.

<img width="725" alt="image" src="https://github.com/user-attachments/assets/55492815-76fd-449a-9066-c5fab325ae04" />

_Figure 7: Principal Component Analysis summarizing similarities between control and heat-treated RNA-seq samples._

***

# Gene Enrichment Analysis

# Purpose
Given the aforementioned data, gene enrichment analysis was performed to identify biological processes associated with differentially regulated genes. Gene ontology (GO) software was used to gather GO terms in the functional annotation file. 

# Methods

The `topGO` library was loaded into R. GO codes were extracted from the eggNOG-mapper annotation file. GO codes associated with significantly regulated genes (p-value < 0.05) were collected and compared with those of non-significantly regulated genes (p-value > 0.05). A topGO object was created and provided to the `runTest` enrichment function using the classic aglorthim and Fisher's exact test.

# Results

By comparing significantly upregulated and downregulated genes with gene ontology enrichment analysis, we can identify which processes are enriched when N. japonicum is exposed to 12 hours of heat. When exposed to heat stress, upregulated GO pathways seem to be associated with plant survival and damage repair (Figure 8, top). DNA metabolic processes are the most significantly upregulated GO term, possibly reflecting DNA repair and chromatin remodelling processes. This may explain why NJAPT00000002750 is significantly upregulated and is categorized as a histone H2A protein. Group II intron splicing was another enriched term associated with upregulated gene expression. Intron splicing describes the process of removing introns from pre-mRNA transcripts and joining exons. This enrichment may suggest an upregulation in RNA transcript processing when N. japonicum is exposed to stress. Cellular lipid catabolic processes were also enriched in upregulated genes, indicating increased breakdown of lipids to provide energy in times of heat stress. Upregulation of NJAPT00000011908, belonging to the 'GDSL' lipolytic enzyme family, and NJAPT00000010760, pyruvate dehydrogenase genes, explains why this process is activated during heat response. Protein localization was another activated pathway during upregulated gene expression. This may be associated with the localization of NJAPT00000011320, a heat shock protein.

Downregulated gene expression produced gene ontology terms associated with photosynthesis, cellular responses to light, and hormones (Figure 8, bottom). Photosynthesis and light harvesting may indicate downregulation of photosynthesis under heat stress. Cellular responses to acidic chemicals, chemical stimuli, and hormone stimuli may indicate the suppression of plant growth during heat response. Response to low-light intensity stimuli could be downregulated due to plants emphasizing non-light response mechanisms to conserve energy. Downregulation of mechanisms not associated with heat response may occur to conserve energy and resources. Roura et al. (2008) showed that heat shocks to lettuce reduced phenylalanine ammonia lyase activity, similar to the downregulation of NJAPT00000008546 in N. japonicum.

![Rplot01](https://github.com/user-attachments/assets/55600cb0-aff6-42b8-b5b5-ad9727a13c59)

_Figure 8: Gene enrichment pathways associated with upregulated genes (top) and downregulated genes (bottom)._

# Discussion

The differential gene expression and gene enrichment analyses are important steps in understanding heat tolerance mechanisms in N. japonicum, a species known to survive when exposed to heat. This research project can provide a starting point for downstream analyses such as comparative genomics and evolutionary biology. Insight into these mechanisms may provide a basis for comparative genomics between other species to identify possible pathways that are enriched during heat stress.

***

# Citations

Roura, S., Pereyra, L., & Del Valle, C. (2007). Phenylalanine ammonia lyase activity in fresh cut lettuce subjected to the combined action of heat mild shocks and chemical additives. LWT, 41(5), 919–924. https://doi.org/10.1016/j.lwt.2007.06.005

Love, M. I., Huber, W., & Anders, S. (2014). Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2. Genome Biology, 15(12). https://doi.org/10.1186/s13059-014-0550-8

Zhang, Y., Park, C., Bennett, C., Thornton, M., & Kim, D. (2021). Rapid and accurate alignment of nucleotide conversion sequencing reads with HISAT-3N. Genome Research, 31(7), 1290–1295. https://doi.org/10.1101/gr.275193.120

Putri, G. H., Anders, S., Pyl, P. T., Pimanda, J. E., & Zanini, F. (2022). Analysing high-throughput sequencing data in Python with HTSeq 2.0. Bioinformatics, 38(10), 2943–2945. https://doi.org/10.1093/bioinformatics/btac166

Stanke, M., Diekhans, M., Baertsch, R., & Haussler, D. (2008). Using native and syntenically mapped cDNA alignments to improve de novo gene finding. Bioinformatics, 24(5), 637–644. https://doi.org/10.1093/bioinformatics/btn013

Stanke, M., Schöffmann, O., Morgenstern, B., & Waack, S. (2006). Gene prediction in eukaryotes with a generalized hidden Markov model that uses hints from external sources. BMC Bioinformatics, 7(1). https://doi.org/10.1186/1471-2105-7-62

Zhou, X., Peng, T., Zeng, Y., Cai, Y., Zuo, Q., Zhang, L., Dong, S., & Liu, Y. (2023). Chromosome-level genome assembly of Niphotrichum japonicum provides new insights into heat stress responses in mosses. Frontiers in Plant Science, 14. https://doi.org/10.3389/fpls.2023.1271357