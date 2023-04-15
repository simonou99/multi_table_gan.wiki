# Getting Started  
Welcome, this page shows the prerequisites of the prototype of the proposed methodology.

# Packages  
Do keep in mind, since this repository is about a **methodology** workflow, it does not necessarily need any 'prerequisites'.  
hence, the listed **requirements below are only for the prototype notebook demo**, but at the end of the day, it should be able to work in any environment or programming language.

The prototype currently runs in Python 3.9+ (lower ver may still work, but do be cautious), with the following packages required:
- `Numpy`
- `Pandas`
- `Keras` or `Tensorflow.Keras`. GPU version is really recommended for better efficiency and optimization, but CPU version is also fine.

# Data Files  
The current prototype only supports **CSV-format** data. All extensions should work fine as long as they are CSV-formatted, but `.csv` extension is recommended for benchmarking with *SDV's* algorithms since they only support `.csv` files.  
Currently, the tested *GTFS* collection is put under the 'GTFS' folder in the repo's root directory.

Continues on the 'Loading Data' page.