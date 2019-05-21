## 4. The PathoID module 
### Diagram 3:
![](https://github.com/PathoScope/PathoScope/blob/master/images/patho_fig10.png)
         
The PathoID module is the core of the PathoScope pipeline. We have seen dramatic increases in specificity and sensitivity due to PathoID Bayesian read reassignment model (Francis et al. 2013) over other methods. The key is to identify reads with unique alignments and use them to guide the reassignment of reads with ambiguous alignments (diagram 3). 

Let’s try PathoID with our file SRR167721.sam generated previously with PathoMap. Try something like the command below (Check additional options with `python pathoscope.py ID -h`) 
```
$ python pathoscope.py ID -alignFile ../results/SRR167721.sam -fileType sam -outDir ../results -expTag tutorial
``` 
![](https://github.com/PathoScope/PathoScope/blob/master/images/patho_fig11.png)    
              
PathoID is parsing SRR167721.sam and using an Expectation-Maximization (EM) algorithm to search for the best parameter estimates (Maximum a posteriori; MAP) for the proportion of mapped reads (pi; theta). PathoID prior distributions and starting values are meant to work for most situations, however, you could use the arguments -piPrior and -thetaPrior to modify these. Also, to control the parameters of the EM algorithm you could do so by using -emEpsilon, -maxIter, and -scoreCutoff options.

Let’s look at our outfile from PathoID. Go ahead and open tutorial-sam-report.tsv in a text editor or spreadsheet software.

![](https://github.com/PathoScope/PathoScope/blob/master/images/patho_fig12.png)
     
The first row in this file tells you how many reads were aligned and how many genomes were mapped. In our example above, you can see that 69,621 reads (out of 12.4 Million; 0.56%) mapped 2,156 genomes. Then, from row 2 down you have a ranking of hits ordered ascendingly according to the proportion of mapped reads (Final Guess).

‘Final guess’ represents the proportion of reads that are mapped to the genome in Column 1 (reads aligning to multiple genomes are assigned proportionally) after pathoscope reassignment is performed.

‘Final Best Hit’ represents the percentage of reads that are mapped to the genome in Column 1 after assigning each read uniquely to the genome with the highest score and a er pathoscope reassignment is performed.

‘Final Best Hit Read Numbers’ represents the number of best hit reads that are mapped to the genome in Column 1 (may include a fraction when a read is aligned to multiple top hit genomes with the same highest score) and after pathoscope reassignment is performed.

In our example above, you can see that all the genomes are coded according to their taxon ID as in GenBank taxonomy database. When you use PathoDB in combination with PathoReport, you get richer and more informative outfiles that include lineage information at different taxonomic levels.

As you can see most of the reads from SRR167721.fastq (92%) mapped Titi Monkey Adenovirus ECC-2011 as reported by Chen et al. 2011. The second best hit only gets 2.7% of mapped reads, making it obvious that the dominant viral species is Titi Monkey Adenovirus.