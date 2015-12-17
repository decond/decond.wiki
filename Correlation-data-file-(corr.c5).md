`decond` outputs the correlation data file with the filename `corr.c5` by default. The file is of [HDF5 format](http://www.hdfgroup.org/HDF5/), which is Hierarchical Data Format designed to store and organize large amounts of data.

HDF5 provides several tools for examining and manipulating HDF5 data. One of the [[common HDF5 tools|Common HDF5 tools]] is [`h5ls`](http://www.hdfgroup.org/HDF5/doc/RM/Tools.html#Tools-Ls), which can be used to examine the structure of an h5 file.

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

- `timeLags`: the correlation time axis for `nCorr` and `decCorr`
- `/spatialDec/decBins`: the pair distance axis for `decPairCount` and `decCorr`
- `/spatialDec/decPairCount`: related to the pair distribution function
![Imgur](./assets/tu2014-eq13.png)
- `nCorr`:  
![Imgur](./assets/tu2014-eq7.png)  
![Imgur](./assets/tu2014-eq8.png)
- `/spatialDec/decPairCount`:  
![Imgur](./assets/tu2014-eq14.png)

Those equations are given in the [literature][Tu2014].

[Tu2014]: http://dx.doi.org/10.1063/1.4890741
