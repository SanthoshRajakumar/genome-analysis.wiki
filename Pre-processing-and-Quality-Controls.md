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

Flye is a de novo assembler for long reads (PacBio and Nanopore). It can be
used on any genome, from small bacterial genomes to large eukaryotic
genome assemblies.
I used Canu assembler which specializes in assembling PacBio sequences. It operates in three phases: correction, trimming and assembly. The correction phase includes improving the accuracy of bases in reads, the trimming phase trim reads to the portion that appears to be high-quality sequence, removing suspicious regions and the assembly phase orderr the reads into contigs, generate consensus sequences and create graphs of alternate paths. The input to canu was the Illumina corrected PacBio reads (Figure 2) that I gave in FASTQ format. The reason why I chose canu assembly is because it auto-detects computational resources and scales itself to fit, using all of the resources available and this made it reasonable for the size of my assembly.

The shell script that I ran for canu assembly is in the code section of this git with the name 'canu_scaffold6.sh' and the main command for running command is as below:

canu -p pacbio_assembly_scaffold6_190423 -d /home/yuvarani/genomeanalysis/pacbio/pacbio_results/pacbio_assembly_scaffold6_190423 genomeSize=30M -pacbio-raw /home/yuvarani/genomeanalysis/pacbio/pacbio_scaffold6_rawdata.fq.gz

All the results and corresponding screenshots are in the "Results" page.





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





