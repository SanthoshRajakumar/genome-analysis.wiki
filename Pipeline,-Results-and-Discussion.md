
**Overview of the project**

The goal is to replicate the study "The draft genome of tropical fruit durian (Durio zibethinus)" focusing on understanding the genetic makeup of the durian fruit, which is significant due to its economic impact in China and Southeast Asia.

Interpret genetic data, with a keen interest in investigating the durian fruit's distinctive traits through transcriptomic analysis, and to get biologically interpretable results that are similar to the results from the paper, like regarding gene expression differences between fruit and non-fruit parts of the Durio zibethinus Musang King cultivar.

Here in this the pipeline results and discussion section, the results from the analyses performed in the pipeline, as well as a discussion of said results, are documented. The notable results, that will be shown and discussed here are:

# Data

These are the data provided

Illumina_data: 

SRR6058604_scaffold_06.1P.fastq.gz

SRR6058604_scaffold_06.1U.fastq.gz

SRR6058604_scaffold_06.2P.fastq.gz

SRR6058604_scaffold_06.2U.fastq.gz


pacbio_data: - 

SRR6037732_scaffold_06.fq.gz


transcriptome (RNA-seq of Durio zibethinus Musang King):
Trimmed

SRR6040092_scaffold_06.1.fastq.gz, SRR6040092_scaffold_06.2.fastq.gz - leaf

SRR6040097_scaffold_06.1.fastq.gz, SRR6040097_scaffold_06.2.fastq.gz - aril 

SRR6040093_scaffold_06.1.fastq.gz, SRR6040093_scaffold_06.2.fastq.gz - root

SRR6156066_scaffold_06.1.fastq.gz, SRR6156066_scaffold_06.2.fastq.gz - aril 

SRR6040094_scaffold_06.1.fastq.gz, SRR6040094_scaffold_06.2.fastq.gz - aril 

SRR6156067_scaffold_06.1.fastq.gz, SRR6156067_scaffold_06.2.fastq.gz - aril 

SRR6040096_scaffold_06.1.fastq.gz, SRR6040096_scaffold_06.2.fastq.gz - stem

SRR6156069_scaffold_06.1.fastq.gz, SRR6156069_scaffold_06.2.fastq.gz - aril 


Untrimmed

SRR6040095_scaffold_06.1.fastq.gz, SRR6040095_scaffold_06.2.fastq.gz - aril 

Type of data

Genomic data: For the genome assembly, PacBio reads together with Illumina reads were used. The samples for this were taken from the stems of the durian fruit. Transcriptomic data: The transcription analysis was made from Illumina reads of RNA samples taken from fruit aril, root, stem and leaves.

# **Pre processing and Quality Controls**

**FastQC and Trimmomatic**

In this project, I worked in Scaffold 06, and I created soft links to my home folder, /home/sara1634/genome-analysis.
The first step was to check the quality of the sequence read data that we got from sequencing technologies such as Illumina and Pacbio.
So I used tools like Trimmomatic and FastQC.

Trimmomatic is a multithreaded command-line tool that is used to trim and crop Illumina (FASTQ) data as well as remove adapters.
FASTQC is a software tool that provides a report about the quality of the raw data that is obtained from sequencing technologies.

From the transcriptome data, there are untrimmed and trimmed data.The trimmed reads that had been provided had already been trimmed. The quality of the untrimmed data was assessed before trimming with FastQC: 

![image](https://github.com/SanthoshRajakumar/genome-analysis/assets/140490852/2488ee42-c995-45d3-92aa-73bd2f3e0d5b)

FIGURE1:FastQC report before trimming

The FastQC of the untrimmed file provides several insights into the quality of the sequencing data. The sequencing run has produced a high volume of data with generally good quality, but we can see that at the ends of the reads, the quality diminishes, and there is a high possibility of Illumina adapters.

![image](https://github.com/SanthoshRajakumar/genome-analysis/assets/140490852/e020b90e-0de1-48b7-b47f-b15b50038cf5)

FIGURE2:FastQC report after trimming

The preprocessing using trimmomatic performed on the data appears to be effective in removing lower-quality bases without significantly affecting the total number of reads or the overall integrity of the data. 

# Assembly

**Flye**

The assembly was carried out with software called Flye. The Pacbio long-read sequences were assembled by this software. Flye is a de novo assembler for long reads (PacBio and Nanopore). It can be used on any genome, from small bacterial genomes to large eukaryotic genome assemblies.Flye is designed to assemble large genomes by producing high-quality contiguous sequences. Flye operates through several stages, including error correction, disjoint assembly, and repeat resolution to achieve consensus sequences.
I chose the Flye assembler for its robust handling of long reads and its specialized algorithms for resolving repetitive regions. Moreover, Flye automatically manages computational resources, efficiently scaling to use available resources, which ensures optimal use of hardware during the assembly process.

The shell script that I ran for flye assembly is in the code section of this git with the name 'flye_script.sh' and the main command for running the command is as below:

flye --pacbio-raw /home/sara1634/genome-analysis/raw_data/4_Tean_Teh_2017/pacbio_data/SRR6037732_scaffold_06.fq.gz \
--genome-size 30m \
--out-dir /home/sara1634/genome-analysis/results/flye_results \
--threads 4

![image](https://github.com/SanthoshRajakumar/genome-analysis/assets/140490852/6d8f2fad-85dc-4222-bfb3-a480d678b4bb)

FIGURE3: Assembly statistics by Flye

This report summarizes the key statistics and outcomes of the assembly process, 
The assembly has a total length of 34,083,234 base pairs, which is a good number, it covers most of the genome.
The assembly consists of 537 fragments (contigs).
The N50 size of the fragments is 462,475 base pairs. A higher N50 value is desirable as it suggests fewer, larger contigs, which indicates a better-quality assembly.
Largest Fragment: The largest contig in the assembly is 1,647,483 base pairs. The presence of such a large contig is a positive sign.
Overall, the assembly seems to be of good quality. 

### Alignment and assembly improvement

## Alignment
**BWA**

After the assembly the software BWA was used to align the Illumina reads to the PacBio assembly. The assembly file was indexed. It is a software package that maps low-divergent sequences to a much larger reference genome that it has built in. BWA outputs alignment in sam format.I gave in the PacBio contigs and Illumina files, all in FASTQ format, as input to the BWA aligner.

The following is my BWA command: bwa index /home/sara1634/genome-analysis/results/flye_results/assembly.fasta

bwa index /home/sara1634/genome-analysis/results/flye_results/assembly.fasta

bwa mem /home/sara1634/genome-analysis/results/flye_results/assembly.fasta \
/home/sara1634/genome-analysis/raw_data/4_Tean_Teh_2017/illumina_data/SRR6058604_scaffold_06.1P.fastq.gz \
/home/sara1634/genome-analysis/raw_data/4_Tean_Teh_2017/illumina_data/SRR6058604_scaffold_06.2P.fastq.gz > /home/sara1634/genome-analysis/results/bwa_results/bwa_mapping_scaffold6.sam

## Assembly improvement

**Pilon**

The program Pilon was used for correction of the assembly.Pilon helps polish the assembly. It corrected my genome assembly by detecting variants of multiple sizes including large insertions and deletions that could have prevailing. The Pilon bash code is in the pilon_script.sh file in the 'Code' section.

The .sam file from the BWA output was converted to.bam by loading the module samtools and running following command.

samtools view -S -b bwa_alignment.sam > bwa_alignment.bam

After this, the alignments were sorted and indexed using the module samtools and following commands.

samtools sort bwa_alignment.bam -o bwa_alignment.sorted.bam

samtools index bwa_alignment.sorted.bam

The following is the command for running Pilon on the draft genome assembly: java -jar $PILON_HOME/pilon.jar --genome /home/sara1634/genome-analysis/results/flye_results/assembly.fasta \
      --bam /home/sara1634/genome-analysis/results/bwa_results/bwa_mapping_scaffold6_sorted.bam \
      --output pilon_improved_scaffold6 \
      --outdir /home/sara1634/genome-analysis/results/pilon_results \
      --diploid \
      --threads 4

**Quast**

Quast was used for testing the quality of the assembled scaffold. The direct output for running Quast on the assembled scaffold before and after correction with Pilon can be seen below:

![image](https://github.com/SanthoshRajakumar/genome-analysis/assets/140490852/af2b0952-c571-4266-92d2-3f816e0e4a7b)

FIGURE4- Quast report before pilon correction

This assembly have a good level of continuity and coverage, evidenced by a high N50 and a large largest contig, along with having no gaps and mismatches. Presence of several smaller contigs (as inferred from the total number of 537 contigs) suggests there might still be areas of the genome that are less well assembled. 

![image](https://github.com/SanthoshRajakumar/genome-analysis/assets/140490852/1646dc15-113c-4bb9-878f-8592a3c006ec)

FIGURE5- Quast report after pilon correction

This figure depicts that the assembly has good continuity with apt N50 and L75 values, alongside the presence of a very large contig, suggesting contiguity.The total length being close to the expected genome size suggests good coverage of the genome.

The second Quast report shows very similar metrics to the first, with minor adjustments in total length and N50 which is due to the pilon correction.The stability in key metrics like the number of contigs, L75, and the size of the largest contig suggest that the overall architecture of the assembly has not changed significantly.
Both assemblies appear to be of high quality, with large contigs, good coverage, and high accuracy, as indicated by the lack of mismatches.
The cummulative plot shows that we have very few long contigs that make up a large amount of the assembly and a lot of short contigs . The reason for this can be due to specific regions containing a lot of repetitive sequences.

## Masking

**RepeatMasker**

RepeatMasker is a program that screens DNA sequences and detects repeats and low-complexity regions. In order to predict genes accurately in a novel genome, the genome should be masked for repeats. There are two types of masking on DNA sequences, softmasking (i.e. putting repeat regions into lowercase letters and all other regions into uppercase letters) and hardmasking (i.e. replacing letters in repetitive regions by the letter N for an unknown nucleotide). 

I ran repeatmasker for masking repeats with the following command: RepeatMasker -species durian -pa 4 -gff -dir /home/sara1634/genome-analysis/results/repeatmasker_results /home/sara1634/genome-analysis/results/pilon_results/pilon_improved_scaffold6.fasta

The repeatmasker bash code is in the repeat_masker_script.sh file in the 'Code' section.

![image](https://github.com/SanthoshRajakumar/genome-analysis/assets/140490852/74abcc08-9e03-4a69-bc08-e7133d389141)

FIGURE6: Masking by repeat masker

## Mapping

**STAR**

STAR Spliced Transcripts Alignment to a Reference (STAR) is a highly efficient RNA-seq read mapper. It detects splice-junctions between exons and fusion reads.STAR is particularly effective at discovering splice junctions without relying on gene model annotations, making it useful for studies in non-model organisms or novel transcript discovery.STAR utilizes an advanced algorithm that combines a seed-and-extend approach with a fast and memory-efficient mapping process. 
I used STAR for mapping the transcriptome to the corrected assembly from pilon.
Necessary indices were generated for genome alignment using the STAR aligner, a common preprocessing step in RNA-seq data analysis.Indexing creates a data structure that allows the alignment software to quickly locate the positions of short sequence reads within the larger reference genome. Without indexing, the aligner would have to scan the entire reference genome for each read to find potential matches, which is computationally intensive. The command used to index was was: GENOME_DIR="/home/sara1634/genome-analysis/results/genome_dir_star"
FASTA_FILE="/home/sara1634/genome-analysis/results/repeatmasker_results/pilon_improved_scaffold6.fasta.masked"
STAR --runThreadN 6 \
     --runMode genomeGenerate \
     --genomeDir $GENOME_DIR \
     --genomeFastaFiles $FASTA_FILE \
     --genomeSAindexNbases 11 
The main script for running Star is STAR1_script.sh, which is in the code section of the github.

![image](https://github.com/SanthoshRajakumar/genome-analysis/assets/140490852/ea783ce4-bfcd-4bef-b939-a5fecc99f68d)


### Annotation

**Braker**

Annotation is done to figure out the function of our genes. 
I implemented the BRAKER gene prediction pipeline to annotate a novel genome using a combination of RNA-seq data and a reference genome assembly. It integrates GeneMark-ET and AUGUSTUS, which efficiently utilize both data.
Setting up BRAKER on UPPMAX included steps like AUGUSTUS configuration, GeneMarkkey setup, loading of necessary modules,proper setup of directory permissions and software paths, and software path configuration.Following the outlined steps ensures that the Braker pipeline runs smoothly.
To run BRAKER effectively on the UPPMAX cluster, I configured a batch script, which is in the code section of this git with the name 'braker_script.sh'.I executed BRAKER using a loop over multiple BAM files.The guide/pipeline used to run maker can be found here: https://github.com/Gaius-Augustus/BRAKER#running-braker. After running Braker, I got augustus.hints.gff and augustus.hints.gtf files-providing extensive information on gene locations, exon-intron structure, and UTRs.
Using BRAKER allowed me to produce a detailed and reliable set of gene annotations for the durian genome. The output from BRAKER has paved the way for further analyses, including protein function prediction.


### Functional annotation
**eggNOGmapper**

I employed the EggNOG-mapper tool for functional annotation of protein sequences derived from the BRAKER gene prediction results. EggNOG-mapper is a rapid functional annotation tool that uses the extensive orthology data from the EggNOG database to assign functional categories to novel protein sequences. This tool is instrumental in enriching genomic data with functional insights, which is crucial for understanding the biological roles of genes and proteins.

EggNOG-mapper assigns putative functions to proteins based on known orthologous groups.
Helps in the discovery of potential pathways and interaction networks in which these proteins may be involved.
Supports comparative genomics studies by identifying conserved elements across different species.The output from EggNOG-mapper includes annotated protein sequences with associated functional predictions. This includes COG categories, predicted protein functions, associated pathways, and potential protein domains. 

I wrote a shell script named eggnomapper_script.sh to submit a job on the UPPMAX cluster.The execution of EggNOG-mapper was initiated with the following command:emapper.py -i /home/sara1634/genome-analysis/analysis/braker/durian/cleaned_output_proteins.fasta -o /home/sara1634/genome-analysis/analysis/braker/durian/eggnomaper_results/Durian_annotation --itype proteins -m diamond

The EggNOG-mapper successfully processed 3209 protein sequences from the durian genome, applying functional annotations based on homology to known protein sequences in the EggNOG database. 

Each of these proteins now has annotated data that can significantly aid in understanding their function within the genome,making genome annotation a vital step in genomic projects aiming to understand the functional dynamics of newly sequenced genomes.

![image](https://github.com/SanthoshRajakumar/genome-analysis/assets/140490852/947ad9a7-7754-41cb-b4fc-150ff25fcb0f)


### Read counts

**Htseq**
The software Htseq was used to count the number of reads mapped against annotated genes. Htseq was pivotal for exploring differential gene expression between tissue types and specific durian varieties, especially fruiting (aril) and non-fruiting (leaf, root, stem) tissues.
HTSeq-Count was executed for each BAM file, representing different tissue types. The command specified parameters such as the format of the input files, the non-stranded nature of the data, and identifiers for genes within the GFF file. This setup ensured that the read counts were accurately mapped to genes based on the provided annotations. 
Here's an example of how I ran HTSeq-Count for one of the samples:
htseq-count -f bam -s no -t gene -i gene_id $BAM_DIR/SRR6040092_scaffold_06_Aligned.sortedByCoord.out.bam $GFF_FILE > $OUTPUT_DIR/SRR6040092_counts.txt
The output files, like SRR6040092_counts.txt, contained the counted reads aligned against each annotated gene. For clarity and further analysis, I renamed the output data columns to reflect the tissue type and specific Durian variety, such as MUSANGKINGLEAF for leaf tissue of the Musang King variety. This renaming aids in subsequent data analysis, particularly when comparing expressions across samples and conditions.

As I was interested in comparing the differential expression in different tissue types and specific Durian varieties, the files run in Htseq were:

SRR6040092_counts <- "MUSANGKINGLEAF"
SRR6040093_counts <- "MUSANGKINGROOT"
SRR6040096_counts <- "MUSANGKINGSTEM" 
SRR6040094_counts <- "MUSANGKINGARIL1"
SRR6040095_counts <- "MUSANGKINGARIL2"
SRR6040097_counts <- "MUSANGKINGARIL3"
SRR6156066_counts <- "MONTHONGARIL1"
SRR6156067_counts <- "MONTHONGARIL2"
SRR6156069_counts <- "MONTHONGARIL3"
The script for running Htseq can be found under 'analysis' on GitHub.

The result from Htseq was the distribution of counts per gene.I have given an example of the output from Htseq.

![image](https://github.com/SanthoshRajakumar/genome-analysis/assets/140490852/65c106b6-e072-4282-8af9-f557bbe68408)

Figure 7 - Example of Htseq output


### Differential Expression Analysis

**Differential Expression Analysis-DESeq2**

Deseq2 is a package in R that was used to visualize the differential expression in tissue types and specific durian varieties, especially fruiting (aril) and non-fruiting (leaf, root, stem) tissues. The package was used to perform differential expression analysis, principal component analysis (PCA), and heat maps for all genes. The R script for running Deseq2 can be found under 'code' on this GitHub.

![heatmap](https://github.com/SanthoshRajakumar/genome-analysis/assets/140490852/d088a9a4-4297-4e35-9ca0-dd78c14ef6f0)

Figure 7: Heatmap 

The analysis was to explore the expression patterns of the top 20 most expressed genes, visualized through a heatmap. The depth of the color shows how highly or poorly expressed the gene is, where red is highly expressed and blue is underexpressed.  It's clear that there are some genes that are highly expressed in aril and not in the other plant parts, or the other way around.

One gene that caught my eye was g475, which was very highly expressed in MUSANGKINGARIL1 and MUSANGKINGARIL2 and off in the non-fruit tissues. This could be the gene responsible for the expression of compounds that give the durian fruit it's sulfury, onion-like smell. These genes need not be in the other non-fruit parts and hence are not expressed in the leaf, stem, or root. I did not find the exact function of g475 as there was no data regarding it in the functional annotation result. This might be due to the sequence for g475 may not have shown significant homology to any of the sequences in the databases, or it could be a novel or highly divergent protein that hasn't been discovered yet.

![image](https://github.com/SanthoshRajakumar/genome-analysis/assets/140490852/d4156a9d-2b26-4714-abcf-3e74b8c82a76)

**PCA**

![PCA](https://github.com/SanthoshRajakumar/genome-analysis/assets/140490852/7b893ca3-cce7-4710-bc19-007d93cb768f)

Figure 8: Principal Component Analysis

Principal Component Analysis (PCA) was used to explore the variation in gene expression across different tissues in different varieties of durian, namely Musang King and Monthong. PCA reduces the dimensionality of large data and retains the most significant variance to identify patterns. Each point on the plot corresponds to a specific tissue sample, with its position determined by the first two principal components (PC1 and PC2), which tells about the major variances in the data.

PC1 explains 65% of the variance, capturing the major differences among the samples. PC2 accounts for 22% of the variance.
Both aril samples, Musang King Aril and Monthong Aril (red and blue dots), are separated along PC1 from leaf, root, and stem, which indicates there is unique expression of genes in the arils compared to other tissues.

Musang king non-fruit tissues, i.e. (leaf, root, stem)-(green, orange, and purple dots), cluster closer together, depicting more similar gene expression profiles. However, they are along PC2, indicating differences in gene expression that could be related to their specific functions and environments.

There is a clear difference between the arils and the other tissues, which explains the significant metabolic and developmental differences between these tissue types. What I interpret is that aril sample genes are involved in fruit development, aroma synthesis, and ripening.
Among the non-fruit tissues, gene expression differences are due to specific roles, such as photosynthesis in leaves, nutrient absorption in roots, and structural functions in stems.

The PCA suggests specific genes may be active exclusively in the aril tissues. Researching these genes and pathways related to them can give us some more information about durian.


**VOLCANO PLOT**

![VOLACNO](https://github.com/SanthoshRajakumar/genome-analysis/assets/140490852/73b8a564-4e1e-4519-82fd-4925f4f8df52)

Figure 9- volcano plot shows the difference in expression between Aril and Leaf-Stem-Root data, where Aril is the fruit part and non-fruit (the leaf, stem and root)

The ggplot2 package is used to create a volcano plot. volcano plot is a useful graphical method for displaying statistical significance (-log10 p-value) against the magnitude of change (log2 fold change)

For the volcano plot, results from DESeq2 are extracted and used to compare 'fruit' versus 'non-fruit' tissues.
Points on the plot represent individual genes, with their positions determined by: The x-axis shows the log2 fold change, which indicates the degree of upregulation or downregulation,where greater than 0 indicates upregulation,less than 0 indicates downregulation.
Values close to 0 suggest no change in expression. The y-axis shows the negative logarithm (base 10) of the p-value, indicating the significance of the gene expression difference.

Red points represent genes that are not statistically significant.
Blue points represent genes that are statistically significant.
Gray points (labeled NA) 

In the upper right quadrant, these genes show both a high degree of upregulation and strong statistical significance.
In the upper left quadrant, these genes are both significantly downregulated and statistically significant.
The red points, near zero, indicate genes that do not differ significantly.

Genes that appear on the far right and far left indicate large upregulation and downregulation, respectively. these genes could be the important ones that are responsible for the unique characteristics (taste,smell) of the aril (fruit durian).These genes might be prime candidates for further research. 

### **Conclusion:**

Overall, working with the durian genome was enjoyable, and the obstacles encountered along the way were informative. Though I did not find the same proteins as mentioned in the paper, e.g., proteins involved in sulfur pathways giving the fruit its distinct flavor and smell. I am happy for doing all the steps involved in the project, from  assembly to annotation and finding the Differential expressed genes.



