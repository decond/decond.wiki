By default, `decompose` generates an output file named as `corr.h5`. The file extension `h5` stands for [HDF5](http://www.hdfgroup.org/HDF5/), which is an efficient file format for storing data.

One can use the tool [h5ls](http://www.hdfgroup.org/HDF5/doc/RM/Tools.html#Tools-Ls) to examine the structure of an h5 file.

For example, `h5ls corr.h5` may give the following results
```
nCorr                    Dataset {6, 5001}
rBins                    Dataset {410}
rho                      Dataset {4, 410}
sdCorr                   Dataset {4, 410, 5001}
timeLags                 Dataset {5001}
```
which means that the `corr.h5` file contains five datasets. `Dataset {m1, m2, ... mn}` represents an n-dimensional array with dimensions m1, m2, ... mn.


![CI-CIL](http://i.imgur.com/9EGbMgr.png)