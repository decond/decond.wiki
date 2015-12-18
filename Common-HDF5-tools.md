There are [many HDF5 tools](https://www.hdfgroup.org/HDF5/doc/RM/Tools.html) available. Here lists some that are common to use.

- [`h5ls [OPTIONS] file[/OBJECT] [file[/OBJECT]...]`](https://www.hdfgroup.org/HDF5/doc/RM/Tools.html#Tools-Ls)  
   Lists specified features of HDF5 file contents.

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

- [`h5dump [OPTIONS] files`](https://www.hdfgroup.org/HDF5/doc/RM/Tools.html#Tools-Dump)  
   Enables a user to examine the contents of an HDF5 file and dump those contents to an ASCII file.  

- [`h5diff [OPTIONS] file1 file2 [object1 [object2]]`](https://www.hdfgroup.org/HDF5/doc/RM/Tools.html#Tools-Diff)    
   Compare two HDF5 files and report the differences.  