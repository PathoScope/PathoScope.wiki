4.  e PathoID module Diagram 3:
                                        PathoMap
Alignment File (sam)
ti|904343|org|S_epidermis_VCU127|gi|41868372
ti|904343|org|S_epidermis_VCU127|gi|41868370
ti|904343|org|S_epidermis_VCU127|gi|41868371
ti|176280|org|S_epidermis_ATCC|gi|27466918
Reference Genome
PathoID
Read Reassignment Algorithm
ti|904343|org|S_epidermis_VCU127
Step 1: Genomes with common taxon IDs are treated as the same organism
ti|176280|org|S_epidermis_ATCC
Step 2: Ambiguously aligned reads are remapped to most probable
genome of origin
Read with only one alignment
Updated Alignment File (sam)
ti|904343|org|S_epidermis_VCU127|gi|41868372
ti|904343|org|S_epidermis_VCU127|gi|41868370
ti|904343|org|S_epidermis_VCU127|gi|41868371
ti|176280|org|S_epidermis_ATCC|gi|27466918
Read with ambiguous alignment
PathoReport
                   e PathoID module is the core of the PathoScope pipeline. We have seen dramatic increases in speci city and sensitivity due to PathoID Bayesian read reassignment model (Francis et al. 2013) over other methods.  e key is to identify reads with unique alignments and use them to guide the reassignment of reads with ambiguous alignments (diagram 3).
Let’s try PathoID with our  le SRR167721.sam generated previously with PathoMap. Try something like the command below (Check additional options with python pathoscope.py ID -h)
$ python pathoscope.py ID -alignFile ../results/SRR167721.sam - leType
sam -outDir ../results -expTag tutorial
          12
PathoID is parsing SRR167721.sam and using an Expectation-Maximization (EM) algorithm to search for the best parameter estimates (Maximum a posteriori; MAP) for the proportion of mapped reads (pi; theta). PathoID prior distributions and starting values are meant to work for most situations, however, you could use the argu- ments -piPrior and -thetaPrior to modify these. Also, to control the parameters of the EM algorithm you could do so by using -emEpsilon, -maxIter, and -scoreCuto  options.
Let’s look at our out le from PathoID. Go ahead and open tutorial-sam-report.tsv in a text editor or spreadsheet so ware.
 e  rst row in this  le tells you how many reads were aligned and how many genomes were mapped. In our example above, you can see that 69,621 reads (out of 12.4 Million; 0.56%) mapped 2,156 genomes.  en, from row 2 down you have a ranking of hits ordered ascendently according to the proportion of mapped reads (Final Guess).
‘Final guess’ represent the proportion of reads that are mapped to the genome in Column 1 (reads aligning to multiple genomes are assigned proportionally) a er pathoscope reassignment is performed.
‘Final Best Hit’ represents the percentage of reads that are mapped to the genome in Column 1 a er assigning each read uniquely to the genome with the highest score and a er pathoscope reassignment is performed.
‘Final Best Hit Read Numbers’ represent the number of best hit reads that are mapped to the genome in Column 1 (may include a fraction when a read is aligned to multiple top hit genomes with the same highest score) and a er pathoscope reassignment is performed.
In our example above, you can see that all the genomes are coded according to their taxon ID as in GenBank taxonomy database. When you use PathoDB in combination with PathoReport, you get richer and more infor- mative out les that include lineage information at di erent taxonomic levels.
 13
As you can see most of the reads from SRR167721.fastq (92%) mapped Titi Monkey Adenovirus ECC-2011 as reported by Chen et al. 2011.  e second best hit only gets 2.7% of mapped reads, making it obvious that the dominant viral species is Titi Monkey Adenovirus.