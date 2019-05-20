#### 1A. Pathoscope Installation (conda)

Recommended installation method is using [**Bioconda**](https://bioconda.github.io). See documentation to activate Bioconda channel.

To create a new conda environment including PathoScope:

```
conda create -n pathoscope python=2.7 pathoscope

# Activate this environment:
conda activate pathoscope
```

This will install dependencies including samtools (<1.0) and bowtie2. Otherwise, to install PathoScope into your current python 2.7 environment:

```
conda install pathoscope
```

#### 1B. Installation (python) 

1B.1 Prerequisite: Need to have python 2.7.3 or later version installed and add python to your PATH variable (Usually already done as part of python installation)
    
1B.2 Change directory to where you downloaded the code 

1B.3 Simply run `python setup.py install` if you want to install globally or  
simply run `python setup.py install --user` if you want to install for the local user.  
If you have never installed another python module before or you do not have python setuptools  
simply run `python install.py`, which will use ez_setup.py to bootstrap the right version of the package installer tooling for you.


