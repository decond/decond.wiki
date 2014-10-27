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
- `rho`: the pair distribution function (sort of, the `rho` here is actually rho*V*dv)  
![Imgur](http://i.imgur.com/dO7pJis.png)
- `nCorr`:  
![Imgur](http://i.imgur.com/HCQQJEW.png)
- `sdCorr`:  
![Imgur](http://i.imgur.com/ZJ7RlHf.png)

Those equations are given in the [paper][Tu2014]:  

[Tu2014]: http://dx.doi.org/10.1063/1.4890741
