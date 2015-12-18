# _Work in progress ..._

`decond` outputs the correlation data file with the filename `corr.c5` by default. The file is of [HDF5 format](http://www.hdfgroup.org/HDF5/), which is Hierarchical Data Format designed to store and organize large amounts of data.

Data structure
--------------
As what "hierarchical" implies, an HDF5 file contains a root Group `/`, in which there may be several Datasets and even other Groups that contains more Datasets and Groups. In addition, Datasets and Groups can have Attributes attached to them as some meta data to represent the properties of data, such as temperature, pressure, ... etc.

Below shows an overview of the data structure of `corr.c5`. Datasets and Attributes are shown separately to avoid possible confusion.

### Datasets
```
/volume  {SCALAR}
/charge  {SCALAR}
/numMol  {num_moltype}

/timeLags  {maxlag}
/nCorr     {num_alltype, maxlag}

/spatialDec
----/decBins       {num_decbins}
----/decCorr       {num_pairtype, num_decbins, maxlag}
----/decPairCount  {num_pairtype, num_decbins}

/energyDec
----/decBins       {num_decbins}
----/decCorr       {num_pairtype, num_decbins, maxlag}
----/decPairCount  {num_pairtype, num_decbins}
```

### Attributes
```
/version  {String = "<major>.<minor>.<patch>"}
/type     {String = "CorrFile"}

/volume/unit  {String}
/charge/unit  {String}

/timeLags/unit  {String}
/nCorr/unit     {String}

/spatialDec
----/decBins/unit  {String}
----/decCorr/unit  {String}

/energyDec
----/decBins/unit  {String}
----/decCorr/unit  {String}
```

*******

HDF5 provides several tools for examining and manipulating HDF5 data. One of the [[common HDF5 tools|Common HDF5 tools]] is [`h5ls`](http://www.hdfgroup.org/HDF5/doc/RM/Tools.html#Tools-Ls), which can be used to examine the structure of an HDF5 file.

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

*******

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
