If you can’t wait to start using PathoScope here are directions to get you started right away:

0. Make sure you have Python 2.7.3 or higher installed and added to your PATH variable. Alternatively, you could use an older version of Python provided that you install the [argparse module](https://pypi.python.org/pypi/argparse)

1. Go to http://sourceforge.net/projects/pathoscope/ and download the latest version of PathoScope 

2. Change directory to your download folder and extract the compressed  le, e.g.,
```
tar xvf pathoscope_2.0.tar.gz
```
3. Change directory to where you extracted the package and simply run:
```
python pathoscope/pathoscope.py -h    #General top level usage information
python pathoscope/pathoscope.py LIB -h    #Usage information for LIBrary module
python pathoscope/pathoscope.py MAP -h    #Usage information for MAPping module
python pathoscope/pathoscope.py ID -h    #Usage information for IDenti cation module
python pathoscope/pathoscope.py REP -h   #Usage information for REPort module

