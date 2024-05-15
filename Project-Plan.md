This section describes the project plan. 

**Introduction**

This project aims to replicate the study "The draft genome of tropical fruit durian (Durio zibethinus)" by Teh et al.(2017). The project is part of the course Genome Analysis (1MB462) 

**Overview of the project**

**Goals**

The goal is to replicate the study "The draft genome of tropical fruit durian (Durio zibethinus)" focusing on understanding the genetic makeup of the durian fruit, which is significant due to its economic impact in China and Southeast Asia. 

Get a better understanding of how to use bioinformatic tools and when to apply them.

The goal is to learn how to process and interpret genetic data, with a keen interest in investigating the durian fruit's distinctive traits through transcriptomic analysis, and to get biologically interpretable results that are similar to the results from the paper like regarding gene expression differences between fruit and non-fruit parts of the Durio zibethinus Musang King cultivar.

Scaffold 6 will be used for this project.

**Type of sample**

Genome assembly: The samples used in the genomic analysis are DNA from the stalk in D.zibethinus Musang King durian fruit. These samples were taken from a plantation in West Malaysia.

Transcriptomics and differential expression: The samples used in the transcriptomics analysis are from aril, stem, root and leaf from D.zibethinus Musang King durian fruit.

**Type of data**

Genomic data: For the genome assembly, PacBio reads together with Illumina reads will be used. The samples for this were taken from the stems of the durian fruit. 
Transcriptomic data: The transcription analysis was made from Illumina reads of RNA samples taken from fruit aril, root, stem and leaves.


**Pipeline**

![DNA raw data (1)](https://github.com/SanthoshRajakumar/genome-analysis/assets/140490852/0e7f637a-8056-4483-869e-d4b1773d7281)


A brief overview of the project workflow can be seen in Figure 1.

**Analyses/Softwares**

Reads preprocessing: trimming + quality check, before and after (Trimmomatic, FastQC)
Genome assembly using PacBio reads (Canu)
Correction of the assembly using Illumina reads (Pilon)
Assessing the quality of the assembly (Quast)
Annotate the structure and functions of the genome (Braker)
Alignment (BWA)
Mapping (STAR)
AssemblyMasking (RepeatMasker)
Differential expression analyses: (Htseq-count features, Deseq2-comparison)

**Data management plan**

The data used in this project is the real data from the article ‘The draft genome of tropical fruit durian (Durio zibethinus)’ and the meta data is taken from NCBI Sequence Read Archive (SRA).
Keeping the data organized will be a good practice for this project since it makes everything a bit easier. Everything will be carefully named in a clear way.Big data files will be compressed/made to soft links and unnecessary files will be moved to my local computer or deleted. Metadata will be stored in a libreoffice spreadsheet in my laptop. All the raw data and analysis data will be stored and analysed in UPPMAX since UPPMAX offers large storage space and power.All code written for the project will be hosted on GitHub. Github will also be the place where all documentation of analysis, methods,, and results will be gathered. I.e., GitHub will consist of commented code, all documentation related to the project and the project plan . I will separate data as (metadata, raw data and trimmed data), code, and analyses (trimming software, genome assembly and structural annotation).My plan for very long running times is to try and run the analyses over the night or the weekend by sending batch jobs. I will also take time to document the project and what I have done.

**Time frame**

**Potential time bottlenecks**

All the planned analysis in this project takes some time. The biggest time bottleneck is the Genome assembly with Canu ,which takes 17h. 
Following the time plan should not be an issue.
To effectively manage my time, I plan to follow the deadlines suggested in the lab manual.
 
Table 1 shows a time frame table for the estimated times of each analysis and the planned days of running softwares/analyses.

<b style="font-weight:normal;" id="docs-internal-guid-867a1d79-7fff-d426-4a23-e7e9fa6a277a"><div dir="ltr" style="margin-left:0pt;" align="left">
Analysis | Estimated Time | Day
-- | -- | --
Reads preprocessing - FastQC, Trimmomatic | 3min, 10min (2 cores) | 4/4
Genome assembly - Canu | 17h | 6/4
Alignment - BWA | 1h (2 cores) | 7/4
Assembly correction - Pilon | 30min (2 cores) | 8/4
Masking-Repeatmasker | 30 mins (4 cores) | 8/4
Assembly quality assessment - Quast | 15 min (1 cores) | 9/4
RNA mapping/alignment - STAR | 15 min (8 cores) | 11/4
Annotation - Braker | 1 h (2 cores) | 19/4
Counts- Htseq | 5min (1 core) | 1/5
Differential expression analyses-DEseq2 | Few minutes | 6/5

</div></b>


