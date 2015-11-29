By default, `dec new` (and many other `dec <command>` generates an output file named as `decond.d5`. The file is of [HDF5 format](http://www.hdfgroup.org/HDF5/).

One can use the tool [h5ls](http://www.hdfgroup.org/HDF5/doc/RM/Tools.html#Tools-Ls) to examine the structure of an h5 file. For example, the command `h5ls -r decond.d5` may give the following results

```
/                        Group
/charge                  Dataset {2}
/energyDec               Group
/energyDec/decBins       Dataset {207}
/energyDec/decCorr       Dataset {3, 207, 50000}
/energyDec/decCorr_err   Dataset {3, 207, 50000}
/energyDec/decD          Dataset {1, 3, 207}
/energyDec/decDCesaro    Dataset {3, 207, 50000}
/energyDec/decDCesaro_err Dataset {3, 207, 50000}
/energyDec/decD_err      Dataset {1, 3, 207}
/energyDec/decPairCount  Dataset {3, 207}
/energyDec/decPairCount_err Dataset {3, 207}
/fit                     Dataset {1, 2}
/nCorr                   Dataset {5, 50000}
/nCorr_err               Dataset {5, 50000}
/nD                      Dataset {1, 5}
/nDCesaro                Dataset {5, 50000}
/nDCesaro_err            Dataset {5, 50000}
/nDTotal                 Dataset {1}
/nDTotalCesaro           Dataset {50000}
/nDTotalCesaro_err       Dataset {50000}
/nDTotal_err             Dataset {1}
/nD_err                  Dataset {1, 5}
/numMol                  Dataset {2}
/numSample               Dataset {SCALAR}
/spatialDec              Group
/spatialDec/decBins      Dataset {407}
/spatialDec/decCorr      Dataset {3, 407, 50000}
/spatialDec/decCorr_err  Dataset {3, 407, 50000}
/spatialDec/decD         Dataset {1, 3, 407}
/spatialDec/decDCesaro   Dataset {3, 407, 50000}
/spatialDec/decDCesaro_err Dataset {3, 407, 50000}
/spatialDec/decD_err     Dataset {1, 3, 407}
/spatialDec/decPairCount Dataset {3, 407}
/spatialDec/decPairCount_err Dataset {3, 407}
/temperature             Dataset {SCALAR}
/temperature_err         Dataset {SCALAR}
/timeLags                Dataset {50000}
/volume                  Dataset {SCALAR}
/volume_err              Dataset {SCALAR}
```