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

**DNA assembly - Canu** 
Estimated time: ~11,5 h (2 cores) 
The raw sequecning data of the DNA from PacBio SMRT sequencing is aligned as well as quality checked. Since read quality control is already performed with Canu no extra tool is neccesary to use.



**Assembly evaluation - Quast and MUMmerplot** 
Estimated time:
Quast <15 min
MUMmerplot <5 min
Two different tools with will be used to analyse the generated assembly from canu. The first one is Quast which will compute various metrics for our assembly. MUMmerplot is the second one which will be used to compare the generated assemply with an already existing one for the same species. The reason as to why both tools is that they provide different information and is complementary to eachother.

**Annotation - Prokka**
Estimated time: <5 min



Synteny check - Using BLAST
RNA reads preprocessing - Trimmomatic
Mapping/aligner -  BWA

Differential expression:
Read counting - HTSeq
Comparrison - Deseq2


Reads preprocessing - Trimmomatic
DNA assembly - Canu
Assembly evaluation - Quast
Annotation - Prokka
Aligner - BWA


DESeq2



## TIMEFRAME

## ORGANIZATION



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