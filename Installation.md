#### 1A. Pathoscope Installation (conda)

[![install with bioconda](https://img.shields.io/badge/install%20with-bioconda-brightgreen.svg?style=flat)](http://bioconda.github.io/recipes/pathoscope/README.html)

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

1B.1 Prerequisite: Need to have python 2.7.3 or later version installed and add python to your PATH variable (Usually already done as part of python installation). Alternatively, you could use an older version of Python provided that you install the [argparse module](https://pypi.python.org/pypi/argparse)

1. Go to [http://sourceforge.net/projects/pathoscope/](http://sourceforge.net/projects/pathoscope/) and download the latest version of PathoScope 

2. Change directory to your download folder and extract the compressed  le, e.g.,
```
tar xvf pathoscope_2.0.tar.gz
```
    
1B.2 Change directory to where you downloaded the code 

1B.3 Simply run `python setup.py install` if you want to install globally or  
simply run `python setup.py install --user` if you want to install for the local user.  
If you have never installed another python module before or you do not have python setuptools  
simply run `python install.py`, which will use ez_setup.py to bootstrap the right version of the package installer tooling for you.

#### 2. Testing installation

Change directory to where you extracted the package and simply run `pathoscope -h` after installation as above or  
`python pathoscope/pathoscope2.py -h` for top level usage information.

- Run `pathoscope LIB -h` for detailed usage information to run patholib.
- Run `pathoscope MAP -h` for detailed usage information to run pathomap.
- Run `pathoscope ID -h` for detailed usage information to run pathoid.
- Run `pathoscope REP -h` for detailed usage information to run pathoreport.  
If you have installed the PathoQC submodule:
- Run `pathoscope QC -h` for detailed usage information to run pathoqc.

There are also some unit tests for testing the validity of the functions. 

1. Change directory to `pathoscope/pathomap/bowtie2wrapper/unittest` and simply run `python testBowtie2Wrap.py`.
2. Change directory to `pathoscope/pathoid/unittest` and simply run `python testPathoID.py`.

Note: since NCBI is migrating from GI to TI taxon ids one should use the following script https://github.com/microgenomics/pasteTaxID to convert the ids prior to running the LIB command. 

There is a sample alignment  file called [MAP_3852_align.sam](MAP_3852_align.sam) that is included with this package in the example folder to test PathoID and PathoReport modules.

3. Generate TSV(Tab Separated Value) file Report that can be opened in Excel and an updated alignment file: 
```
python pathoscope/pathoscope.py ID -alignFile example/MAP_3852_align.sam -expTag 3852 -outDir results
```
4. Generate XML file and TSV file Report using the pathoReport module:
```
python pathoscope/pathoscope.py  REP -sample results/updated_MAP_3852_align.sam -outDir results
```
