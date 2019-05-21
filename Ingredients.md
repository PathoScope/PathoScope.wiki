## 1. Make sure you have all the ingredients

In this section, we will investigate the microbial content of Sequence Read Archive (SRA) run SRR167721. These data are derived from Lung swab / tissue from titi monkeys with pneumonia published by Chen et al. (2011).
To obtain the proper fastq file, you can go to http://www.ncbi.nlm.nih.gov/sra/ and search for the SRA object SRR167721 as shown below: 

![](https://github.com/PathoScope/PathoScope/blob/master/images/patho_fig3.png)

Then simply follow the on-screen directions to download the data. The SRA uses its own file format (.sra) so you need to convert the resulting file to .fastq. Please [check the SRA toolkit documentation](http://www.ncbi.nlm.nih.gov/books/NBK47540/) for information on how to get and install the appropriate programs to convert from sra to fastq. In particular, you could use the binary version of fastq-dump `fastq-dump SRR167721`. If you haven’t downloaded PathoScope 2.0 yet, please do so using bioconda or at http://sourceforge.net/projects/pathoscope/ and extract the files by issuing something like this:
```
 tar xvf pathoscope_2.0.tar.gz
```
PathoScope is designed to work on Linux-based machines like most computer clusters, all the flavors of Linux (e.g., Ubuntu, OpenSuse, RedHat, etc.), and Apple desktop and laptop machines. If you are a Windows user, it should work just with the standard python setup.
The only PathoScope dependency is Bowtie2; you need to make sure you have it in your $PATH.
You also need Python 2.7.3 or higher installed in your system and added to your PATH variable (usually by default in most systems). Check your Python version by issuing the following command from the terminal:
```
python -V
```
![](https://github.com/PathoScope/PathoScope/blob/master/images/patho_fig4.png)