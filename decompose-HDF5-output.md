By default, `decond` generates an output file named as `corr.c5`. The file is of [HDF5 format](http://www.hdfgroup.org/HDF5/), which is an efficient file format for storing data.

One can use the tool [h5ls](http://www.hdfgroup.org/HDF5/doc/RM/Tools.html#Tools-Ls) to examine the structure of an h5 file.

For example, the command `h5ls -r corr.c5` may give the following results
```
/                        Group
/charge                  Dataset {2}
/energyDec               Group
/energyDec/decBins       Dataset {213}
/energyDec/decCorr       Dataset {3, 213, 50000}
/energyDec/decPairCount  Dataset {3, 213}
/nCorr                   Dataset {5, 50000}
/numMol                  Dataset {2}
/spatialDec              Group
/spatialDec/decBins      Dataset {408}
/spatialDec/decCorr      Dataset {3, 408, 50000}
/spatialDec/decPairCount Dataset {3, 408}
/temperature             Dataset {SCALAR}
/timeLags                Dataset {50000}
/volume                  Dataset {SCALAR}
```

- `timeLags`: the correlation time axis for `nCorr` and `sdCorr`
- `/spatialDec/decBins`: the pair distance axis for `rho` and `sdCorr`
- `/spatialDec/decPairCount`: related to the pair distribution function (the `decPairCount` in `corr.c5` is equivalent to rho*V*dv)  
![Imgur](./assets/tu2014-eq13.png)
- `nCorr`:  
![Imgur](./assets/tu2014-eq7.png)  
![Imgur](./assets/tu2014-eq8.png)
- `sdCorr`:  
![Imgur](./assets/tu2014-eq14.png)

Those equations are given in the [paper][Tu2014]:  

[Tu2014]: http://dx.doi.org/10.1063/1.4890741
