## AIM

What is the aim of your project? What question(s) do you want to answer with your
research?

The aim of this project is to try and reproduce the results from the analysis of data from the article [Multi-omics Reveals the Lifestyle of the Acidophilic, Mineral-Oxidizing Model Species Leptospirillum ferriphilum T](https://pubmed.ncbi.nlm.nih.gov/29150517/) based on the raw data they produced. In that study the data produced came from the Leptopsirillum ferriphilum type strain. The data included was genomic-, transcriptomic- and proteomic-data. In this project however we are only interested in the genomic- and transcriptomic-data.

The main goals are:
* To assemble a complete circular genome of the Leptopsirillum ferriphilum type strain.
* To asses the quality of this assembly.
* To annotate the genome for both structural and functional components.
* To do a synteny check with other closely related genomes. Firstly, accesable genomes of other strains of Leptospirillum ferriphilum will be used.
* To map and count the RNA-seq reads and then use them to analyse differential expression between cultures that have grown in a medium with ferrous iron and cultures that has grown in a medium chalcopyrite (CuFeS2).


## DATA



## ANALYSES AND SOFTWARE

The scheme bellow displays the overall workflow for the project. It includes the different analyses as well as the different file formats that will be extracted and used in another analysis tool. For a further description of the different programs and analyses perfomed a list following this workflow has also been created bellow.

<img src="https://user-images.githubusercontent.com/98015073/160612453-93a22683-dbcb-4737-8a83-aea72032f217.png" alt="drawing" width="700"/>


* **DNA assembly - Canu**

Estimated time: ~11,5 h (2 cores) 

The raw sequecning data of the DNA from PacBio SMRT sequencing is aligned as well as quality checked. Since read quality control is already performed with Canu no extra tool is neccesary to use.




* **Assembly evaluation - Quast and MUMmerplot** 

Estimated time:
Quast <15 min, 
MUMmerplot <5 min

Two different tools with will be used to analyse the generated assembly from canu. The first one is Quast which will compute various metrics for our assembly. MUMmerplot is the second one which will be used to compare the generated assemply with an already existing one for the same species. The reason as to why both tools is that they provide different information and is complementary to eachother.

* **Annotation - Prokka**

Estimated time: <5 min

Prokka will be used to anotate functional and structural regions.


* **Synteny check - Using BLAST**

Estimated time: uncertain

To analyse synteny BLAST will be used to compare the generated genome assembly with already excisitng complete geneomes for the same species available in the NCBI database.


* **RNA reads preprocessing - Trimmomatic**

Estimated time: ~ 15 min per file (2 cores)

The raw RNA data files will first need to be trimmed before they are used in further analysis. This will be done using trimmomatic. Pay special attention to the order of the settings when running this program.


* **Mapping/aligner -  BWA**

Estimated time: ~ 5 h (2 cores)

The different reads after having been trimmed will now need to be mapped against the genome generated earlier in the process. BWA is the program that will be used for this task.

`bwa mem genome.fa reads.fastq | samtools sort -o output.bam -` can be used since we are only interested in the BAM file and SAM files take up a lot of space.


* **Differential expression - Read counting(HTSeq) and Comparison(Deseq2)**

Estimated time: HTSeq ~ 8 h, Deseq2 uncertain

The differential expression analysis used to compare the cultures grown in different mediums is done in two steps. Firstly HTSeq will be used to count the amount of reads that map to different genomic features. Then Deseq2 will be used to perform the actual differential expression. Deseq2 is an R package and will require installation.



## TIMEFRAME

To make sure that the project is completed in time some check points have been created. Since some of the analyses have rather long run times, these check points will make sure that the project is progressing as it should to make sure it can be finished on time.

* 29/3 - Project plan completed

* 19/4 - DNA assembly, Assembly evaluation, Annotation

* 27/4 - Synteny check

* 11/5 - RNA mapping and Differential expression analysis

* 18/5 - Completed project and Oral presentation

## ORGANIZATION


`genome_analyses/  
├── analyses  /n
│    ├── 01_genome_assembly  
│    │     └── evaluation   
│    ├── 02_annotation  
│    ├── 03_preproccesing   
│    ├── 04_mapping  
│    ├── 05_counting  
│    └── 06_Differential expression  
├── code  
└── data  
│  │  ├── Raw Data   
`

genome_analyses/  
├── analyses  
│    ├── 01_genome_assembly  
│    │     └── evaluation   
│    ├── 02_annotation  
│    ├── 03_preproccesing   
│    ├── 04_mapping  
│    ├── 05_counting  
│    └── 06_Differential expression  
├── code  
└── data  
│  │  ├── Raw Data   



What is the aim of your project? What question(s) do you want to answer with your
research?
● What type of analyses will you perform in order to answer these questions? And in
which order? Which softwares will you use? Are there any time bottlenecks? If so,
can you identify any analyses that will require longer times?
● What is the time frame for your project? Can you define some time checkpoints for
when you should have finished certain analyses? When do you need to have finished
running all the softwares so you can start to analyze the data?
● What types of data will you be handling? How much space do you need in order to
store the data? (You might not know that in advance, but pay attention to this as you
work and manage your available space!)
● How will you organize your data? (see “Project Organization”