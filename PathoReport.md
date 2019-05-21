## 5. The PathoReport Module
This module will make use of the inferences from PathoID combined to organismal information from MySQL database to produce rich XML reports. Just check out PathoReport options by issuing:
```
python pathoscope.py REP -h
```

![](https://github.com/PathoScope/PathoScope/blob/master/images/patho_fig13.png)

PathoReport applies a cutoff based on when the level1 (>= 0.5) and level2 (0.01 < level2 < 0.5) best hit reads proportion for a genome falls to 0 and when the final proportion of genomes is less than 1%. This is meant to reduce noise in the results that comes from genomes whose read proportions are extremely minor, so the final report is cleaner. Also remember that as in most analyses of sequence data, the idea of Garbage In, Garbage Out (GIGO) holds true for PathoScope. We have developed another optional module, PathoQC, that uses some third-party software to perform automatic quality control on your raw fastq files. Please check it out at http://jlab.bu.edu/software/.