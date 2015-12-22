Some of the [`dec <command>`](Using dec#subcommands), such as [`dec new`](Using dec#new), generates an output file default to be named as `decond.d5`. `decond.d5` can be understood as a "processed `corr.c5`". It stores the average of multiple `corr.c5` and serves as the final calculated results of Decond. Since `decond.d5` is based on `corr.c5`, please read [[Correlation data file (corr.c5)]] first for understanding the basic data structure and notation.

Data structure
--------------
Same as `corr.c5`, `decond.d5` is of [HDF5 format](http://www.hdfgroup.org/HDF5/). `decond.d5` includes all the Datasets and Attributes in `corr.c5` as well as other "processed data" that will be explained below. 

Below shows only the Datasets and Attributes in `decond.d5` that do not appear in `corr.c5`.

### Dataset
```
/numSample   {SCALAR}
/volume_err  {SCALAR}

/fit  {num_fit, 2}

/nCorr_err

/nDCesaro
/nDCesaro_err
/nD  [fit.size, nDCesaro.shape[0]]
/nD_err

/nDTotalCesaro
/nDTotalCesaro_err
/nDTotal [fit.size]
/nDTotal_err

/spatialDec
/energyDec
--/decCorr_err
--/decPairCount_err
--/decDCesaro [type, decBins]
--/decDCesaro_err
--/decD  [fit.size, decDCesaro.shape[0], [1]]
--/decD_err
```


### Attribute
```
/type = "DecondFile"

/fit/unit

/nDCesaro/unit
/nD/unit

/nDTotalCesaro/unit
/nDTotal/unit

/spatialDec
/energyDec
--/decDCesaro/unit
--/decD/unit
```

