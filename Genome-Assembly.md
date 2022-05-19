Canu was used to create a genome assembly. 


# ASSEMBLY
Since we are looking to assemble the genome of just Leptospirillum ferriphilum T the expectation was to have just one contig. The result however shows that we have two contigs. Ther larger of the two contigs has a lenght of 2568209 bp which is similar to previous entries of this species [[ * ]](https://www.ncbi.nlm.nih.gov/genome/?term=txid178606[Organism:exp]). The second contig is shorter with a lenght of 55743 bp. An attempt to blast the second contig didn't give any plausable results. In the article they also had two contigs. The second and smaller one predicted to be a putative phage with VIRSorter. For further testing it could be of interest to see if the contig generate in our project also results the same prediction using VIRSorter.

From using canu we do get some other quality details about the input data used. From the trimming we can see that about 98% of our reads get removed. However they only represent such a small part of the total amount of basepairs in our data.

# QUALITY ASSESSMENT
A few different tools were used to asses the quality of the assembly. These were quast, mummer, blast, and artemis act.
## MummerPlot

The plot from running Mummer is shown here. The created assembly is alligned against a reference from the article. Blue means that we have and inversion and red is not in inversed. As can be seen there are two main parts of the created assembly that have both been inversed in comparison to the reference genome. With the exception of these two inversions it seems that the assembly has been assemblied well.

![bild](https://user-images.githubusercontent.com/98015073/169293689-55a6c92c-e932-42c0-b8ee-7d0b5c2ddb61.png)

## nblast and Artemis ACT
Just as in Mummerplot a simmilar result can be seen when running Artemis. The assemvly created is on top and the reference one from the article is on the bottom. Once again the blue referes to an inversion.

![bild](https://user-images.githubusercontent.com/98015073/169301968-63bc3878-894d-446d-a8f3-ce5159e47fb7.png)



