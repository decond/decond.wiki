`decond` outputs the correlation data file with the filename `corr.c5` by default. The file is of [HDF5 format](http://www.hdfgroup.org/HDF5/), which is Hierarchical Data Format designed to store and organize large amounts of data.

Data structure
--------------
As what "hierarchical" implies, an HDF5 file contains a root Group `/`, in which there may be several Datasets and even other Groups that contains more Datasets and Groups. In addition, Datasets and Groups can have Attributes attached to them as some meta data to represent the properties of data, such as temperature, pressure, ... etc.

Below shows an overview of the data structure of `corr.c5`. Datasets and Attributes are shown separately to avoid possible confusion.

### Datasets
```
/volume  {SCALAR}
/charge  {num_moltype}
/numMol  {num_moltype}

/timeLags  {maxlag + 1}
/nCorr     {num_alltype, maxlag + 1}

/spatialDec
----/decBins       {num_decbins}
----/decPairCount  {num_pairtype, num_decbins}
----/decCorr       {num_pairtype, num_decbins, maxlag + 1}

/energyDec
----/decBins       {num_decbins}
----/decPairCount  {num_pairtype, num_decbins}
----/decCorr       {num_pairtype, num_decbins, maxlag + 1}
```

### Attributes
```
/version  {STRING: "<major>.<minor>.<patch>"}
/type     {STRING: "CorrFile"}

/volume/unit  {STRING}
/charge/unit  {STRING}

/timeLags/unit  {STRING}
/nCorr/unit     {STRING}

/spatialDec
----/decBins/unit  {STRING}
----/decCorr/unit  {STRING}

/energyDec
----/decBins/unit  {STRING}
----/decCorr/unit  {STRING}
```

The values in the brackets `{...}` describe the types and shapes of the Datasets/Attributes. The value in capital letters represents the type of the Dataset/Attribute; it may be a SCALAR or a STRING. The value in lower-case letters denotes the dimensions of the Dataset array. For example, `/nCorr {num_alltype, maxlag}` means `/nCorr` Dataset is a 2-dimensional array with the shape of (`num_alltype`, `maxlag`).
> Note that the dimensions are listed in [row-major order](https://www.wikiwand.com/en/Row-major_order) as in C language.

The `unit` attribute stores the string of unit for the corresponding Dataset. For example, `/volume/unit` may have the string `"nm$^3$"` to represent the unit of `volume` is cubic nanometer.

*******

### Explaining the dimension values:
- `maxlag`:  
  Maximum correlation time lag as described in [Using decond](Using-decond#optional-arguments).

- `num_moltype`:  
  number of molecule types (or ionic species)  
  _e.g._ NaCl system: `num_moltype` = 2 (Na, Cl)

- `num_pairtype`:  
  number of molecule-pair types (or ion-pair types)  
  _e.g._ NaCl system: `num_pairtype` = 3 (Na-Na, Na-Cl, Cl-Cl)

- `num_alltype`:  
  number of "all" types = `num_moltype` + `num_pairtype`  
  _e.g._ NaCl system: `num_alltype` = 5 (Na, Cl, Na-Na, Na-Cl, Cl-Cl)

- `num_decbins`:  
  Number of bins for the corresponding decomposition.  
  (Distance bins for spatial decomposition, energy bins for energy decomposition)


### Explaining the Datasets:
- `/volume`:  
  The volume of the simulation unit cell.
  
- `/charge`:  
  One-dimensional array of length `num_moltype`. Each element in the array is an integer representing the charge of the corresponding ionic species.  
  _e.g._ NaCl system: `/charge` = [1, -1]

- `/numMol`:  
  One-dimensional array of length `num_moltype`. Each element in the array is an integer representing the number of molecules of the corresponding ionic species.  
  _e.g._ NaCl system with 18 NaCl: `/numMol` = [18, 18]

- `/timeLags`:  
  Correlation time axis. It is a one-dimensional array of length `maxlag + 1`. The `+1` comes from the zero time lag. `/timeLags` is generated with the following Fortran code
  ```fortran
  timeLags = [ (dble(i), i = 0, maxLag) ] * timestep 
  ```

- `/nCorr`:  
  Two-dimensional array of shape (`num_alltype`, `maxlag + 1`), in which both the auto-correlation and cross-correlation are stored. The letter `n` in `nCorr` is there to remind the user that the correlation here is actually the SUM of the correlations of each ionic species/species-pair, as described in Eq. (7) and (8) in the paper\[[1][Tu2014]\]:  
  ![Imgur](./assets/tu2014-eq7.png)  
  ![Imgur](./assets/tu2014-eq8.png)

- `/spatialDec/decBins`:  
   The ion-pair distance axis. The spatial `decBins` is generated with the following Fortran code
  ```fortran
    rBins = [ (i - 0.5d0, i = 1, num_rBin) ] * rBinWidth
  ```

- `/spatialDec/decCorr`:  
  The spatially decomposed velocity correlation.

- `/spatialDec/decPairCount`:  
  Spatial `decPairCount` is the counting of the number of ion pairs separated by the given distances, defined as  
  ![Imgur](./assets/def-decpaircount.png)

  By comparing `decPairCount` with the pair distribution function defined by Eq. (13) in the paper\[[1][Tu2014]\]  
  ![Imgur](./assets/tu2014-eq13.png)  
  we can see the pair distribution function is related to the `decPairCount` by the equation  
  ![Imgur](./assets/rel-pairdf-decpaircount.png)

  In addition, spatial `decPairCount` is related to the radial distribution function g(r) through Eq. (15) in the paper\[[1][Tu2014]\]
  ![Imgur](./assets/tu2014-eq15.png)  

- `/spatialDec/decPairCount`:  
![Imgur](./assets/tu2014-eq14.png)

  Those equations are given in the paper\[[1][Tu2014]\].

- `/energyDec/decBins`:  
   The interaction energy axis. The energy `decBins` is generated as the points on a one-dimensional grid centered at the origin (zero energy).

- `/energyDec/decCorr`:  
  The energy-decomposed velocity correlation.


### Reference:
\[1\]: [J. Chem. Phys. 141, 044126 (2014)][Tu2014]
[Tu2014]: http://dx.doi.org/10.1063/1.4890741


*******
HDF5 provides several tools for examining and manipulating HDF5 data. Please read [[Common HDF5 tools]] for more information.