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

I worked on the untrimmed DNA and trimmed RNAseq data called Scaffold06 and I created soft links to my home folder /home/sara1634/genome-analysis


From the transcriptome data, there are untrimmed and trimmed data.The trimmed reads that had been provided had already been trimmed. The quality of the untrimmed data was assessed before trimming with FastQC: 

![image](https://github.com/SanthoshRajakumar/genome-analysis/assets/140490852/2488ee42-c995-45d3-92aa-73bd2f3e0d5b)

FIGURE1:FastQC report before trimming

The FastQC of the untrimmed file provides several insights into the quality of the sequencing data. The sequencing run has produced a high volume of data with generally good quality, but we can see that at the ends of the reads, the quality diminishes, and there is a high possibility of Illumina adapters.



![image](https://github.com/SanthoshRajakumar/genome-analysis/assets/140490852/e020b90e-0de1-48b7-b47f-b15b50038cf5)

FIGURE2:FastQC report after trimming

The preprocessing using trimmomatic performed on the data appears to be effective in removing lower-quality bases without significantly affecting the total number of reads or the overall integrity of the data. 
