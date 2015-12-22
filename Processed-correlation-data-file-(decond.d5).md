Some of the [`dec <command>`](Using dec#subcommands), such as [`dec new`](Using dec#new), generates an output file default to be named as `decond.d5`. `decond.d5` can be understood as a "processed `corr.c5`". It stores the average of multiple `corr.c5` and serves as the final calculated results of Decond. Since `decond.d5` is based on `corr.c5`, please read [[Correlation data file (corr.c5)]] first for understanding the basic data structure and notation.

Data structure
--------------
Same as `corr.c5`, `decond.d5` is of [HDF5 format](http://www.hdfgroup.org/HDF5/). `decond.d5` includes all the Datasets and Attributes in `corr.c5` as well as other "processed data" that will be explained below. 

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

/energyDec/
----/decCorr_err       {same as /decCorr}
----/decPairCount_err  {same as /decPairCount}
----/decDCesaro        {num_pairtype, num_decbins, maxlag + 1}
----/decDCesaro_err    {same as /decDCesaro}
----/decD              {num_fit, num_pairtype, num_decbins}
----/decD_err          {same as /decD}

/spatialDec/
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
  Number of fitting ranges specified through the `-f` option in the command [`dec new`](Using-dec#new), [`dec add`](Using-dec#new), and [`dec fit`](Using-dec#fit).

- `maxlag`, `num_decbins`, `num_alltype`, `num_pairtype`, `STRING`:  
  Please refer to [Correlation data file (corr.c5)](Correlation data file (corr.c5)#explaining-the-dimension-values).


### Explaining the Datasets:
- `/<dataset>_err`:  
  Each Dataset that ends in `_err` is the [standard error](http://www.wikiwand.com/en/Standard_error) of the corresponding Dataset. Thus the corresponding Dataset and Dataset_err have the same dimensions.

- `/numSample`:  
  The correlation data in `decond.d5` are the averages of the data in one or more `corr.c5`. `/numSample` is the number that records how many `corr.c5` have been averaged in this `decond.d5`.

- `/volume`:  
  The volume of the simulation unit cell.
  