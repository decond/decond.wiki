By default, `decompose` generates an output file named as `corr.h5`. The file extension `h5` stands for [HDF5](http://www.hdfgroup.org/HDF5/), which is an efficient file format for storing data.

One can use the tool [h5ls](http://www.hdfgroup.org/HDF5/doc/RM/Tools.html#Tools-Ls) to examine the structure of an h5 file.

For example, the command `h5ls corr.h5` may give the following results
```
nCorr                    Dataset {6, 5001}
rBins                    Dataset {410}
rho                      Dataset {4, 410}
sdCorr                   Dataset {4, 410, 5001}
timeLags                 Dataset {5001}
```
which means that the `corr.h5` file contains five datasets, where `Dataset {m1, m2, ... mn}` represents an n-dimensional array with dimensions m1, m2, ... mn.

- `timeLags`: the correlation time axis for `nCorr` and `sdCorr`
- `rBins`: the pair distance axis for `rho` and `sdCorr`
- `rho`: related to the pair distribution function (the `rho` in `corr.h5` is actually rho*V*dv)  
![Imgur](./assets/tu2014-eq13.png)
- `nCorr`:  
![Imgur](./assets/tu2014-eq7.png)  
![Imgur](./assets/tu2014-eq8.png)
- `sdCorr`:  
![Imgur](./assets/tu2014-eq14.png)

Those equations are given in the [paper][Tu2014]:  

[Tu2014]: http://dx.doi.org/10.1063/1.4890741
