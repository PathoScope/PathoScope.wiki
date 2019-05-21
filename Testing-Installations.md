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

There is a sample alignment  file called `MAP_3852_align.sam` that is included with this package in the example folder to test PathoID and PathoReport modules.

3. Generate TSV(Tab Separated Value) file Report that can be opened in Excel and an updated alignment file: 
```
python pathoscope/pathoscope.py ID -alignFile example/MAP_3852_align.sam -expTag 3852 -outDir results
```
4. Generate XML file and TSV file Report using the pathoReport module:
```
python pathoscope/pathoscope.py  REP -sample results/updated_MAP_3852_align.sam -outDir results
```
