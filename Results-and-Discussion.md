**Data provided**


Illumina_data: - paired/unpaired,forword/backword(Musang King fruit stalk)

SRR6058604_scaffold_06.1P.fastq.gz

SRR6058604_scaffold_06.1U.fastq.gz

SRR6058604_scaffold_06.2P.fastq.gz

SRR6058604_scaffold_06.2U.fastq.gz


pacbio_data: - Musang King fruit stalk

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

**Pre processing and Quality Controls**
**FastQC**

I worked on the untrimmed DNA and trimmed RNAseq data called Scaffold06 and I created soft links to my home folder /home/sara1634/genome-analysis


From the transcriptome data, there are untrimmed and trimmed data.The trimmed reads that had been provided had already been trimmed. The quality of the untrimmed data was assessed before trimming with FastQC: 

![image](https://github.com/SanthoshRajakumar/genome-analysis/assets/140490852/2488ee42-c995-45d3-92aa-73bd2f3e0d5b)

FIGURE1:FastQC report before trimming

The FastQC of the untrimmed file provides several insights into the quality of the sequencing data. The sequencing run has produced a high volume of data with generally good quality, but we can see that at the ends of the reads, the quality diminishes, and there is a high possibility of Illumina adapters.



![image](https://github.com/SanthoshRajakumar/genome-analysis/assets/140490852/e020b90e-0de1-48b7-b47f-b15b50038cf5)

FIGURE2:FastQC report after trimming

The preprocessing using trimmomatic performed on the data appears to be effective in removing lower-quality bases without significantly affecting the total number of reads or the overall integrity of the data. 


**Flye**

The assembly was carried out with software called Flye. Flye is a de novo assembler for long reads (PacBio and Nanopore). It can be used on any genome, from small bacterial genomes to large eukaryotic genome assemblies.Flye is designed to assemble large genomes by producing high-quality contiguous sequences. Flye operates through several stages, including error correction, disjoint assembly, and repeat resolution to achieve consensus sequences.
I chose the Flye assembler for its robust handling of long reads and its specialized algorithms for resolving repetitive regions. Flye's ability to construct accurate and contiguous assemblies from long reads makes it ideal for complex genomes. Moreover, Flye automatically manages computational resources, efficiently scaling to use available resources, which ensures optimal use of hardware during the assembly process.

The shell script that I ran for flye assembly is in the code section of this git with the name 'flye_script.sh' and the main command for running the command is as below:

flye --pacbio-raw /home/sara1634/genome-analysis/raw_data/4_Tean_Teh_2017/pacbio_data/SRR6037732_scaffold_06.fq.gz \
--genome-size 30m \
--out-dir /home/sara1634/genome-analysis/results/flye_results \
--threads 4

**BWA**

After the assembly the software BWA was used to align the Illumina reads to the PacBio assembly. The assembly file was indexed. It is a software package that maps low-divergent sequences to a much larger reference genome that it has built in. BWA outputs alignment in sam format.I gave in the PacBio contigs and Illumina files all in FASTQ format as input to the BWA aligner.

The following is my BWA command: bwa index /home/sara1634/genome-analysis/results/flye_results/assembly.fasta

bwa index /home/sara1634/genome-analysis/results/flye_results/assembly.fasta

bwa mem /home/sara1634/genome-analysis/results/flye_results/assembly.fasta \
/home/sara1634/genome-analysis/raw_data/4_Tean_Teh_2017/illumina_data/SRR6058604_scaffold_06.1P.fastq.gz \
/home/sara1634/genome-analysis/raw_data/4_Tean_Teh_2017/illumina_data/SRR6058604_scaffold_06.2P.fastq.gz > /home/sara1634/genome-analysis/results/bwa_results/bwa_mapping_scaffold6.sam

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

FIGURE3- Quast report before pilon correction

This assembly have a good level of continuity and coverage, evidenced by a high N50 and a large largest contig, along with having no gaps and mismatches. Presence of several smaller contigs (as inferred from the total number of 537 contigs) suggests there might still be areas of the genome that are less well assembled. 

![image](https://github.com/SanthoshRajakumar/genome-analysis/assets/140490852/1646dc15-113c-4bb9-878f-8592a3c006ec)

FIGURE3- Quast report before pilon correction

This figure depicts that the assembly has good continuity with apt N50 and L75 values, alongside the presence of a very large contig, suggesting contiguity.The total length being close to the expected genome size suggests good coverage of the genome.
Despite the presence of large contigs, the relatively high total number of contigs (537) suggests there may still be room to reduce fragmentation.

The second Quast report shows very similar metrics to the first, with minor adjustments in total length and N50 which is due to the pilon correction.The stability in key metrics like the number of contigs, L75, and the size of the largest contig suggest that the overall architecture of the assembly has not changed significantly.
Both assemblies appear to be of high quality, with large contigs, good coverage, and high accuracy as indicated by the lack of mismatches.
The cummulative plot shows that we have very few long contigs that make up a large amount of the the assembly and a lot of short contigs . The reason for this can be due to specific regions containing a lot of repetitive sequences.







