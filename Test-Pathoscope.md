Test PathoScope and quick example
========

1. Change directory to pathoscope/pathomap/bowtie2wrapper/unittest and simply run `python testBowtie2Wrap.py`
2. Change directory to “pathoscope/pathoid/unittest” and simply run `python testPathoID.py`
 
There is a sample alignment  file called [MAP_3852_align.sam](MAP_3852_align.sam) that is included with this package in the example folder to test PathoID and PathoReport modules.

3. Generate TSV(Tab Separated Value) file Report that can be opened in Excel and an updated alignment file: 
```
python pathoscope/pathoscope.py ID -alignFile example/MAP_3852_align.sam -expTag 3852 -outDir results
```
4. Generate XML file and TSV file Report using the pathoReport module:
```
python pathoscope/pathoscope.py  REP -sample results/updated_MAP_3852_align.sam -outDir results
```