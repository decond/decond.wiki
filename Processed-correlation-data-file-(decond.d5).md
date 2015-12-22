Some of the [`dec <command>`](Using dec#subcommands), such as [`dec new`](Using dec#new), generates an output file default to be named as `decond.d5`. `decond.d5` can be understood as a "processed `corr.c5`". It stores the average of multiple `corr.c5` and serves as the final calculated results of Decond. Since `decond.d5` is based on `corr.c5`, please read [[Correlation data file (corr.c5)]] first for understanding the basic data structure and notation used in this wiki.

Data structure
--------------
Same as `corr.c5`, `decond.d5` is also in the [HDF5 format](http://www.hdfgroup.org/HDF5/). `decond.d5` includes all the Datasets and Attributes in `corr.c5` as well as other "processed data" that will be explained below. 

Below shows only the Datasets and Attributes in `decond.d5` that do not appear in `corr.c5`.

### Datasets
```
/numSample   {SCALAR}
/volume_err  {same as /volume}

/fit  {num_fit, 2}

/nCorr_err  {same as /nCorr}

/nDCesaro      {num_alltype, maxlag + 1}
/nDCesaro_err  {same as /nDCesaro}
/nD            {num_fit, num_alltype}
/nD_err        {same as /nD}

/nDTotalCesaro      {maxlag + 1}
/nDTotalCesaro_err  {same as /nDTotalCesaro}
/nDTotal            {num_fit}
/nDTotal_err        {same as /nDTotal}

/spatialDec/
----/decCorr_err       {same as /decCorr}
----/decPairCount_err  {same as /decPairCount}
----/decDCesaro        {num_pairtype, num_decbins, maxlag + 1}
----/decDCesaro_err    {same as /decDCesaro}
----/decD              {num_fit, num_pairtype, num_decbins}
----/decD_err          {same as /decD}

/energyDec/
----/decCorr_err       {same as /decCorr}
----/decPairCount_err  {same as /decPairCount}
----/decDCesaro        {num_pairtype, num_decbins, maxlag + 1}
----/decDCesaro_err    {same as /decDCesaro}
----/decD              {num_fit, num_pairtype, num_decbins}
----/decD_err          {same as /decD}
```


### Attributes
```
/type  {STRING: "DecondFile"}

/fit/unit  {STRING}

/nDCesaro/unit  {STRING}
/nD/unit        {STRING}

/nDTotalCesaro/unit  {STRING}
/nDTotal/unit        {STRING}

/spatialDec/
----/decDCesaro/unit  {STRING}
----/decD/unit        {STRING}

/energyDec/
----/decDCesaro/unit  {STRING}
----/decD/unit        {STRING}
```

*******


### Explaining the dimension values:
- `num_fit`:  
  Number of fitting ranges. The fitting ranges are specified through the `-f` option of the [`dec <command>`](Using dec).

- `maxlag`, `num_decbins`, `num_alltype`, `num_pairtype`, `STRING`:  
  Please refer to [Correlation data file (corr.c5)](Correlation data file (corr.c5)#explaining-the-dimension-values).


### Explaining the Datasets:
- `/numSample`:  
  The correlation data in `decond.d5` are the averages of the data in one or more `corr.c5`. `/numSample` is the number that records how many `corr.c5` have been averaged in this `decond.d5`.

- `/<dataset>_err`:  
  Each Dataset that ends in `_err` is the [standard error](http://www.wikiwand.com/en/Standard_error) of the corresponding Dataset. Thus the corresponding `/<dataset>` and `/<dataset>_err` have the same dimensions. When `/numSample` is 1, the values in `/<dataset>_err` will be `NaN`.

- `/fit`:  
  A 2-dimensional array of shape (`num_fit`, 2) storing the beginnings and endings of the fitting ranges.  
  _e.g._ A `decond.d5` with the fitting ranges of 60 to 80 ps and 80 to 100 ps will have `/fit` as:  
  ```
  [ [60.0, 80.0],
    [80.0, 100.0] ]
  ```
  Please refer to Section II. D. of the paper\[[1][Tu2014]\] for the theoretical details of "Cesàro fitting".
  
- `/nDCesaro`:  
  The cumulative double integration of `/nCorr`. It will be used to perform "Cesàro fitting" and obtain `/nD`. It has the same dimensions as `/nCorr`.

- `/nD`:  
  The fitted results of `/nDCesaro` with the fitting ranges of `/fit`. It is a 2-dimensional array of shape (`num_fit`, `num_alltype`). The results of the _i_ th row correspond to the _i_ th fitting range `/fit[i, :]`.

  `nD` is the time integration of Eq. (7) and (8) in the paper\[[1][Tu2014]\]:  
  ![Imgur](./assets/tu2014-eq7.png)  
  ![Imgur](./assets/tu2014-eq8.png)  
  with the integration limits being 0 to the end of the fitting range. The value is evaluated though the "Cesàro fitting" described in Section II. D. of the paper\[[1][Tu2014]\].

  By multiplying `nD` with the corresponding factor  
  ![Imgur](./assets/nD2ec.png)  
  the electrical conductivity contributed by each auto- and cross-correlation term is obtained.

- `/nDTotalCesaro`:  
  The summation of `/nDCesaro` over the 1st dimension (`num_alltype`) with the contributions from the cross-correlation terms counted as double.

- `/nDTotal`:  
  The fitted result of `/nDTotalCesaro`. By multiplying `/nDTotal` with a factor similar to that for `/nD`, the total electrical conductivity is obtained.

- `/spatialDec/decDCesaro`:  
  The cumulative double integration of the spatially decomposed correlation data `/spatialDec/decCorr`. It will be used to perform the "Cesàro fitting" to obtain the "cross D" , _i.e._ `/decD`. It has the same dimensions as `/spatialDec/decCorr`.

- `/spatialDec/decD`:  
  The "cross D". It is the fitted result of `/spatialDec/decDCesaro`, defined by Eq. (6) in the paper\[[2][Tu2014a]\]:  
  ![Imgur](./assets/tu2014a-eq6.png)  

- `/energyDec/decDCesaro`:  
  Similar to `/spatialDec/decDCesaro` but with the energy decomposition scheme.

- `/energyDec/decD`:  
  Similar to `/spatialDec/decD` but with the energy decomposition scheme.


### Reference:
\[1\] [J. Chem. Phys. 141, 044126 (2014)][Tu2014]  
\[2\] [J. Chem. Phys. 141, 244507 (2014)][Tu2014a]

[Tu2014]: http://dx.doi.org/10.1063/1.4890741
[Tu2014a]: http://dx.doi.org/10.1063/1.4904382