Preprocessing was done using trimmomatic. Before and after trimmomatic was run a fastQC was done on all the files to see how the quality changed. MutliQC was then used to summarize the result from fastQC for a better overview.



Before trimming this is the result from FastQC.
![bild](https://user-images.githubusercontent.com/98015073/169314140-25985686-30ca-4f98-916c-cdff48555033.png)


Post trimming looks like this. Worth noting is that for each file name on the right hand side we first have the paired end one and then the unpaired one after. Looking at the per tile sequence quality then shows that all the paired end files passed the quality test. When proceding with the next step only the paired end files are going to be used. As such it's their quality we are most interested in looking at.
![bild](https://user-images.githubusercontent.com/98015073/169313299-8c359300-6e0f-4eca-83aa-7280bcf1be38.png)

When comparing the before and after the per base sequence quality has gone up as well as the per tile sequence quality. The adapter contents have also improved for all the data. Hwoevert he sequence length distrubution has gone down in quality due to the trimming.