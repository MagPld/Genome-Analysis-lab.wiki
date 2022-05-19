# Mapping
To map the reads to the assembly BWA is used. For ever sample both of the paired files are sent in together with the function:

`bwa mem 01_genome_assembly/genome_assembly.contigs.fasta $f ${f/P1/P2} -t 2 | samtools sort -o 04_2_mapping/${f:26:10}_mapped.bam`

Where $f is the 1P, the forward strand, file. 2P is then the reversed strand.
This is done for every sample and the output is named with the same indentification code as the input files to make sure they are labeled correctly.


# Read Counting

HTseq is used to count how many reads have been found for the annotated regions. One of the input parameters to the tool is -t CDS. With this only the genes annotated with CDS will be selected. This means that any rRNA or tRNA reads for example are excluded from the analysis. Since the interest lies more in the CDS than how the expression of rRNA changes this is a good thing and means there is no need to clean that data when looking at the differential expression in later steps.

From the different files we get some statistics.


| Sample  | No feature | Ambiguous | Too low aQual | Not aligned | Alignemnt not unique |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| ERR2036629 | 2283013  | 230935  | 18171229  | 93695 | 0 |
| ERR2036630 | 2353071  | 147006 | 18723566  | 90541| 0 |
| ERR2036631 | 1720183  | 1613040 | 611387  | 4621751 | 0  |
| ERR2036632 | 2205084  | 1495052 | 694812 | 4360555 | 0 |
| ERR2036633 | 2434989  | 191621  | 18792479 | 53139 | 0 |

What is interesting to note here is that the samples ERR2036631 and ERR2036632 have a lot less too low aQual in comparison to the other three samples, but also a lot more that are not aligned. These two files are the batch samples.


# Expression Analysis

The expression analysis is run in r with the DESeq2 tool.

The first thing to look at is the plotMA. The blue represents all genes with a significant change in expression between the two diffrent sample types. As can be seen there is a change in the expression of a lot of genes between the batch the the continous.

![bild](https://user-images.githubusercontent.com/98015073/169346448-ce6b29f2-5b17-4204-924f-856ad740f75a.png)

To be able to analyse any pattern between different functional groups first the genes would have to be grouped together. However that has not been done now, but is a suggestion for further improvement. Instead a few of the top log2 changes, with a p-value bellow 0.05, are listed here. Only genes with annotations have been picked to this list. There are more genes that might have shown a larger difference but were annotated as "hypothetical protein" and were therefore not selected in this example list.

Positive Fold change. In other words an increased expression in the continous samples.
| Gene Name | Product | Function | LogFC | Box-plot |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| aprB | Adenylylsulfate reductase subunit beta |  Sulfur metabolism | 4.490 | ![bild](https://user-images.githubusercontent.com/98015073/169348828-865b0daa-82bd-4351-9bd4-6c86b36e7a29.png) |
| aprA | Adenylylsulfate reductase subunit alpha | Sulfur metabolism | 4.480  | ![bild](https://user-images.githubusercontent.com/98015073/169349264-7cf229e7-8a97-4544-b67d-623a6bf4af7e.png)|
| sir | Sulfite reductase [ferredoxin]  | Sulfur metabolism | 3.390  | ![bild](https://user-images.githubusercontent.com/98015073/169350713-ad9451ae-169c-45aa-b7ba-9ee9ad05b3f9.png) |
| ectC | L-ectoine synthase  | Oxidative stress response | 3.390 | ![bild](https://user-images.githubusercontent.com/98015073/169351810-b7396561-f8e3-4ab7-8f3e-e992cc334739.png) |
| ectB | Diaminobutyrate--2-oxoglutarate transaminase  | Oxidative stress response | 2.100 | ![bild](https://user-images.githubusercontent.com/98015073/169352805-225db1ee-43e0-466d-82e0-4f6d1a0b9d2c.png) |

    



Negative Fold change. In other words a increased expression in the batch samples.

| Gene Name | Product | Function | LogFC | Box-plot |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| ccoN1_1 | cytochrome c oxidase subunit CcoN1 |  Energy conservation | -4.200 | ![bild](https://user-images.githubusercontent.com/98015073/169393610-0430eb53-8850-4997-af38-979274b722a7.png) |
| cusB_1 | Cation efflux system protein CusB | Copper/Silver resistance | -4.170  | ![bild](https://user-images.githubusercontent.com/98015073/169394290-02a17d07-c2dd-4ac4-9f1f-83045d86ff14.png) |
| flhF | Flagellar biosynthesis protein FlhF  | Motility | -3.720  | ![bild](https://user-images.githubusercontent.com/98015073/169394952-ef7147a3-6c41-4663-bd9a-325d25ee0ccc.png)|
| ylxH | Flagellum site-determining protein YlxH | Motility | -3.690| ![bild](https://user-images.githubusercontent.com/98015073/169394966-c89bb974-11b1-4de6-a63b-c137123fa7a6.png) |
| flhA | Flagellar biosynthesis protein FlhA  | Motility | -3.630 | ![bild](https://user-images.githubusercontent.com/98015073/169394996-cfeea3e6-0d55-4098-9b43-ef6e41623102.png) |

