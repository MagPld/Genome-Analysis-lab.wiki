## AIM

The aim of this project is to try and reproduce the results from the analysis of data from the article [Multi-omics Reveals the Lifestyle of the Acidophilic, Mineral-Oxidizing Model Species Leptospirillum ferriphilum T](https://pubmed.ncbi.nlm.nih.gov/29150517/) based on the raw data they produced. In that study the data produced came from the Leptopsirillum ferriphilum type strain. The data included was genomic-, transcriptomic- and proteomic-data. In this project however we are only interested in the genomic- and transcriptomic-data.

The main goals are:
* To assemble a complete circular genome of the Leptopsirillum ferriphilum type strain.
* To asses the quality of this assembly.
* To annotate the genome for both structural and functional components.
* To do a synteny check with other closely related genomes. Firstly, accesable genomes of other strains of Leptospirillum ferriphilum will be used.
* To map and count the RNA-seq reads and then use them to analyse differential expression between cultures that have grown in a medium with ferrous iron and cultures that has grown in a medium chalcopyrite (CuFeS2).


## ANALYSES AND SOFTWARE

The scheme bellow displays the overall workflow for the project. It includes the different analyses as well as the different file formats that will be extracted and used in another analysis tool. For a further description of the different programs and analyses perfomed a list following this workflow has also been created bellow.

<img src="https://user-images.githubusercontent.com/98015073/167161841-54c7581e-0f70-45a5-87ab-efac6a9335e6.png" alt="drawing" width="700"/>


1.  **DNA assembly - Canu**

Estimated time: ~11,5 h (2 cores) 

The raw sequecning data of the DNA from PacBio SMRT sequencing is aligned as well as quality checked. Since read quality control is already performed with Canu no extra tool is neccesary to use. This process is the longest in terms of estimated run time. It's important to get this analysis up and running as soon as possible to be able to finish everything that needs to be done for the first checkpoint.




2.  **Assembly evaluation - Quast and MUMmerplot** 

Estimated time:
Quast <15 min, 
MUMmerplot <5 min

Two different tools with will be used to analyse the generated assembly from canu. The first one is Quast which will compute various metrics for our assembly. MUMmerplot is the second one which will be used to compare the generated assemply with an already existing one for the same species. The reason as to why both tools is that they provide different information and is complementary to eachother.

3.  **Annotation - Prokka**

Estimated time: <5 min

Prokka will be used to anotate functional and structural regions.


4.  **Synteny check - Using BLAST**

Estimated time: <5 min

To analyse synteny BLAST will be used to compare the generated genome assembly with already excisitng complete geneomes for the same species available in the NCBI database.

5.  **Quality controll of raw transcrimptomic data - FastQC**

Estimates time: ~ 15 min per file

Before doing any kind of preprocessing firstly the raw transcriptomic data will be quality checked. To be able to clean up the data for further analysis and trim the data, this is an important step. The same quality check will also be done on the files after they have gone through trimming to make sure that the files have a better quality.


6.  **RNA reads preprocessing - Trimmomatic**

Estimated time: ~ 15 min per file (2 cores)

The raw RNA data files will first need to be trimmed before they are used in further analysis. This will be done using trimmomatic. Pay special attention to the order of the settings when running this program.


7.  **Mapping/aligner -  BWA**

Estimated time: ~ 5 h (2 cores)

The different reads after having been trimmed will now need to be mapped against the genome generated earlier in the process. BWA is the program that will be used for this task.

`bwa mem genome.fa reads.fastq | samtools sort -o output.bam -` can be used since we are only interested in the BAM file and SAM files take up a lot of space.


8. **Differential expression - Read counting(HTSeq) and Comparison(Deseq2)**

Estimated time: HTSeq ~ 8 h, Deseq2 uncertain *

The differential expression analysis used to compare the cultures grown in different mediums is done in two steps. Firstly HTSeq will be used to count the amount of reads that map to different genomic features. Then Deseq2 will be used to perform the actual differential expression. Deseq2 is an R package and will require installation. *The time for Deseq is set to uncertain because it will require writing a script and it's hard to estimate the time for creating and running the script.



## TIMEFRAME

To make sure that the project is completed in time some check points have been created. Since some of the analyses have rather long run times, these check points will make sure that the project is progressing as it should to make sure it can be finished on time.

* 29/3 - Project plan completed

* 19/4 - DNA assembly, Assembly evaluation, Annotation

* 27/4 - Synteny check

* 11/5 - RNA mapping and Differential expression analysis

* 18/5 - Completed project and Oral presentation

## ORGANIZATION

The organinzation of data will be structured as pictured bellow.

The batch files in the code folder will be named after the software run. All the data files will contain their original ERR number through all the steps so as to make it easier to keep track of which file belong to which sample. This is extra crucial since the samples are taken under different conditions and it's neccesary to know which is which when doing the differential expression.


genome_analyses/  
├── analyses  
│ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ├── 01_genome_assembly  
│ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; │ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; └── evaluation   
│ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ├── 02_annotation  
│ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ├── 03_preproccesing   
│ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ├── 04_mapping  
│ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ├── 05_counting  
│ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; └── 06_Differential expression  
├── code  
└── data  
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ├── README.txt  
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; └── Raw_Data   

Since the space available on uppmax is 32gb and therefore very limited the handling of the data is extremely important. Some of the files are very big in size and as such they will be kept in a compressed format when not in use to reduce their sized. As part of the code pipeline run in the analyses the files will instead be decompressed temporarily.
