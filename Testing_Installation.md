#### 2. Testing installation

Simply run `pathoscope -h` after installation as above or  
`python pathoscope/pathoscope2.py -h` for top level usage information.

- Run `pathoscope LIB -h` for detailed usage information to run patholib.
- Run `pathoscope MAP -h` for detailed usage information to run pathomap.
- Run `pathoscope ID -h` for detailed usage information to run pathoid.
- Run `pathoscope REP -h` for detailed usage information to run pathoreport.  
If you have installed the PathoQC submodule:
- Run `pathoscope QC -h` for detailed usage information to run pathoqc.

There are also some unit tests for testing the validity of the functions. 

- Change directory to `pathoscope/pathomap/bowtie2wrapper/unittest` and simply run `python testBowtie2Wrap.py`.
- Change directory to `pathoscope/pathoid/unittest` and simply run `python testPathoID.py`.

Note: since NCBI is migrating from GI to TI taxon ids one should use the following script https://github.com/microgenomics/pasteTaxID to convert the ids prior to running the LIB command. 
