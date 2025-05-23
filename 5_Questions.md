# To get a 4: 
## Reads quality control  

1.     What is the structure of a FASTQ file? How is the quality of the data stored in the FASTQ files and how are paired reads identified?  
* Each entry in a FASTQ file contains 4 lines. The first line is a sequence identifier with information about the sequencing run. The next line is the nucleotide sequence of the specified read. The third line is a separator (e.g., +). The fourth and final line contains the quality score for each base (i.e., Phred scores) represented by ASCII characters. For paired-end runs, two FASTQ files will be provided (e.g., R1 and R2). Paired reads will have the same sequence identifier, but with a different suffix based on which end of the DNA fragment it is from (e.g., 1 or 2).

2.     What is read preprocessing?
* Read preprocessing involves evaluating quality control metrics of the raw reads provided by the sequencing facility. FastQC provides basic statistics such as % GC, sequence length, and sequences flagged as poor quality. It can show per base/tile sequence quality to measure sequence quality along the read as well as the average quality per read using the Phred scores. This program can give insight into any problems that may have occurred during sequencing and how the researcher/facility can improve the read quality. For example, only a few mismatched bases are permitted for accurate alignment; thus, we may want to remove unnecessary information from our raw data (e.g., adapter sequences).

3.     What parameters are of interest when looking into read quality? 
* Some parameters include GC content, per-base sequence quality, and sequence length.
 
## Genome and Metagenome Assembly  

4.     What does it mean to assemble genomic reads and what should the output be?
* Assembling genomic reads means conducting a de novo genome assembly for a species that does not have a reference genome representing it. The sequenced reads are assembled into contigs (i.e., continuous sequences), which are then linked together through scaffolding. The algorithm used (e.g., Flye) will produce a FASTA file containing contigs and scaffolds.

5.     What information can you get from the plots and reports given by the assembler (if you get any)?  
* Assemblers, such as Flye, may output a graphical fragment assembly (GFA) showing the assembly process with overlapping contigs. The GFA file may also show the structure of repetitive sequences within the genome. 

6.     What intermediate steps generate informative output about the assembly? 
* Analysing the initial GFA file prior to polishing can be informative about the number of contigs and the length of the genome. 

7.     How many contigs do you expect? How many do you obtain?  
* Initially, I expected a very high number of contigs, but only obtained 57 contigs. I did not realise how small our sample size was compared to the original data (14 chromosomes).

8.     What are “contigs”, “unitigs” and “scaffolds”? 
* Contigs are continuous DNA sequences produced by overlapping reads.
* Unitigs are sequences creating from overlapping k-mers (i.e., linking contigs together). Unitigs lack repeats.
* Scaffolds: Sequences creating by linking paired-end contigs together. Unknown DNA sequences in scaffolds are represented with ’N.’

9.     Do you expect the same result between different assemblers, for the same data? 
* No, different assemblers use different algorithms which may produce different results. We would most likely receive different output statistics if we used a de Bruijn graph (i.e., using exact k-mer matches) compared to our original Flye assembly, as Flye uses repeat graphs.

10. What does it mean that coverage of a genome is 98% at depth of 40X? 
* A 98% coverage of a genome means that 98% of the genome has been sequenced. Given a depth of 40X, each base within the sequenced genome has been sequenced 40 times.

11. Would you expect to see other letters than A, T, G, C in the DNA sequence of an assembly? If so, what would they mean?  
* N is a letter that can possibly be seen in an assembly. N represents unknown bases that cannot be determined. These can be seen in between contigs within scaffolds if the sequence cannot be determined.

## Assembly evaluation  

12. What are the measures that we can use to summarize the quality of an assembly? Name and explain at least three. 
* We can evaluate genome assemblies based on contiguity, completeness, and correctness.
* N50: to measure N50, contigs are ordered from longest to shortest until the cumulative sum of the contigs reaches 50% length of the entire assembly. The N50 statistic is the length of the shortest contig in this list. A higher N50 value means that the assembly is made of shorter and fewer contigs.
* L50: the L50 statistic is the smallest number of contigs that make up half the length of the assembly. A low L50 means that fewer contigs are needed to span half the assembly.
* BUSCO: the BUSCO score measures the presence of highly conserved genes within the assembly. An assembly with a BUSCO score > 95% (i.e., highest percentage of genes in the assembly) is considered successful.

13. How does your assembly compare with the reference assembly? What could have caused the differences?
* We only used a subset of data, so many BUSCO groups could not be discovered in our assembly. The researchers reported a 97% BUSCO score using their assembly.

14. Do you think your assembly is better/worse than the public one?
* My assembly is worse than the public one. We only considered chromosome 3 whereas the researchers used all 14 chromosomes in N. japonicum. This explains why we had a very low BUSCO score. Furthermore, the researchers used Hi-C scaffolding to create 14 separate pseudochromosomes.
  
## Annotation 

18.  What is the difference between structural and functional annotation? 
* Structural: Structural annotation evaluates the structure of the genome pertaining to the location of genes, exons, and introns.
* Functional: Assigns biological roles to the genes identified. This can include gene ontology codes, gene function descriptions, and KEGG pathway information. Etc.

19.  What types of features are detected by the software? Would you trust the prediction of some features over others, and why?  
* BRAKER detects protein-coding genes and exons/introns. These features are predicted using RNA-seq alignments, making them more reliable.
* eggNOG produces GO terms, orthologous groups, KEGG pathways, and PFAM codes. These attributes are matched with close orthologs; however, the quality of our annotations relies on the quality of the eggNOG database used.

20.  Why is it more difficult to do the functional annotation in eukaryotic genomes?  
* Eukaryotic genomes are more complex than prokaryotic genomes. Eukaryotes have introns within protein-coding genes and have several gene families whose sequences share similarities.

21.  How can you evaluate the quality of the obtained functional annotation? 
* Using homology searches, such as eggNOG-mapper. eggNOG uses orthologs and phylogenetic trees rather than simply relying on homology. E-values and scores were calculated for each annotation, showing how well the annotation matched to the ortholog. Low E-values indicate the matching was not due to random chance and that the sequences are likely related.

22.  What available variants of Blast+ are out there and what type of query/database do they use? 
* Some Blast+ variants include: blastn, blastp, blastx, and tblastn. Blast uses nucleotides for the query and database, blastp uses proteins for the query and database, blastx uses a nucleotide query (translated into reading frames) with a database containing protein sequences, and tblastn uses a protein sequence query and a nucleotide sequence database.

23.  How relevant is the output format that you choose?  
* I used the functional `.annotation` file from eggNOG-mapper. It contained a lot of useful information such as functional descriptions, GO codes, and KEGG pathway codes. The GO codes were easy to use in the topGO library (R) to predict gene enrichment. However, there was quite a bit of missing data, especially in the description column.